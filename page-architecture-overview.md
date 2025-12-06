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

Slack Agentは、Slack Bolt、LangChain Agents API、MCP（Model Context Protocol）を統合したアーキテクチャで構成されています。システム全体のアーキテクチャ、主要コンポーネント、技術選択の理由を説明します。

関連ページ: [コンポーネント関係図](page-component-relationships.md), [データフロー](page-data-flow.md), [エージェントシステム](page-agent-system.md)

## システム全体のアーキテクチャ

Slack Agentは、以下の3つの主要レイヤーで構成されています：

1. **Slack統合レイヤー**: Slack Boltを使用したイベント受信と応答送信
2. **エージェントレイヤー**: LangChain Agents APIを使用した応答生成
3. **MCP統合レイヤー**: MCP経由でのSemche検索ツール統合

```mermaid
graph TD
    A[Slack Workspace] -->|app_mention event| B[Slack Bolt App]
    B -->|register handler| C[Message Handler]
    C -->|fetch thread history| D[Slack API]
    C -->|invoke agent| E[Agent Graph]
    E -->|use tools| F[MCP Tools]
    F -->|search| G[Semche MCP Server]
    E -->|generate response| H[OpenAI API]
    H -->|return answer| E
    E -->|return answer| C
    C -->|send reply| B
    B -->|thread reply| A
```

Sources: [bot.py:12-18](), [handlers/message.py:138-188](), [agent.py:222-257]()

## 主要コンポーネント

### Slack Bot (`bot.py`)

Slack Boltアプリケーションを構築し、Socket Modeで起動するエントリポイントです。`build_app()`関数でアプリケーションを構築し、`main()`関数でSocket Modeハンドラーを起動します。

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

### エージェントシステム (`agent.py`)

LangChain Agents APIを使用してエージェントグラフを生成し、MCP経由でSemcheツールを自動ロードします。`get_agent_graph()`関数でエージェントグラフを生成し、`invoke_agent()`関数で質問を処理します。

```222:257:src/slack_agent/agent.py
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

Sources: [agent.py:222-257]()

### メッセージハンドラー (`handlers/message.py`)

`app_mention`イベントを処理し、スレッド履歴を取得してエージェントに渡します。応答生成前に`:eyes:`リアクションを付与し、処理中であることを可視化します。

```138:188:src/slack_agent/handlers/message.py
    @app.event("app_mention")
    def handle_app_mention(event: Mapping[str, Any], say: Say) -> None:
        # event は Slack から送られてくる生のイベントペイロード
        text: str = event.get("text", "")
        cleaned = clean_mention_text(text)
        # スレッド返信にする: 返信先の thread_ts は既存の thread_ts または元メッセージの ts
        thread_ts = event.get("thread_ts") or event.get("ts")
        channel = event.get("channel")
        # スレッド履歴を取得
        history: list[dict[str, Any]] = []
        if channel and thread_ts:
            # 環境変数で取得件数を調整（デフォルト10）
            raw_limit = os.getenv("SLACK_HISTORY_LIMIT", "10")
            try:
                limit = max(1, min(50, int(raw_limit)))
            except Exception:
                limit = 10
            history = fetch_thread_history(channel, thread_ts, limit=limit)
            # 直近イベント（現在のメッセージ）が含まれている場合は除外して二重投入を防ぐ
            current_ts = event.get("ts")
            if current_ts:
                history = [m for m in history if m.get("ts") != current_ts]
        logger.info("Fetched thread history: %d messages", len(history))
        logger.info(
            "app_mention received: text=%r cleaned=%r thread_ts=%r",
            text,
            cleaned,
            thread_ts,
        )

        # 応答生成前に :eyes: リアクションを追加して「処理中」であることを可視化
        _try_add_eyes_reaction(app, event)

        try:
            # エージェントに質問を投げて応答を取得（永続ループ上で実行）
            # 履歴も渡す（今後の拡張で利用）。ただし古いシグネチャ互換のためフォールバックあり。
            try:
                answer = _run_in_background(invoke_agent(cleaned, history=history))
            except TypeError:
                # 旧版のinvoke_agent(question: str)のみのモック等に対応
                answer = _run_in_background(invoke_agent(cleaned))
            logger.info("Agent answer: %r", answer)

            # 応答をスレッドに返信
            say(answer, thread_ts=thread_ts)

        except Exception as e:
            # エラーハンドリング: ユーザーフレンドリーなメッセージを返信
            error_message = f"申し訳ありません。エラーが発生しました: {e}"
            logger.error("Error invoking agent: %s", e, exc_info=True)
            say(error_message, thread_ts=thread_ts)
