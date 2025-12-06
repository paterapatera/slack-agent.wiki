<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/src/slack_agent/bot.py](/src/slack_agent/bot.py)
- [/src/slack_agent/agent.py](/src/slack_agent/agent.py)
- [/src/slack_agent/config.py](/src/slack_agent/config.py)
- [/src/slack_agent/handlers/message.py](/src/slack_agent/handlers/message.py)
- [/src/slack_agent/text.py](/src/slack_agent/text.py)
</details>

# アーキテクチャ概要

Slack Agentのシステムアーキテクチャは、Slack統合、AIエージェント、MCP接続管理を統合した分散型アーキテクチャです。主要コンポーネント間の相互作用とデータフローを理解することで、システム全体の動作を把握できます。

関連ページ: [コンポーネント関係図](page-component-relationships)、[データフロー](page-data-flow)、[エージェントシステム](page-agent-system)

## システム全体のアーキテクチャ

Slack Agentは、以下の主要コンポーネントで構成されています：

```mermaid
graph TD
    A[Slack Workspace] -->|app_mention event| B[Slack Bolt App]
    B -->|build_app| C[SlackSettings]
    B -->|register| D[Message Handler]
    D -->|fetch_thread_history| E[Slack API]
    D -->|invoke_agent| F[Agent System]
    F -->|get_agent_graph| G[Agent Graph]
    G -->|load_mcp_tools_once| H[MCP Connection Manager]
    H -->|ensure_started| I[Semche MCP Server]
    H -->|load_mcp_tools| J[LangChain Tools]
    G -->|ChatOpenAI| K[OpenAI API]
    G -->|create_agent| L[Compiled Agent Graph]
    F -->|invoke_agent| L
    L -->|generate response| F
    F -->|return answer| D
    D -->|say| A
```

Sources: [/src/slack_agent/bot.py:12-18](), [/src/slack_agent/handlers/message.py:97-110](), [/src/slack_agent/agent.py:222-257](), [/src/slack_agent/agent.py:166-214]()

## 主要コンポーネント

### Slack Bolt App

Slack Bolt Appは、Slack統合のエントリポイントです。`build_app()`関数でアプリケーションを構築し、メッセージハンドラーを登録します。

```12:18:repo/slack-agent/src/slack_agent/bot.py
def build_app() -> App:
    """Slack Bolt アプリケーションを構築して返します。"""
    settings = SlackSettings.from_env()
    app = App(token=settings.bot_token)
    # ハンドラーを登録
    message.register(app)
    return app
```

Sources: [/src/slack_agent/bot.py:12-18]()

### 設定管理

設定管理は`config.py`で実装されており、環境変数から設定値を読み込みます。`SlackSettings`と`OpenAISettings`の2つの設定クラスが提供されています。

```9:33:repo/slack-agent/src/slack_agent/config.py
@dataclass(frozen=True)
class SlackSettings:
    bot_token: str
    app_token: str

    @staticmethod
    def from_env() -> SlackSettings:
        """環境変数から設定値を読み込みます。

        必須の環境変数:
        - SLACK_BOT_TOKEN: xoxb- で始まる Bot ユーザートークン
        - SLACK_APP_TOKEN: xapp- で始まる App レベルトークン（Socket Mode 用）
        """
        # .env が存在する場合は読み込む
        load_dotenv()

        bot = os.getenv("SLACK_BOT_TOKEN")
        app = os.getenv("SLACK_APP_TOKEN")

        if not bot:
            raise RuntimeError("SLACK_BOT_TOKEN が設定されていません")
        if not app:
            raise RuntimeError("SLACK_APP_TOKEN が設定されていません")

        return SlackSettings(bot_token=bot, app_token=app)
```

Sources: [/src/slack_agent/config.py:9-33]()

### エージェントシステム

エージェントシステムは`agent.py`で実装されており、LangChain Agents APIを使用してエージェントグラフを生成し、実行します。

```222:257:repo/slack-agent/src/slack_agent/agent.py
async def get_agent_graph() -> Any:
    """LangChain Agents API で compiled agent graph を生成（非同期・一度だけ）。

    - MCP ツールは load_mcp_tools_once() で自動ロード（失敗時はエラー）。
    - OpenAI 設定とシステムプロンプトは現状踏襲。
    """
    global _agent_graph
    if _agent_graph is not None:
        return _agent_graph

    async with _agent_lock:
        if _agent_graph is not None:
            return _agent_graph

        settings = OpenAISettings.from_env()
        llm = ChatOpenAI(
            model=settings.model, api_key=SecretStr(settings.api_key), temperature=0.7
        )

        system_prompt = (
            "Slackの返信には簡潔に答えてください。"
            "必要に応じて MCP ツール（Semche の検索など）を利用してください。"
            "社内情報(仕様/コード/ドキュメント)や社内業務情報に関する質問では検索ツールの利用を検討。"
            "公開一般や基礎的質問ではツールを使わず直接回答。"
            "検索ツール利用時は include_documents=True, max_content_length=None (全文取得) を推奨。"
            "`file_type`は`実装内容`、`コード`、`JIRA`が指定できます。実装内容はコードを要約した日本語ドキュメントです。"
            "`実装内容`のファイル名はコードのファイル名の後ろに.exp.mdをつけたものです。"
            "取得本文は要約・引用で必要部分のみ提示。"
        )

        tools = await load_mcp_tools_once()

        graph: Any = create_agent(model=llm, tools=tools, system_prompt=system_prompt)
        logger.info("Agent graph created with model=%s (tools=%d)", settings.model, len(tools))
        _agent_graph = graph
        return _agent_graph
```

Sources: [/src/slack_agent/agent.py:222-257]()

