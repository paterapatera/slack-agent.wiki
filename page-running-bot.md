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

エントリポイント、実行方法、Socket Mode起動、ログ設定、予算管理などの実行に関する詳細を説明します。

関連ページ: [セットアップとインストール](page-setup-installation.md), [環境変数設定](page-environment-config.md)

## エントリポイント

### main関数

エントリポイントは`slack_agent.bot:main`です。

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

### プロジェクトスクリプト

`pyproject.toml`でプロジェクトスクリプトとして定義されています。

```20:21:pyproject.toml
[project.scripts]
slack-agent = "slack_agent.bot:main"
```

Sources: [pyproject.toml:20-21]()

## 実行方法

### uv runコマンド

プロジェクト環境でコマンド実行します。

```bash
uv run slack-agent
```

または

```bash
uv run -m slack_agent.bot
```

Sources: [README.md:55-59]()

### 起動後の動作

起動後、SlackでBotにメンションしてメッセージを送ると、エージェントの応答がスレッドで返ります。

Sources: [README.md:62]()

## Socket Mode起動

### SocketModeHandler

`SocketModeHandler`を使用してSocket Modeでアプリを起動します。

```30:32:src/slack_agent/bot.py
    handler = SocketModeHandler(app, settings.app_token)
    # start() はブロッキング呼び出し（外部ライブラリ）なので型未解析として扱う
    logger.info("Starting Socket Mode handler...")
```

Sources: [bot.py:30-32]()

### ブロッキング呼び出し

`handler.start()`はブロッキング呼び出しで、アプリケーションが終了するまで実行を継続します。

```33:33:src/slack_agent/bot.py
    handler.start()  # type: ignore[no-untyped-call]
```

Sources: [bot.py:33]()

## ログ設定

### ログレベルとフォーマット

ログレベルは`INFO`、フォーマットは`%(asctime)s %(levelname)s %(name)s - %(message)s`です。

```23:26:src/slack_agent/bot.py
    logging.basicConfig(
        level=logging.INFO,
        format="%(asctime)s %(levelname)s %(name)s - %(message)s",
    )
```

Sources: [bot.py:23-26]()

### ログ出力例

起動時には以下のようなログが出力されます：

```
2025-01-01 12:00:00 INFO slack_agent - Starting Socket Mode handler...
```

Sources: [bot.py:32]()

## OpenAI利用について

### モデル

使用するモデルは`gpt-5-nano`です（環境変数`OPENAI_MODEL`で変更可能）。

Sources: [README.md:66]()

### 予算管理

OpenAIダッシュボードのUsage limitsで月額上限（例: $10）を設定可能です。

Sources: [README.md:67]()

### プライバシー

API経由のデータは学習に使用されません。

Sources: [README.md:68]()

## 動作確認

### メンション送信

SlackワークスペースでBotにメンションしてメッセージを送ります。

```
@YourBot hello
```

Sources: [README.md:62]()

### 応答確認

スレッド内でエージェントの応答が返ってくることを確認します。

Sources: [README.md:62]()

## トラブルシューティング

### よくある問題

- **トークンエラー**: `SLACK_BOT_TOKEN`または`SLACK_APP_TOKEN`が正しく設定されているか確認してください
- **スコープエラー**: Slack AppのOAuth & Permissionsで必要なスコープが設定されているか確認してください
- **MCP接続エラー**: `MCP_SEMCHE_PATH`が正しく設定され、Semcheサーバースクリプトが存在するか確認してください

Sources: [config.py:28-31](), [agent.py:60-79]()

## まとめ

Slack Agentの実行は、`uv run slack-agent`コマンドでエントリポイント`slack_agent.bot:main`を呼び出します。Socket Modeでアプリを起動し、ログレベル`INFO`でログを出力します。起動後、SlackでBotにメンションしてメッセージを送ると、エージェントの応答がスレッドで返ります。OpenAI APIの使用については、予算管理とプライバシーに注意が必要です。

