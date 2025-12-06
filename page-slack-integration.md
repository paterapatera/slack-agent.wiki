<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/src/slack_agent/bot.py](/src/slack_agent/bot.py)
- [/src/slack_agent/handlers/message.py](/src/slack_agent/handlers/message.py)
- [/src/slack_agent/config.py](/src/slack_agent/config.py)
- [/src/slack_agent/text.py](/src/slack_agent/text.py)
- [/README.md](/README.md)
</details>

# Slack統合

Slack Bolt、Socket Mode、イベントハンドリング、リアクション機能などのSlack統合の詳細を説明します。

関連ページ: [スレッド処理と会話履歴](page-thread-handling.md), [メッセージ処理フロー](page-message-handling.md)

## Slack Boltアプリケーション

Slack Boltは、Slack APIを簡単に使用するためのPythonフレームワークです。Slack Agentでは、`App`クラスを使用してアプリケーションを構築し、Socket Modeで起動します。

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

## Socket Mode

Socket Modeは、Webhook URLの設定不要で、リアルタイム通信を実現するSlackの機能です。`SocketModeHandler`を使用してアプリケーションを起動します。

```21:33:src/slack_agent/bot.py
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

Sources: [bot.py:21-33]()

## イベントハンドリング

### app_mentionイベント

`app_mention`イベントは、Botがメンションされたときに発生します。`@app.event("app_mention")`デコレータを使用してハンドラーを登録します。

```138:143:src/slack_agent/handlers/message.py
    @app.event("app_mention")
    def handle_app_mention(event: Mapping[str, Any], say: Say) -> None:
        # event は Slack から送られてくる生のイベントペイロード
        text: str = event.get("text", "")
        cleaned = clean_mention_text(text)
        # スレッド返信にする: 返信先の thread_ts は既存の thread_ts または元メッセージの ts
        thread_ts = event.get("thread_ts") or event.get("ts")
```

Sources: [handlers/message.py:138-143]()

### イベントペイロード

`app_mention`イベントのペイロードには、以下の情報が含まれます：

| フィールド | 説明 |
|----------|------|
| `text` | メッセージテキスト（メンション含む） |
| `channel` | チャンネルID |
| `ts` | メッセージタイムスタンプ |
| `thread_ts` | スレッドタイムスタンプ（スレッド内の場合） |

Sources: [handlers/message.py:141-144]()

## リアクション機能

### :eyes:リアクションの自動付与

応答生成前に`:eyes:`リアクションを付与して、処理中であることを可視化します。

```113:137:src/slack_agent/handlers/message.py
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

Sources: [handlers/message.py:113-137]()

### エラーハンドリング

リアクション付与が失敗しても（`missing_scope` / `already_reacted` / `ratelimited`など）、応答処理は継続します。

Sources: [README.md:80]()

## スレッド返信

### スレッド返信の仕様

Botはメンションイベント受信時、元メッセージの`thread_ts`を参照し、同一スレッド内で返信します。スレッド外からメンションされた場合は、そのメッセージを起点に新規スレッドとして返信します。

```144:144:src/slack_agent/handlers/message.py
        thread_ts = event.get("thread_ts") or event.get("ts")
```

Sources: [README.md:72-73](), [handlers/message.py:144]()

### 返信送信

`say()`関数を使用してスレッドに返信します。

```181:182:src/slack_agent/handlers/message.py
            # 応答をスレッドに返信
            say(answer, thread_ts=thread_ts)
```

Sources: [handlers/message.py:181-182]()

## 設定管理

### SlackSettings

`SlackSettings`クラスは、環境変数からSlackの設定を読み込みます。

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

## 必要なスコープ

Slack Appには以下のスコープが必要です：

| スコープ | 用途 |
|--------|------|
| `app_mentions:read` | メンションイベントの受信 |
| `chat:write` | メッセージの送信 |
| `reactions:write` | リアクションの付与 |

Sources: [README.md:10]()

## まとめ

Slack Agentは、Slack BoltとSocket Modeを使用してSlackと統合しています。`app_mention`イベントを処理し、`:eyes:`リアクションを自動付与して、スレッド内で返信します。`SlackSettings`クラスで環境変数から設定を読み込み、必要なスコープを設定することで動作します。

