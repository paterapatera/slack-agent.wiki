<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/src/slack_agent/agent.py](/src/slack_agent/agent.py)
- [/README.md](/README.md)
- [/src/slack_agent/config.py](/src/slack_agent/config.py)
- [/src/slack_agent/handlers/message.py](/src/slack_agent/handlers/message.py)
- [/src/slack_agent/mcp/semche.py](/src/slack_agent/mcp/semche.py)
</details>

# MCP接続管理

MCPConnectionManager、永続セッション、シングルトンパターン、エラーハンドリング、リソースクリーンアップなどの接続管理の詳細を説明します。

関連ページ: [MCP統合とSemche検索](page-mcp-integration.md), [エージェントグラフ生成](page-agent-graph.md)

## MCPConnectionManager

### シングルトンパターン

`MCPConnectionManager`クラスは、永続MCPセッションをプロセス内で1回だけ開始・保持するシングルトンです。

```26:42:src/slack_agent/agent.py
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

Sources: [agent.py:26-42]()

### シングルトンインスタンス

モジュールレベルで`_mcp_manager`インスタンスを作成します。

```144:144:src/slack_agent/agent.py
_mcp_manager = MCPConnectionManager()
```

Sources: [agent.py:144]()

## 永続セッション

### ensure_startedメソッド

`ensure_started()`メソッドは、セッションが未開始の場合にセッションを開始します。

```43:103:src/slack_agent/agent.py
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

Sources: [agent.py:43-103]()

### 手動コンテキストマネージャー管理

`stdio_client`と`ClientSession`を手動で`__aenter__`し、`__aexit__`はプロセス終了時に実行します。

Sources: [agent.py:29-30]()

## エラーハンドリング

### 初期化失敗時のクリーンアップ

初期化途中で失敗してもリソースがクリーンアップされます。

```99:103:src/slack_agent/agent.py
            except Exception:
                # 途中まで開いた場合はクリーンアップを試みる
                await self._safe_close()
                self._started = False
                raise
```

Sources: [agent.py:99-103]()

### _safe_closeメソッド

`_safe_close()`メソッドは、セッションとstdio接続を安全にクローズします。

```105:122:src/slack_agent/agent.py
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

Sources: [agent.py:105-122]()

## リソースクリーンアップ

### closeメソッド

`close()`メソッドは、セッションをクローズし、キャッシュをクリアします。

```123:130:src/slack_agent/agent.py
    async def close(self) -> None:
        await self._safe_close()
        self._tools = None
        self._started = False
        # モジュールキャッシュもクリアして再初期化を許可
        global _cached_tools
        _cached_tools = None
```

Sources: [agent.py:123-130]()

### atexit登録

プロセス終了時に`atexit`でクリーンにクローズします。

```147:163:src/slack_agent/agent.py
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

Sources: [agent.py:147-163]()

## ツール管理

### set_tools/get_toolsメソッド

`set_tools()`メソッドと`get_tools()`メソッドでツールを管理します。

```135:141:src/slack_agent/agent.py
    def set_tools(self, tools: list[Any]) -> None:
        self._tools = tools

    def get_tools(self) -> list[Any]:
        if self._tools is None:
            raise RuntimeError("MCP ツールが初期化されていません")
        return self._tools
```

Sources: [agent.py:135-141]()

## セッションアクセス

### sessionプロパティ

`session`プロパティで現在のセッションにアクセスできます。

```131:133:src/slack_agent/agent.py
    @property
    def session(self) -> ClientSession | None:
        return self._session
```

Sources: [agent.py:131-133]()

## まとめ

`MCPConnectionManager`は、永続MCPセッションをプロセス内で1回だけ開始・保持するシングルトンです。`ensure_started()`メソッドでセッションを開始し、`close()`メソッドでセッションをクローズします。初期化失敗時は`_safe_close()`メソッドでリソースをクリーンアップし、プロセス終了時は`atexit`で自動的にクローズします。ツールは`set_tools()`と`get_tools()`メソッドで管理されます。