### MCP接続管理

MCP接続管理は`MCPConnectionManager`クラスで実装されており、永続的なMCPセッションをプロセス内で1回だけ開始・保持します。

```26:144:repo/slack-agent/src/slack_agent/agent.py
class MCPConnectionManager:
    """永続 MCP セッションをプロセス内で 1 回だけ開始・保持するシングルトン。

    - stdio_client と ClientSession を手動で __aenter__ し、__aexit__ はプロセス終了時に実行。
    - LangChain 用の工具（tools）は初回に取得してキャッシュ。
    - 既存のモジュールレベルキャッシュ（_cached_tools）との互換を維持するため、
      load_mcp_tools_once() 側で _cached_tools をセットする。
    """

    def __init__(self) -> None:
        self._lock = asyncio.Lock()
        self._started: bool = False
        self._stdio_cm: Any | None = None
        self._session_cm: Any | None = None
        self._session: ClientSession | None = None
        self._tools: list[Any] | None = None

    async def ensure_started(self) -> None:
        if self._started:
            return
        async with self._lock:
            if self._started:
                return

            try:
                # 遅延 import（依存未導入時のメッセージをわかりやすくする）
                from langchain_mcp_adapters.tools import load_mcp_tools  # noqa: F401
            except Exception as e:  # noqa: BLE001
                logger.error("langchain_mcp_adapters が見つかりません: %s", e)
                raise RuntimeError(
                    "langchain_mcp_adapters が未導入のため MCP ツールの自動ロードに失敗しました"
                ) from e

            # 接続先（Semche MCP サーバ）: 環境変数を利用
            path = os.getenv("MCP_SEMCHE_PATH", "")
            if not path:
                raise RuntimeError("MCP_SEMCHE_PATH が未設定のため MCP 接続を開始できません")

            timeout = int(os.getenv("MCP_SEMCHE_TIMEOUT", 10))
            safe_timeout = max(1, timeout)

            chroma_dir = os.getenv("SEMCHE_CHROMA_DIR")
            env = dict(os.environ)
            if chroma_dir:
                env["SEMCHE_CHROMA_DIR"] = chroma_dir

            if not os.path.isdir(path):
                raise RuntimeError(f"MCP_SEMCHE_PATH はディレクトリを指定してください: {path}")

            work_dir = os.path.abspath(path)
            server_rel = "src/semche/mcp_server.py"
            server_full = os.path.join(work_dir, server_rel)
            if not os.path.exists(server_full):
                raise RuntimeError(f"MCP サーバースクリプトが見つかりません: {server_full}")

            params = StdioServerParameters(
                command="uv",
                args=["run", "--directory", work_dir, "python", server_rel],
                env=env,
            )

            # context manager を手動でオープンし保持（クローズは close() で）
            try:
                self._stdio_cm = stdio_client(params)
                read, write = await self._stdio_cm.__aenter__()
                self._session_cm = ClientSession(read, write)
                self._session = await self._session_cm.__aenter__()

                await asyncio.wait_for(self._session.initialize(), timeout=safe_timeout)

                # ツール取得（実体は load_mcp_tools を load_mcp_tools_once で呼ぶ）
                # ここではセッション有効化までを担当。ツールの取得は呼び出し元で行う。
                self._started = True
            except Exception:
                # 途中まで開いた場合はクリーンアップを試みる
                await self._safe_close()
                self._started = False
                raise
```

Sources: [/src/slack_agent/agent.py:26-144]()

## 技術選択の理由

### Slack Bolt

Slack Boltは、Slack統合を簡潔に実装するためのフレームワークです。Socket Modeをサポートし、イベントハンドリングとAPI呼び出しを統合的に提供します。

Sources: [/src/slack_agent/bot.py:5-6](), [/src/slack_agent/bot.py:21-34]()

### LangChain Agents API

LangChain Agents APIは、ツールを使用したエージェントシステムを構築するための高レベルAPIです。MCPツールを自動的に統合し、LLMと連携して応答を生成します。

Sources: [/src/slack_agent/agent.py:9](), [/src/slack_agent/agent.py:254]()

### Model Context Protocol (MCP)

MCPは、LLMアプリケーションと外部ツールを統合するためのプロトコルです。Semche検索ツールを自動ロードし、エージェントが利用できるようにします。

Sources: [/src/slack_agent/agent.py:12-13](), [/src/slack_agent/agent.py:166-214]()

### 非同期処理と永続セッション

Slack Boltの同期ハンドラー内で`asyncio.run()`を使用すると、処理後にイベントループがクローズされ、MCPセッションの下層ストリームも閉じられてしまいます。これを避けるため、プロセス中に存続する専用のイベントループを別スレッドで動かし、そのループ上でエージェント実行を行います。

Sources: [/src/slack_agent/handlers/message.py:33-95]()

## データフロー概要

システムのデータフローは以下の通りです：

1. **イベント受信**: Slackから`app_mention`イベントを受信
2. **会話履歴取得**: スレッド内の会話履歴を取得
3. **エージェント実行**: エージェントグラフを実行して応答を生成
4. **応答返信**: スレッド内に応答を返信

詳細なデータフローについては、[データフロー](page-data-flow)ページを参照してください。

Sources: [/src/slack_agent/handlers/message.py:138-188]()

## まとめ

Slack Agentのシステムアーキテクチャは、Slack統合、AIエージェント、MCP接続管理を統合した分散型アーキテクチャです。Slack Boltを使用したSlack統合、LangChain Agents APIを使用したエージェントシステム、MCPを使用したツール統合により、堅牢で拡張可能なシステムを実現しています。非同期処理と永続セッション管理により、効率的なリソース管理とパフォーマンスを実現しています。

