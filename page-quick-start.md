<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/README.md](/README.md)
- [/pyproject.toml](/pyproject.toml)
- [/src/slack_agent/bot.py](/src/slack_agent/bot.py)
- [/src/slack_agent/config.py](/src/slack_agent/config.py)
- [/src/slack_agent/agent.py](/src/slack_agent/agent.py)
</details>

# クイックスタートガイド

このガイドでは、Slack Agentプロジェクトを最短でセットアップし、実行するまでの手順を説明します。プロジェクトのセットアップから実行まで、基本的な手順を順を追って説明します。

関連ページ: [プロジェクト概要](page-introduction)、[セットアップとインストール](page-setup-installation)

## 前提条件の確認

プロジェクトを実行する前に、以下の前提条件を満たしていることを確認してください：

- Python 3.12以上がインストールされている
- Slack Appが作成済みで、Botユーザーが有効化されている
- Socket Modeが有効化されている
- Bot Token Scopesが設定されている（`app_mentions:read`, `chat:write`, `reactions:write`）

Sources: [/README.md:5-10]()

## 依存関係のインストール

プロジェクトの依存関係は`uv`を使用してインストールします。

```bash
# プロジェクト直下で依存を同期（.venv が自動作成されます）
uv sync
```

このコマンドを実行すると、`.venv`ディレクトリが自動作成され、必要な依存関係がインストールされます。

Sources: [/README.md:12-19]()

## 環境変数の設定

環境変数は`.env`ファイルに設定します。`.env.example`を`.env`にコピーし、必要な値を設定してください。

```bash
cp .env.example .env
# .env を編集して以下を設定
```

### 必須環境変数

以下の環境変数は必須です：

| 環境変数 | 説明 | 例 |
|---------|------|-----|
| `SLACK_BOT_TOKEN` | Botユーザートークン（xoxb-で始まる） | `xoxb-...` |
| `SLACK_APP_TOKEN` | Appレベルトークン（xapp-で始まる、Socket Mode用） | `xapp-...` |
| `OPENAI_API_KEY` | OpenAI APIキー | `sk-...` |
| `MCP_SEMCHE_PATH` | Semcheリポジトリのルートディレクトリ | `/path/to/semche` |

Sources: [/README.md:21-34](), [/src/slack_agent/config.py:14-33](), [/src/slack_agent/config.py:36-60](), [/src/slack_agent/agent.py:59-62]()

### オプション環境変数

以下の環境変数はオプションです：

| 環境変数 | 説明 | デフォルト値 |
|---------|------|------------|
| `OPENAI_MODEL` | 使用するOpenAIモデル | `gpt-5-nano` |
| `MCP_SEMCHE_TIMEOUT` | MCP接続・ツール取得のタイムアウト秒 | `10` |
| `SEMCHE_CHROMA_DIR` | Semcheサーバプロセスへ引き渡すChroma DBディレクトリ | - |
| `SLACK_HISTORY_LIMIT` | スレッド会話履歴の取得件数 | `10`（1〜50に正規化） |

Sources: [/README.md:87-94](), [/src/slack_agent/config.py:48-49](), [/src/slack_agent/agent.py:64](), [/src/slack_agent/handlers/message.py:149-154]()

## Slack App設定手順

Slack Appの設定は以下の手順で行います：

1. Slack APIで新規Appを作成
2. Botユーザーを有効化
3. OAuth & Permissionsで以下のスコープを追加
   - `app_mentions:read`
   - `chat:write`
   - `reactions:write`
4. Socket Modeを有効化
5. App Token（`xapp-...`）とBot Token（`xoxb-...`）を発行
6. `.env`に下記を記載
   - `SLACK_BOT_TOKEN=xoxb-...`
   - `SLACK_APP_TOKEN=xapp-...`
7. Appをワークスペースにインストール（スコープ追加後は再インストール）

Sources: [/README.md:36-49]()

## プロジェクトの実行

環境変数の設定が完了したら、以下のコマンドでプロジェクトを実行します：

```bash
# プロジェクト環境でコマンド実行
uv run slack-agent
# もしくは
uv run -m slack_agent.bot
```

起動後、SlackでBotにメンションしてメッセージを送ると、エージェントの応答がスレッドで返ります。

Sources: [/README.md:51-62](), [/src/slack_agent/bot.py:21-34]()

## 動作確認

プロジェクトが正常に起動したことを確認するには、以下の手順を実行します：

1. SlackワークスペースでBotにメンションを送信
2. Botが:eyes:リアクションを付与することを確認（処理中であることを示す）
3. スレッド内でBotの応答が返ってくることを確認

Sources: [/src/slack_agent/handlers/message.py:113-137](), [/src/slack_agent/handlers/message.py:138-188]()

## トラブルシューティング

### 環境変数エラー

環境変数が設定されていない場合、以下のエラーが発生します：

- `SLACK_BOT_TOKEN が設定されていません`
- `SLACK_APP_TOKEN が設定されていません`
- `OPENAI_API_KEY が設定されていません`
- `MCP_SEMCHE_PATH が未設定`

これらのエラーが発生した場合は、`.env`ファイルを確認し、必要な環境変数が設定されていることを確認してください。

Sources: [/src/slack_agent/config.py:28-31](), [/src/slack_agent/config.py:57-58](), [/src/slack_agent/agent.py:61-62]()

### MCP接続エラー

MCP接続に失敗した場合、以下のエラーが発生する可能性があります：

- `MCP_SEMCHE_PATH はディレクトリを指定してください`
- `MCP サーバースクリプトが見つかりません`
- `langchain_mcp_adapters が未導入のため MCP ツールの自動ロードに失敗しました`
- `MCP ツールの自動ロードに失敗しました`

これらのエラーが発生した場合は、`MCP_SEMCHE_PATH`が正しいディレクトリを指していること、および`src/semche/mcp_server.py`が存在することを確認してください。

Sources: [/src/slack_agent/agent.py:72-79](), [/src/slack_agent/agent.py:53-57](), [/src/slack_agent/agent.py:204-208]()

## 次のステップ

セットアップが完了したら、以下のページを参照して詳細な情報を確認してください：

- [セットアップとインストール](page-setup-installation): より詳細なセットアップ手順
- [環境変数設定](page-environment-config): 環境変数の詳細な設定方法
- [アーキテクチャ概要](page-architecture-overview): システムアーキテクチャの詳細

## まとめ

このクイックスタートガイドでは、Slack Agentプロジェクトを最短でセットアップし、実行するまでの手順を説明しました。`uv sync`で依存関係をインストールし、`.env`ファイルに必要な環境変数を設定し、`uv run slack-agent`でプロジェクトを実行することで、Slackワークスペース内でAIエージェントを活用した対話型ボットを利用できます。

