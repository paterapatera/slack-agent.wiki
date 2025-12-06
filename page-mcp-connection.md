<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/src/slack_agent/agent.py](/src/slack_agent/agent.py)
- [/src/slack_agent/config.py](/src/slack_agent/config.py)
- [/src/slack_agent/handlers/message.py](/src/slack_agent/handlers/message.py)
- [/src/slack_agent/bot.py](/src/slack_agent/bot.py)
- [/src/slack_agent/text.py](/src/slack_agent/text.py)
</details>

# MCP接続管理

MCP接続管理は、`MCPConnectionManager`クラスで実装されます。このクラスは、永続MCPセッションをプロセス内で1回だけ開始・保持するシングルトンです。stdio接続とClientSessionを手動でオープンし、プロセス終了時に自動クローズします。

関連ページ: [MCP統合とSemche検索](page-mcp-integration)、[エージェントグラフ生成](page-agent-graph)

## MCPConnectionManagerクラス

`MCPConnectionManager`は、永続MCPセッションを管理するシングルトンクラスです。

```26:42:repo/slack-agent/src/slack_agent/agent.py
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
```

Sources: [/src/slack_agent/agent.py:26-42]()

## セッション開始

セッション開始は、`ensure_started()`メソッドで行われます。このメソッドは、既に開始されている場合は何もせず、未開始の場合のみセッションを開始します。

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

### セッション開始の処理フロー

```mermaid
sequenceDiagram
    participant Caller as Caller
    participant Manager as MCPConnectionManager
    participant Stdio as stdio_client
    participant Session as ClientSession
    participant Server as Semche MCP Server

    Caller->>Manager: ensure_started()
    alt Already started
        Manager-->>Caller: return (no-op)
    else Not started
        Manager->>Manager: check langchain_mcp_adapters
        Manager->>Manager: validate MCP_SEMCHE_PATH
        Manager->>Stdio: stdio_client(params)
        Stdio->>Server: start server process
        Stdio-->>Manager: (read, write)
        Manager->>Session: ClientSession(read, write)
        Manager->>Session: __aenter__()
        Session-->>Manager: session
        Manager->>Session: initialize()
        Session->>Server: initialize
        Server-->>Session: initialized
        Session-->>Manager: done
        Manager->>Manager: _started = True
        Manager-->>Caller: done
    end
```

Sources: [/src/slack_agent/agent.py:43-103]()

## シングルトンパターン

`MCPConnectionManager`は、モジュールレベルでシングルトンインスタンスとして管理されます。

```144:144:repo/slack-agent/src/slack_agent/agent.py
_mcp_manager = MCPConnectionManager()
```

Sources: [/src/slack_agent/agent.py:144]()

### 二重チェックロッキング

セッション開始時は、二重チェックロッキングパターンを使用して、複数の同時呼び出しを防ぎます。

```44:48:repo/slack-agent/src/slack_agent/agent.py
        if self._started:
            return
        async with self._lock:
            if self._started:
                return
```

Sources: [/src/slack_agent/agent.py:44-48]()

## エラーハンドリング

セッション開始時のエラーハンドリングは以下の通りです：

### エラー条件と処理

| エラー条件 | 例外 | 処理 |
|----------|------|------|
| `langchain_mcp_adapters`未導入 | RuntimeError | エラーログを出力し、例外を送出 |
| `MCP_SEMCHE_PATH`未設定 | RuntimeError | 例外を送出 |
| `MCP_SEMCHE_PATH`がディレクトリでない | RuntimeError | 例外を送出 |
| サーバスクリプト不存在 | RuntimeError | 例外を送出 |
| セッション初期化失敗 | Exception | クリーンアップを実行し、例外を送出 |

Sources: [/src/slack_agent/agent.py:50-57](), [/src/slack_agent/agent.py:61-62](), [/src/slack_agent/agent.py:72-79](), [/src/slack_agent/agent.py:99-103]()

### クリーンアップ処理

初期化途中で失敗した場合、`_safe_close()`メソッドでリソースをクリーンアップします。

```105:122:repo/slack-agent/src/slack_agent/agent.py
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
```

Sources: [/src/slack_agent/agent.py:105-122]()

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

`close()`メソッドで手動クローズも可能です。クローズ後は、キャッシュもクリアされ、再初期化が可能になります。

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

## セッションとツールの管理

### セッション取得

現在のセッションは、`session`プロパティで取得できます。

```131:133:repo/slack-agent/src/slack_agent/agent.py
    @property
    def session(self) -> ClientSession | None:
        return self._session
```

Sources: [/src/slack_agent/agent.py:131-133]()

### ツールの設定と取得

ツールは、`set_tools()`メソッドで設定し、`get_tools()`メソッドで取得できます。

```135:141:repo/slack-agent/src/slack_agent/agent.py
    def set_tools(self, tools: list[Any]) -> None:
        self._tools = tools

    def get_tools(self) -> list[Any]:
        if self._tools is None:
            raise RuntimeError("MCP ツールが初期化されていません")
        return self._tools
```

Sources: [/src/slack_agent/agent.py:135-141]()

## タイムアウト設定

セッション初期化のタイムアウトは、環境変数`MCP_SEMCHE_TIMEOUT`で設定できます（デフォルト10秒、最小1秒）。

```64:65:repo/slack-agent/src/slack_agent/agent.py
            timeout = int(os.getenv("MCP_SEMCHE_TIMEOUT", 10))
            safe_timeout = max(1, timeout)
```

Sources: [/src/slack_agent/agent.py:64-65]()

## まとめ

MCP接続管理は、`MCPConnectionManager`クラスで実装されます。このクラスは、永続MCPセッションをプロセス内で1回だけ開始・保持するシングルトンです。stdio接続とClientSessionを手動でオープンし、プロセス終了時に自動クローズします。二重チェックロッキングパターンにより、複数の同時呼び出しを防ぎ、エラーハンドリングとリソースクリーンアップにより、堅牢な接続管理を実現しています。