```

Sources: [handlers/message.py:138-188]()

### 設定管理 (`config.py`)

環境変数からSlackとOpenAIの設定を読み込むためのデータクラスを提供します。`SlackSettings`と`OpenAISettings`クラスがそれぞれの設定を管理します。

```9:33:src/slack_agent/config.py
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

Sources: [config.py:9-33]()

## 技術選択の理由

### Slack Bolt

- **Socket Mode**: Webhook URLの設定不要で、リアルタイム通信が可能
- **イベントハンドリング**: `app_mention`イベントを簡単に処理できる
- **スレッド返信**: `say()`関数でスレッド内返信が簡単に実装できる

Sources: [bot.py:5-6](), [bot.py:30]()

### LangChain Agents API

- **ツール統合**: MCPツールをLangChain Toolオブジェクトに変換して統合
- **会話履歴管理**: スレッド履歴をLangChainメッセージ形式に変換して渡せる
- **システムプロンプト**: カスタムプロンプトでツール利用ポリシーを制御

Sources: [agent.py:9](), [agent.py:254]()

### MCP（Model Context Protocol）

- **自動ツールロード**: Semcheの検索ツールを自動的にロードして利用
- **永続セッション**: プロセス存続期間中、セッションを維持して効率的に動作
- **標準プロトコル**: MCP標準に準拠したツール統合

Sources: [agent.py:12-13](), [agent.py:166-214]()

## 非同期処理アーキテクチャ

Slack Boltの同期ハンドラー内で`asyncio.run()`を使うと、処理後にイベントループがクローズされ、MCPセッションの下層ストリームも閉じられてしまいます。これを避けるため、プロセス中に存続する専用のイベントループを別スレッドで動かし、そのループ上でエージェント実行を行います。

```33:66:src/slack_agent/handlers/message.py
# --- 背景イベントループ（永続）で非同期関数を実行する仕組み ------------------------
# Slack Bolt の同期ハンドラー内で asyncio.run() を使うと、処理後にイベントループが
# クローズされ、そこで生成された MCP セッションの下層ストリームも閉じられてしまう。
# これを避けるため、プロセス中に存続する専用のイベントループを別スレッドで動かし、
# そのループ上でエージェント実行を行う。

_bg_loop: asyncio.AbstractEventLoop | None = None
_bg_thread: threading.Thread | None = None
_bg_ready = threading.Event()


def _start_background_loop() -> None:
    global _bg_loop, _bg_thread
    if _bg_loop is not None:
        return

    def _runner() -> None:
        loop = asyncio.new_event_loop()
        try:
            asyncio.set_event_loop(loop)
            # 共有参照をセットしてから run_forever
            global _bg_loop
            _bg_loop = loop
            _bg_ready.set()
            loop.run_forever()
        finally:
            # ループ停止時のクローズ
            with contextlib.suppress(Exception):
                loop.close()

    t = threading.Thread(target=_runner, name="slack-agent-bg-loop", daemon=True)
    _bg_thread = t
    t.start()
    _bg_ready.wait(timeout=5)
```

Sources: [handlers/message.py:33-66]()

## まとめ

Slack Agentは、Slack Bolt、LangChain Agents API、MCPを統合したアーキテクチャで構成されています。主要コンポーネントとして、Slack Bot、エージェントシステム、メッセージハンドラー、設定管理があります。非同期処理のために、永続的な背景イベントループを使用してMCPセッションを維持しています。技術選択の理由として、Socket Modeの簡便性、LangChain Agents APIのツール統合機能、MCP標準への準拠が挙げられます。

