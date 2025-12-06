<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/src/slack_agent/bot.py](/src/slack_agent/bot.py)
- [/src/slack_agent/agent.py](/src/slack_agent/agent.py)
- [/src/slack_agent/handlers/message.py](/src/slack_agent/handlers/message.py)
- [/src/slack_agent/config.py](/src/slack_agent/config.py)
- [/src/slack_agent/text.py](/src/slack_agent/text.py)
</details>

# コンポーネント関係図

Slack Agentシステムは、Slack Bot、Agent、MCP接続、メッセージハンドラーなどのコンポーネント間で相互作用します。このページでは、各コンポーネント間の関係と相互作用を図解します。

関連ページ: [アーキテクチャ概要](page-architecture-overview.md), [データフロー](page-data-flow.md)

## コンポーネント概要

Slack Agentシステムは以下の主要コンポーネントで構成されています：

- **Slack Bot**: Slack Boltアプリケーション、エントリポイント
- **Message Handler**: `app_mention`イベント処理、スレッド履歴取得
- **Agent System**: LangChain Agents API、エージェントグラフ生成
- **MCP Connection Manager**: MCPセッション管理、ツールロード
- **Config**: 環境変数設定管理

## コンポーネント関係図

```mermaid
graph TD
    A[Slack Bot] -->|builds| B[Slack Bolt App]
    B -->|registers| C[Message Handler]
    C -->|uses| D[Text Utils]
    C -->|invokes| E[Agent System]
    E -->|uses| F[MCP Connection Manager]
    F -->|loads| G[MCP Tools]
    E -->|uses| H[OpenAI LLM]
    E -->|uses| I[Config]
    C -->|uses| I
    A -->|uses| I
```

Sources: [bot.py:12-18](), [handlers/message.py:97-110](), [agent.py:26-164]()

## 詳細なコンポーネント関係

### Slack BotとMessage Handler

Slack Botは`build_app()`関数でSlack Boltアプリケーションを構築し、`message.register()`関数でメッセージハンドラーを登録します。

```12:18:src/slack_agent/bot.py
def build_app() -> App:
    """Slack Bolt アプリケーションを構築して返します。"""
    settings = SlackSettings.from_env()
    app = App(token=settings.bot_token)
    # ハンドラーを登録
    message.register(app)
    return app
```

Sources: [bot.py:12-18]()

### Message HandlerとAgent System

Message Handlerは`handle_app_mention()`関数で`app_mention`イベントを処理し、`invoke_agent()`関数を呼び出してエージェントに質問を投げます。

```171:179:src/slack_agent/handlers/message.py
        try:
            # エージェントに質問を投げて応答を取得（永続ループ上で実行）
            # 履歴も渡す（今後の拡張で利用）。ただし古いシグネチャ互換のためフォールバックあり。
            try:
                answer = _run_in_background(invoke_agent(cleaned, history=history))
            except TypeError:
                # 旧版のinvoke_agent(question: str)のみのモック等に対応
                answer = _run_in_background(invoke_agent(cleaned))
            logger.info("Agent answer: %r", answer)
```

Sources: [handlers/message.py:171-179]()

### Agent SystemとMCP Connection Manager

Agent Systemは`get_agent_graph()`関数でエージェントグラフを生成する際、`load_mcp_tools_once()`関数を呼び出してMCPツールをロードします。`load_mcp_tools_once()`関数は`MCPConnectionManager`を使用してMCPセッションを管理します。

