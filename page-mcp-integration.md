<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/src/slack_agent/agent.py](/src/slack_agent/agent.py)
- [/src/slack_agent/mcp/semche.py](/src/slack_agent/mcp/semche.py)
- [/src/slack_agent/config.py](/src/slack_agent/config.py)
- [/src/slack_agent/handlers/message.py](/src/slack_agent/handlers/message.py)
- [/src/slack_agent/bot.py](/src/slack_agent/bot.py)
</details>

# MCP統合とSemche検索

Slack Agentは、Model Context Protocol（MCP）経由でSemche検索ツールを自動ロードして利用します。初回呼び出し時にstdio接続でSemche MCPサーバーを起動し、ツール一覧をLangChain Toolに変換して登録します。2回目以降はキャッシュを使用し再接続しません。接続はプロセス存続期間中維持され、終了時に自動クローズされます。

関連ページ: [エージェントシステム](page-agent-system)、[MCP接続管理](page-mcp-connection)

## MCPツールの自動ロード

MCPツールの自動ロードは、`load_mcp_tools_once()`関数で行われます。この関数は、プロセス中1回のみ接続・取得し、後続はキャッシュを返します。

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

## MCP接続管理

MCP接続管理は、`MCPConnectionManager`クラスで実装されます。このクラスは、永続MCPセッションをプロセス内で1回だけ開始・保持するシングルトンです。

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

## 環境変数設定

MCP統合に必要な環境変数は以下の通りです：

| 変数 | 必須 | 説明 |
|------|------|------|
| `MCP_SEMCHE_PATH` | ✅ | Semcheリポジトリのルートディレクトリ（例: `/path/to/semche`）。ディレクトリ必須。 |
| `MCP_SEMCHE_TIMEOUT` | 任意 | 接続・ツール取得のタイムアウト秒（デフォルト 10）。 |
| `SEMCHE_CHROMA_DIR` | 任意 | Semcheサーバプロセスへ引き渡すChroma DBディレクトリ。 |

Sources: [/src/slack_agent/agent.py:59-70]()

## 起動・永続化方法

MCP接続の起動・永続化は以下の手順で行われます：

1. `uv run --directory <MCP_SEMCHE_PATH> python src/semche/mcp_server.py`を使用しstdioセッションを開始（`src/semche/mcp_server.py`が存在必須）
2. `ClientSession.initialize()`をタイムアウト（`safe_timeout = max(1, MCP_SEMCHE_TIMEOUT)`）付きで完了させる
3. `langchain_mcp_adapters.tools.load_mcp_tools`でMCP側ツールをLangChain Toolオブジェクトへ変換
4. ツールとセッションはシングルトン`MCPConnectionManager`にキャッシュされ、プロセス終了時`atexit`でクリーンにクローズ

```81:94:repo/slack-agent/src/slack_agent/agent.py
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
```

Sources: [/src/slack_agent/agent.py:81-94]()

## エラー仕様（フォールバック無し）

MCP接続時のエラー仕様は以下の通りです：

| 条件 | 例外 | ログメッセージ例 |
|------|------|----------------|
| `MCP_SEMCHE_PATH`未設定 | RuntimeError | `MCP_SEMCHE_PATH が未設定` |
| `MCP_SEMCHE_PATH`がディレクトリでない | RuntimeError | `MCP_SEMCHE_PATH はディレクトリを指定してください` |
| サーバスクリプト不存在 (`src/semche/mcp_server.py`) | RuntimeError | `MCP サーバースクリプトが見つかりません` |
| アダプタ未導入 (`langchain_mcp_adapters`) | RuntimeError | `langchain_mcp_adapters が見つかりません` |
| セッション初期化/ツール取得失敗 | RuntimeError | `MCP ツールの自動ロードに失敗しました` |
| ツール0件 | RuntimeError | `MCP から取得できるツールが 0 件でした` |

フォールバックとして手動定義ツールへ切り替える処理はありません。起動は失敗として扱われます。

Sources: [/src/slack_agent/agent.py:61-62](), [/src/slack_agent/agent.py:72-79](), [/src/slack_agent/agent.py:53-57](), [/src/slack_agent/agent.py:204-208]()

## 利用ポリシー（検索の判断基準）

エージェントは、システムプロンプトに基づいて検索ツールの利用を判断します。

### 検索ツール利用を検討する場合

- 社内業務情報（要件/仕様/社内コード/社内ドキュメント等）が含まれる質問

### ツールを使わず直接回答する場合

- 一般的な公開情報や基礎的な質問（Python基礎・汎用アルゴリズムなど）

### 検索パラメータの推奨設定

- `include_documents=True`: ドキュメントを含める
- `max_content_length=None`: 全文取得

取得本文は回答時に必要部分のみ引用・要約（コードによる強制トリム処理なし）。

Sources: [/src/slack_agent/agent.py:243-246]()

## リソースクリーンアップ

MCP接続は、プロセス終了時に`atexit`で自動的にクローズされます。

```147:163:repo/slack-agent/src/slack_agent/agent.py
def _register_atexit_close() -> None:
    def _close_sync() -> None:
        try:
            # 可能なら新しいイベントループでクローズを実行
            loop = asyncio.new_event_loop()
            try:
                loop.run_until_complete(_mcp_manager.close())
            finally:
                loop.close()
        except Exception:
            # ベストエフォート。終了時例外は握りつぶす。
            pass

    atexit.register(_close_sync)


_register_atexit_close()
```

Sources: [/src/slack_agent/agent.py:147-163]()

### 手動クローズ

`MCPConnectionManager.close()`メソッドで手動クローズも可能です。

```123:129:repo/slack-agent/src/slack_agent/agent.py
    async def close(self) -> None:
        await self._safe_close()
        self._tools = None
        self._started = False
        # モジュールキャッシュもクリアして再初期化を許可
        global _cached_tools
        _cached_tools = None
```

Sources: [/src/slack_agent/agent.py:123-129]()

## 注意事項

- 現状stdio接続のみ対応（URL/TCP/WebSocket未対応）
- 接続とセッションはプロセス内で1回のみ初期化され維持されます（永続セッション + ツールメモ化）
- 失敗時はリソースをクリーンアップし再試行可能ですが、成功するまでフォールバック動作（手動定義ツール）はありません

Sources: [/src/slack_agent/agent.py:26-144]()

## Semche MCPクライアント

Semche MCPクライアントは、`src/slack_agent/mcp/semche.py`に実装されています。現時点では本番のMCPクライアント実装に依存せず、環境変数`SEMCHE_MOCK=1`のときにモックレスポンスを返します。

```1:9:repo/slack-agent/src/slack_agent/mcp/semche.py
"""Semche MCP クライアントの薄いラッパー（検索のみ）。

現時点では本番の MCP クライアント実装に依存せず、
環境変数 `SEMCHE_MOCK=1` のときにモックレスポンスを返します。
未設定時は実装準備中のため RuntimeError を送出します。

将来的には modelcontextprotocol などのクライアントを用いて、
STDIO/HTTP いずれかの経路で Semche サーバーへ接続してツールを呼び出します。
```

Sources: [/src/slack_agent/mcp/semche.py:1-9]()

## まとめ

Slack Agentは、Model Context Protocol（MCP）経由でSemche検索ツールを自動ロードして利用します。初回呼び出し時にstdio接続でSemche MCPサーバーを起動し、ツール一覧をLangChain Toolに変換して登録します。2回目以降はキャッシュを使用し再接続しません。接続はプロセス存続期間中維持され、終了時に自動クローズされます。エラー時はフォールバック動作なしで起動失敗として扱われ、リソースをクリーンアップして再試行可能です。

