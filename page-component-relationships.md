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

Slack Agentシステムは、複数のコンポーネントが相互に作用して動作します。このページでは、Slack Bot、Agent、MCP接続、メッセージハンドラーなどのコンポーネント間の関係と相互作用を図解します。

関連ページ: [アーキテクチャ概要](page-architecture-overview)、[データフロー](page-data-flow)

## コンポーネント階層構造

システムのコンポーネント階層構造は以下の通りです：

```mermaid
graph TD
    A[Slack Bolt App] -->|uses| B[SlackSettings]
    A -->|registers| C[Message Handler]
    C -->|uses| D[Text Utilities]
    C -->|calls| E[Agent System]
    E -->|uses| F[OpenAISettings]
    E -->|manages| G[MCP Connection Manager]
    G -->|connects to| H[Semche MCP Server]
    E -->|creates| I[Agent Graph]
    I -->|uses| J[ChatOpenAI]
    I -->|uses| K[LangChain Tools]
    K -->|loaded from| G
```

Sources: [/src/slack_agent/bot.py:12-18](), [/src/slack_agent/handlers/message.py:97-110](), [/src/slack_agent/agent.py:26-144](), [/src/slack_agent/agent.py:222-257]()

## コンポーネント間の相互作用

### Slack Bolt AppとMessage Handler

Slack Bolt Appは、`build_app()`関数でアプリケーションを構築し、メッセージハンドラーを登録します。

```12:18:repo/slack-agent/src/slack_agent/bot.py
def build_app() -> App:
    """Slack Bolt アプリケーションを構築して返します。"""
    settings = SlackSettings.from_env()
    app = App(token=settings.bot_token)
    # ハンドラーを登録
    message.register(app)
    return app
```

Message Handlerは、`register()`関数で`app_mention`イベントのハンドラーを登録します。

```97:110:repo/slack-agent/src/slack_agent/handlers/message.py
def register(app: App) -> None:
    def fetch_thread_history(channel: str, thread_ts: str, limit: int = 10) -> list[dict[str, Any]]:
        """指定スレッドの履歴をSlack APIで取得し、直近limit件のみ返す。失敗時は空リスト。"""
        try:
            response = app.client.conversations_replies(channel=channel, ts=thread_ts, limit=limit)
            msgs: list[Any] = response.get("messages", [])  # mypy: arbitrary JSON-like
            # 型安全にキャスト（mypy用）。Slack SDKは任意型を返すため保守的にフィルタ
            messages: list[dict[str, Any]] = [m for m in msgs if isinstance(m, dict)]
            # スレッドの時系列順で直近limit件のみ返す
            return messages[-limit:] if len(messages) > limit else messages
        except Exception as e:
            logger.warning(f"Failed to fetch thread history: {e}")
            return []
    """`app_mention` イベントのハンドラーを登録します。"""
    logger = logging.getLogger("slack_agent.handlers.message")
```

Sources: [/src/slack_agent/bot.py:12-18](), [/src/slack_agent/handlers/message.py:97-110]()

### Message HandlerとAgent System

Message Handlerは、`invoke_agent()`関数を呼び出してエージェントに質問を投げ、応答を取得します。

```138:188:repo/slack-agent/src/slack_agent/handlers/message.py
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

Sources: [/src/slack_agent/handlers/message.py:138-188]()

### Agent SystemとMCP Connection Manager

Agent Systemは、`load_mcp_tools_once()`関数を呼び出してMCPツールを自動ロードします。この関数は、`MCPConnectionManager`を使用して永続セッションを管理します。

```166:214:repo/slack-agent/src/slack_agent/agent.py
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

Sources: [/src/slack_agent/agent.py:166-214]()

### MCP Connection ManagerとSemche MCP Server

MCP Connection Managerは、`ensure_started()`関数でSemche MCP Serverへの接続を確立します。

```43:103:repo/slack-agent/src/slack_agent/agent.py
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

Sources: [/src/slack_agent/agent.py:43-103]()

## コンポーネント間のデータフロー

コンポーネント間のデータフローをシーケンス図で示します：

```mermaid
sequenceDiagram
    participant Slack as Slack Workspace
    participant Bolt as Slack Bolt App
    participant Handler as Message Handler
    participant Agent as Agent System
    participant MCP as MCP Connection Manager
    participant Semche as Semche MCP Server
    participant OpenAI as OpenAI API

    Slack->>Bolt: app_mention event
    Bolt->>Handler: handle_app_mention
    Handler->>Slack: fetch_thread_history
    Slack-->>Handler: thread history
    Handler->>Handler: clean_mention_text
    Handler->>Handler: _try_add_eyes_reaction
    Handler->>Agent: invoke_agent(question, history)
    Agent->>Agent: get_agent_graph
    Agent->>MCP: load_mcp_tools_once
    alt MCP session not started
        MCP->>Semche: ensure_started
        Semche-->>MCP: session initialized
    end
    MCP->>Semche: load_mcp_tools
    Semche-->>MCP: tools list
    MCP-->>Agent: LangChain tools
    Agent->>Agent: create_agent(model, tools, prompt)
    Agent->>OpenAI: LLM call
    OpenAI-->>Agent: response
    Agent-->>Handler: answer
    Handler->>Slack: say(answer, thread_ts)
```

Sources: [/src/slack_agent/handlers/message.py:138-188](), [/src/slack_agent/agent.py:260-298](), [/src/slack_agent/agent.py:166-214]()

## コンポーネントの責任範囲

各コンポーネントの責任範囲は以下の通りです：

| コンポーネント | 責任範囲 |
|------------|---------|
| Slack Bolt App | Slack統合のエントリポイント、アプリケーション構築 |
| Message Handler | メンションイベントの処理、会話履歴の取得、応答の返信 |
| Agent System | エージェントグラフの生成と実行、応答生成 |
| MCP Connection Manager | 永続MCPセッションの管理、ツールの自動ロード |
| Text Utilities | メンションテキストのクリーニング |
| Configuration | 環境変数からの設定読み込み |

Sources: [/src/slack_agent/bot.py:12-18](), [/src/slack_agent/handlers/message.py:97-188](), [/src/slack_agent/agent.py:26-298](), [/src/slack_agent/text.py:12-20](), [/src/slack_agent/config.py:9-61]()

## まとめ

Slack Agentシステムは、複数のコンポーネントが相互に作用して動作します。Slack Bolt Appがメッセージハンドラーを登録し、Message Handlerがエージェントシステムを呼び出し、Agent SystemがMCP Connection Managerを使用してツールを自動ロードし、エージェントグラフを生成して応答を生成します。各コンポーネントは明確な責任範囲を持ち、疎結合な設計により拡張性と保守性を実現しています。

