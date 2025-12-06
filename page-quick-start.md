<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/README.md](/README.md)
- [/src/slack_agent/bot.py](/src/slack_agent/bot.py)
- [/src/slack_agent/config.py](/src/slack_agent/config.py)
- [/pyproject.toml](/pyproject.toml)
- [/src/slack_agent/agent.py](/src/slack_agent/agent.py)
</details>

# クイックスタートガイド

このガイドでは、Slack Agentプロジェクトのセットアップから実行までの最短手順を説明します。プロジェクトのセットアップ、環境変数の設定、Slack Appの設定、ボットの起動方法を順を追って説明します。

関連ページ: [プロジェクト概要](page-introduction.md), [セットアップとインストール](page-setup-installation.md)

## 前提条件

プロジェクトを実行する前に、以下の前提条件を満たしている必要があります：

- **Python 3.12以上**: Pythonの実行環境
- **Slack App作成済み**: Botユーザーが有効化されている
- **Socket Mode有効化**: Slack AppでSocket Modeが有効化されている
- **Bot Token Scopes**: 以下のスコープが設定されている
  - `app_mentions:read`
  - `chat:write`
  - `reactions:write`

Sources: [README.md:5-10]()

## セットアップ手順

### 1. 依存関係のインストール

プロジェクト直下で`uv sync`コマンドを実行して依存関係をインストールします。`.venv`が自動作成されます。

```bash
uv sync
```

Sources: [README.md:16-19]()

### 2. 環境変数の設定

`.env.example`を`.env`にコピーし、必要な値を設定します。

```bash
cp .env.example .env
```

`.env`ファイルに以下の環境変数を設定します：

```bash
# Slack
SLACK_BOT_TOKEN=xoxb-...
SLACK_APP_TOKEN=xapp-...

# OpenAI（gpt-5-nano）
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-5-nano  # 任意（デフォルト: gpt-5-nano）

# MCP Semche
MCP_SEMCHE_PATH=/path/to/semche
MCP_SEMCHE_TIMEOUT=10  # 任意
SEMCHE_CHROMA_DIR=/path/to/chroma  # 任意

# Slack履歴制限
SLACK_HISTORY_LIMIT=10  # 任意（デフォルト: 10、1〜50に正規化）
```

Sources: [README.md:21-34](), [config.py:14-33](), [config.py:41-60]()

### 3. Slack App設定手順

Slack APIで新規Appを作成し、以下の手順で設定します：

1. **Botユーザーを有効化**: Slack Appの設定でBotユーザーを有効化します
2. **OAuth & Permissions**: 以下のスコープを追加します
   - `app_mentions:read`
   - `chat:write`
   - `reactions:write`
3. **Socket Modeを有効化**: Socket Modeを有効化します
4. **トークンの発行**: App Token（`xapp-...`）とBot Token（`xoxb-...`）を発行します
5. **環境変数に設定**: `.env`ファイルにトークンを設定します
6. **ワークスペースにインストール**: スコープ追加後は再インストールが必要です

Sources: [README.md:36-49]()

## 実行方法

エントリポイントは`slack_agent.bot:main`です。以下のコマンドでボットを起動します：

```bash
# プロジェクト環境でコマンド実行
uv run slack-agent
# もしくは
uv run -m slack_agent.bot
```

起動後、SlackでBotにメンションしてメッセージを送ると、エージェントの応答がスレッドで返ります。

Sources: [README.md:51-62](), [bot.py:21-33](), [pyproject.toml:20-21]()

## 動作確認

ボットが正常に起動したら、以下の手順で動作確認を行います：

1. **SlackワークスペースでBotにメンション**: `@YourBot hello`のようにメンションします
2. **リアクション確認**: メッセージに`:eyes:`リアクションが自動的に付与されます
3. **応答確認**: スレッド内でエージェントの応答が返ってくることを確認します

Sources: [README.md:79-81]()

## トラブルシューティング

### よくある問題

- **トークンエラー**: `SLACK_BOT_TOKEN`または`SLACK_APP_TOKEN`が正しく設定されているか確認してください
- **スコープエラー**: Slack AppのOAuth & Permissionsで必要なスコープが設定されているか確認してください
- **MCP接続エラー**: `MCP_SEMCHE_PATH`が正しく設定され、Semcheサーバースクリプトが存在するか確認してください

Sources: [config.py:28-31](), [agent.py:60-79]()

## 次のステップ

セットアップが完了したら、以下のページを参照して詳細な機能や設定方法を確認してください：

- [セットアップとインストール](page-setup-installation.md): より詳細なセットアップ手順
- [環境変数設定](page-environment-config.md): 環境変数の詳細な設定方法
- [ボットの実行](page-running-bot.md): 実行方法とログ設定の詳細

## まとめ

Slack Agentのクイックスタートは、`uv sync`で依存関係をインストールし、`.env`ファイルに環境変数を設定し、`uv run slack-agent`でボットを起動するだけで完了します。Slack Appの設定で必要なスコープとSocket Modeを有効化することが重要です。

