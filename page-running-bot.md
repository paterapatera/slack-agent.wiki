<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/src/slack_agent/bot.py](/src/slack_agent/bot.py)
- [/README.md](/README.md)
- [/pyproject.toml](/pyproject.toml)
- [/src/slack_agent/config.py](/src/slack_agent/config.py)
- [/src/slack_agent/handlers/message.py](/src/slack_agent/handlers/message.py)
</details>

# ボットの実行

このページでは、Slack Agentボットの実行方法について説明します。エントリポイント、実行方法、Socket Mode起動、ログ設定、予算管理などの実行に関する詳細を説明します。

関連ページ: [セットアップとインストール](page-setup-installation)、[環境変数設定](page-environment-config)

## エントリポイント

エントリポイントは`slack_agent.bot:main`です。この関数は、Socket Modeでアプリを起動します。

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

## 実行方法

プロジェクトの実行は、`uv`を使用して以下のコマンドで行います：

```bash
# プロジェクト環境でコマンド実行
uv run slack-agent
# もしくは
uv run -m slack_agent.bot
```

Sources: [/README.md:51-60](), [/pyproject.toml:20-21]()

### 実行コマンドの説明

| コマンド | 説明 |
|---------|------|
| `uv run slack-agent` | プロジェクトスクリプトとして実行 |
| `uv run -m slack_agent.bot` | モジュールとして直接実行 |

Sources: [/README.md:51-60](), [/pyproject.toml:20-21]()

## Socket Mode起動

Socket Mode起動は、`SocketModeHandler`を使用して実装されます。

```29:33:repo/slack-agent/src/slack_agent/bot.py
    settings = SlackSettings.from_env()
    handler = SocketModeHandler(app, settings.app_token)
    # start() はブロッキング呼び出し（外部ライブラリ）なので型未解析として扱う
    logger.info("Starting Socket Mode handler...")
    handler.start()  # type: ignore[no-untyped-call]
```

Sources: [/src/slack_agent/bot.py:29-33]()

### Socket Modeの動作

Socket Modeは、Slack APIとの接続を維持し、リアルタイムでイベントを受信します。`handler.start()`はブロッキング呼び出しで、プロセスが終了するまで実行を継続します。

Sources: [/src/slack_agent/bot.py:32-33]()

## ログ設定

ログ設定は、`logging.basicConfig()`を使用して実装されます。

```23:26:repo/slack-agent/src/slack_agent/bot.py
    logging.basicConfig(
        level=logging.INFO,
        format="%(asctime)s %(levelname)s %(name)s - %(message)s",
    )
```

Sources: [/src/slack_agent/bot.py:23-26]()

### ログレベルの設定

| 設定項目 | 値 | 説明 |
|---------|-----|------|
| `level` | `logging.INFO` | ログレベル |
| `format` | `"%(asctime)s %(levelname)s %(name)s - %(message)s"` | ログフォーマット |

Sources: [/src/slack_agent/bot.py:24-25]()

## アプリケーション構築

アプリケーション構築は、`build_app()`関数で行われます。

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

## 起動後の動作

起動後、SlackでBotにメンションしてメッセージを送ると、エージェントの応答がスレッドで返ります。

Sources: [/README.md:62]()

### 動作フロー

```mermaid
sequenceDiagram
    participant User as User
    participant Slack as Slack Workspace
    participant Bot as Slack Agent Bot
    participant Agent as Agent System

    User->>Slack: @bot mention message
    Slack->>Bot: app_mention event
    Bot->>Bot: handle_app_mention
    Bot->>Agent: invoke_agent
    Agent-->>Bot: answer
    Bot->>Slack: thread reply
    Slack-->>User: bot response
```

Sources: [/src/slack_agent/handlers/message.py:138-188]()

## OpenAI利用について

### モデル設定

使用するモデルは、環境変数`OPENAI_MODEL`で設定できます（デフォルト: `gpt-5-nano`）。

Sources: [/README.md:64-68](), [/src/slack_agent/config.py:55]()

### 予算管理

OpenAIダッシュボードのUsage limitsで月額上限（例: $10）を設定可能です。

Sources: [/README.md:67]()

### プライバシー

API経由のデータは学習に使用されません。

Sources: [/README.md:68]()

## 実行時の注意事項

### 環境変数の確認

実行前に、以下の環境変数が設定されていることを確認してください：

- `SLACK_BOT_TOKEN`
- `SLACK_APP_TOKEN`
- `OPENAI_API_KEY`
- `MCP_SEMCHE_PATH`

Sources: [/src/slack_agent/config.py:14-33](), [/src/slack_agent/config.py:36-60](), [/src/slack_agent/agent.py:59-62]()

### エラーハンドリング

実行時にエラーが発生した場合、ログにエラー情報が記録されます。エラーメッセージを確認し、適切に対処してください。

Sources: [/src/slack_agent/handlers/message.py:184-188]()

## まとめ

Slack Agentボットの実行は、`uv run slack-agent`コマンドで行います。エントリポイントは`slack_agent.bot:main`で、Socket Modeでアプリを起動します。ログ設定により、実行時の情報が記録されます。起動後、SlackでBotにメンションしてメッセージを送ると、エージェントの応答がスレッドで返ります。OpenAI APIの利用については、予算管理とプライバシーに注意が必要です。

