<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/src/slack_agent/bot.py](/src/slack_agent/bot.py)
- [/src/slack_agent/handlers/message.py](/src/slack_agent/handlers/message.py)
- [/src/slack_agent/config.py](/src/slack_agent/config.py)
- [/src/slack_agent/text.py](/src/slack_agent/text.py)
- [/src/slack_agent/agent.py](/src/slack_agent/agent.py)
</details>

# Slack統合

Slack Agentは、Slack Boltフレームワークを使用してSlackワークスペースと統合します。Socket Modeを使用してリアルタイムでイベントを受信し、メンションイベントを処理してスレッドに返信します。このページでは、Slack統合の詳細を説明します。

関連ページ: [スレッド処理と会話履歴](page-thread-handling)、[メッセージ処理フロー](page-message-handling)

## Slack Boltアプリケーション

Slack Boltアプリケーションは、`build_app()`関数で構築されます。`SlackSettings`からBot Tokenを取得し、メッセージハンドラーを登録します。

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

### Socket Mode起動

アプリケーションは、`main()`関数でSocket Modeハンドラーを起動します。

```21:34:repo/slack-agent/src/slack_agent/bot.py
def main() -> None:
    """Socket Mode でアプリを起動します。"""
    logging.basicConfig(
        level=logging.INFO,
        format="%(asctime)s %(levelname)s %(name)s - %(message)s",
    )
    logger = logging.getLogger("slack_agent")
    app = build_app()
    settings = SlackSettings.from_env()
    handler = SocketModeHandler(app, settings.app_token)
    # start() はブロッキング呼び出し（外部ライブラリ）なので型未解析として扱う
    logger.info("Starting Socket Mode handler...")
    handler.start()  # type: ignore[no-untyped-call]
```

Sources: [/src/slack_agent/bot.py:21-34]()

## イベントハンドリング

### app_mentionイベント

`app_mention`イベントは、Botがメンションされたときに発生します。`handle_app_mention()`関数がこのイベントを処理します。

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

## リアクション機能

### :eyes:リアクションの付与

応答生成前に:eyes:リアクションを付与して、処理中であることを可視化します。リアクション付与が失敗しても（`missing_scope` / `already_reacted` / `ratelimited`など）応答処理は継続します。

```113:137:repo/slack-agent/src/slack_agent/handlers/message.py
    def _try_add_eyes_reaction(app: App, event: Mapping[str, Any]) -> None:
        """対象メッセージに :eyes: リアクションを付与（失敗しても処理は継続）。"""
        channel = event.get("channel")
        ts = event.get("ts")
        if not channel or not ts:
            logger.debug("Skip adding reaction: missing channel/ts in event")
            return
        try:
            app.client.reactions_add(channel=channel, name="eyes", timestamp=ts)
            logger.info(":eyes: reaction added channel=%s ts=%s", channel, ts)
        except SlackApiError as e:  # pragma: no cover - 詳細分岐は別テストでモック
            err = e.response.get("error") if hasattr(e, "response") else None
            if err == "already_reacted":
                logger.info("Reaction already exists for channel=%s ts=%s", channel, ts)
            elif err == "missing_scope":
                logger.warning("Cannot add reaction (missing_scope) channel=%s ts=%s", channel, ts)
            elif err == "ratelimited":
                logger.warning("Rate limited adding reaction channel=%s ts=%s", channel, ts)
            else:
                logger.warning(
                    "Failed to add :eyes: reaction err=%s channel=%s ts=%s", err, channel, ts
                )
        except Exception as e:
            logger.warning("Unexpected error adding reaction: %s", e)
```

Sources: [/src/slack_agent/handlers/message.py:113-137]()

### エラーハンドリング

リアクション付与時のエラーハンドリングは以下の通りです：

| エラー種別 | 処理 |
|---------|------|
| `already_reacted` | 情報ログを出力し、処理を継続 |
| `missing_scope` | 警告ログを出力し、処理を継続 |
| `ratelimited` | 警告ログを出力し、処理を継続 |
| その他のエラー | 警告ログを出力し、処理を継続 |

Sources: [/src/slack_agent/handlers/message.py:123-136]()

## スレッド返信仕様

Botはメンションイベント受信時、元メッセージの`thread_ts`を参照し、同一スレッド内で返信します。スレッド外からメンションされた場合は、そのメッセージを起点に新規スレッドとして返信します。