```166:214:src/slack_agent/agent.py
async def load_mcp_tools_once() -> list[Any]:
    """MCP セッションから LangChain Tool 群を一度だけ自動ロードして返す。

    要件:
      - langchain_mcp_adapters が必須。未導入/失敗時は RuntimeError。
      - ツール0件や初期化失敗時も RuntimeError。
    キャッシュ:
      - プロセス中 1 回のみ接続・取得し、後続はキャッシュを返す。
    """
    global _cached_tools
    if _cached_tools is not None:
        return _cached_tools

    async with _tools_lock:
        if _cached_tools is not None:
            return _cached_tools

        # 永続セッションが未開始であれば開始
        await _mcp_manager.ensure_started()

        try:
            from langchain_mcp_adapters.tools import load_mcp_tools
        except Exception as e:  # noqa: BLE001
            logger.error("langchain_mcp_adapters が見つかりません: %s", e)
            raise RuntimeError(
                "langchain_mcp_adapters が未導入のため MCP ツールの自動ロードに失敗しました"
            ) from e

        session = _mcp_manager.session
        if session is None:
            raise RuntimeError("MCP セッションが初期化されていません")

        timeout = int(os.getenv("MCP_SEMCHE_TIMEOUT", 10))
        safe_timeout = max(1, timeout)

        try:
            tools = await asyncio.wait_for(load_mcp_tools(session), timeout=safe_timeout)
        except Exception as e:  # noqa: BLE001
            logger.error("MCP ツールの自動ロード中に失敗しました: %s", e, exc_info=True)
            raise RuntimeError("MCP ツールの自動ロードに失敗しました") from e

        if not tools:
            raise RuntimeError("MCP から取得できるツールが 0 件でした")

        tool_list = list(tools)
        _mcp_manager.set_tools(tool_list)
        _cached_tools = tool_list
        logger.info("MCP ツールを %d 件ロードしました", len(_cached_tools))
        return _cached_tools
```

Sources: [agent.py:166-214]()

### MCP Connection Manager

`MCPConnectionManager`クラスは、永続MCPセッションをプロセス内で1回だけ開始・保持するシングルトンです。`ensure_started()`メソッドでセッションを開始し、`close()`メソッドでセッションをクローズします。

```26:142:src/slack_agent/agent.py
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

    async def _safe_close(self) -> None:
        try:
            if self._session_cm is not None:
                await self._session_cm.__aexit__(None, None, None)
        except Exception:  # noqa: BLE001
            pass
        finally:
            self._session_cm = None
            self._session = None

        try:
            if self._stdio_cm is not None:
                await self._stdio_cm.__aexit__(None, None, None)
        except Exception:  # noqa: BLE001
            pass
        finally:
            self._stdio_cm = None

    async def close(self) -> None:
        await self._safe_close()
        self._tools = None
        self._started = False
        # モジュールキャッシュもクリアして再初期化を許可
        global _cached_tools
        _cached_tools = None

    @property
    def session(self) -> ClientSession | None:
        return self._session

    def set_tools(self, tools: list[Any]) -> None:
        self._tools = tools

    def get_tools(self) -> list[Any]:
        if self._tools is None:
            raise RuntimeError("MCP ツールが初期化されていません")
        return self._tools
```

Sources: [agent.py:26-142]()

### Configと各コンポーネント

`SlackSettings`と`OpenAISettings`クラスは、環境変数から設定を読み込み、各コンポーネントで使用されます。

| コンポーネント | 使用する設定 |
|--------------|------------|
| Slack Bot | `SlackSettings` (bot_token, app_token) |
| Agent System | `OpenAISettings` (api_key, model) |
| MCP Connection Manager | 環境変数 (MCP_SEMCHE_PATH, MCP_SEMCHE_TIMEOUT, SEMCHE_CHROMA_DIR) |

Sources: [config.py:9-60](), [bot.py:14](), [agent.py:236]()

## シーケンス図

メッセージ処理時のコンポーネント間の相互作用をシーケンス図で示します。

```mermaid
sequenceDiagram
    participant S as Slack Workspace
    participant B as Slack Bot
    participant M as Message Handler
    participant A as Agent System
    participant MCP as MCP Connection Manager
    participant O as OpenAI API

    S->>B: app_mention event
    B->>M: handle_app_mention()
    M->>M: fetch_thread_history()
    M->>M: _try_add_eyes_reaction()
    M->>A: invoke_agent(question, history)
    A->>MCP: load_mcp_tools_once()
    MCP->>MCP: ensure_started()
    MCP-->>A: tools
    A->>A: get_agent_graph()
    A->>O: generate response
    O-->>A: answer
    A-->>M: answer
    M->>B: say(answer, thread_ts)
    B->>S: thread reply
```

Sources: [handlers/message.py:138-188](), [agent.py:260-298]()

## まとめ

Slack Agentシステムは、Slack Bot、Message Handler、Agent System、MCP Connection Manager、Configの各コンポーネントで構成されています。Slack BotがMessage Handlerを登録し、Message HandlerがAgent Systemを呼び出します。Agent SystemはMCP Connection Managerを使用してMCPツールをロードし、OpenAI APIと連携して応答を生成します。各コンポーネントはConfigから設定を読み込み、環境変数を通じて設定を共有します。