```143:144:repo/slack-agent/src/slack_agent/handlers/message.py
        # スレッド返信にする: 返信先の thread_ts は既存の thread_ts または元メッセージの ts
        thread_ts = event.get("thread_ts") or event.get("ts")
```

```182:182:repo/slack-agent/src/slack_agent/handlers/message.py
            say(answer, thread_ts=thread_ts)
```

Sources: [/src/slack_agent/handlers/message.py:143-144](), [/src/slack_agent/handlers/message.py:182]()

## 会話履歴の取得

スレッド内のメンションの場合、`conversations.replies` APIでスレッド履歴を取得し、エージェントに文脈として渡します。

```98:109:repo/slack-agent/src/slack_agent/handlers/message.py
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
```

Sources: [/src/slack_agent/handlers/message.py:98-109]()

### 履歴取得の設定

履歴件数は環境変数`SLACK_HISTORY_LIMIT`で設定できます（デフォルト10、1〜50に正規化）。

```149:154:repo/slack-agent/src/slack_agent/handlers/message.py
            # 環境変数で取得件数を調整（デフォルト10）
            raw_limit = os.getenv("SLACK_HISTORY_LIMIT", "10")
            try:
                limit = max(1, min(50, int(raw_limit)))
            except Exception:
                limit = 10
```

Sources: [/src/slack_agent/handlers/message.py:149-154]()

## メンション整形

メッセージテキストからメンション（`<@U...>`）を除去し、クリーニングされたテキストを取得します。

```12:20:repo/slack-agent/src/slack_agent/text.py
def clean_mention_text(text: str) -> str:
    """メンション（先頭の <@U...>）を取り除き、前後の空白を除去した文字列を返します。

    - 入力テキストが空、またはメンション以外何も残らない場合は "(no message)" を返します。
    - 先頭にメンションがない場合はそのままトリミングのみ行います。
    """
    # 先頭のメンション（<@U...>）とその前後の空白のみを除去し、内部の空白は保持する
    cleaned = _LEADING_MENTION_RE.sub("", text, count=1).strip()
    return cleaned if cleaned else DEFAULT_EMPTY_MESSAGE
```

Sources: [/src/slack_agent/text.py:12-20]()

## 設定管理

Slack統合に必要な設定は、`SlackSettings`クラスで管理されます。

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

### 必須環境変数

| 環境変数 | 説明 | 形式 |
|---------|------|------|
| `SLACK_BOT_TOKEN` | Botユーザートークン | `xoxb-...` |
| `SLACK_APP_TOKEN` | Appレベルトークン（Socket Mode用） | `xapp-...` |

Sources: [/src/slack_agent/config.py:19-20]()

## 非同期処理とイベントループ

Slack Boltの同期ハンドラー内で`asyncio.run()`を使用すると、処理後にイベントループがクローズされ、MCPセッションの下層ストリームも閉じられてしまいます。これを避けるため、プロセス中に存続する専用のイベントループを別スレッドで動かし、そのループ上でエージェント実行を行います。

```33:95:repo/slack-agent/src/slack_agent/handlers/message.py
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


def _stop_background_loop() -> None:
    global _bg_loop
    loop = _bg_loop
    if loop is None:
        return
    try:
        loop.call_soon_threadsafe(loop.stop)
    except Exception:  # noqa: BLE001
        pass
    finally:
        _bg_loop = None


atexit.register(_stop_background_loop)


T = TypeVar("T")


def _run_in_background(coro: Coroutine[Any, Any, T]) -> T:  # noqa: UP047 - 単純な汎用同期ヘルパ
    """永続イベントループでコルーチンを同期的に実行して結果を返す。"""
    if _bg_loop is None:
        _start_background_loop()
    assert _bg_loop is not None  # for type checker
    fut: Future[T] = asyncio.run_coroutine_threadsafe(coro, _bg_loop)
    return fut.result()
```

Sources: [/src/slack_agent/handlers/message.py:33-95]()

## まとめ

Slack Agentは、Slack Boltフレームワークを使用してSlackワークスペースと統合します。Socket Modeを使用してリアルタイムでイベントを受信し、メンションイベントを処理してスレッドに返信します。:eyes:リアクションの自動付与、会話履歴の取得、メンション整形などの機能を提供し、非同期処理と永続イベントループにより、効率的なリソース管理とパフォーマンスを実現しています。

