<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/README.md](/README.md)
- [/pyproject.toml](/pyproject.toml)
- [/src/slack_agent/bot.py](/src/slack_agent/bot.py)
- [/src/slack_agent/config.py](/src/slack_agent/config.py)
- [/src/slack_agent/agent.py](/src/slack_agent/agent.py)
</details>

# セットアップとインストール

依存関係のインストール、uvの使用方法、開発環境の準備、Slack App設定手順などのセットアップ詳細を説明します。

関連ページ: [クイックスタートガイド](page-quick-start.md), [環境変数設定](page-environment-config.md)

## 前提条件

プロジェクトを実行する前に、以下の前提条件を満たしている必要があります：

- **Python 3.12以上**: Pythonの実行環境
- **uv**: Pythonパッケージマネージャー
- **Slack App作成済み**: Botユーザーが有効化されている
- **Socket Mode有効化**: Slack AppでSocket Modeが有効化されている

Sources: [README.md:5-10]()

## 依存関係のインストール

### uv sync

プロジェクト直下で`uv sync`コマンドを実行して依存関係をインストールします。`.venv`が自動作成されます。

```bash
uv sync
```

Sources: [README.md:16-19]()

### 依存関係一覧

プロジェクトの依存関係は`pyproject.toml`で定義されています。

```10:18:pyproject.toml
dependencies = [
    "slack-bolt>=1.18.0,<2.0.0",
    "python-dotenv>=1.0.0,<2.0.0",
    "langchain-core>=1.0.3",
    "langchain-openai>=1.0.2",
    "langchain>=1.0.4",
    "mcp[cli]>=1.20.0",
    "langchain-mcp-adapters>=0.1.0",
]
```

Sources: [pyproject.toml:10-18]()

## 開発環境の準備

### 開発用ツールの導入

開発用ツールをdev依存に追加します。

```bash
uv add --dev ruff mypy
```

Sources: [README.md:133-140]()

### 開発依存関係

開発依存関係は`pyproject.toml`の`dependency-groups`で定義されています。

```49:55:pyproject.toml
[dependency-groups]
dev = [
    "mypy>=1.18.2",
    "pytest>=8.4.2",
    "pytest-asyncio>=1.2.0",
    "ruff>=0.14.3",
]
```

Sources: [pyproject.toml:49-55]()

## Slack App設定手順

### 1. Slack APIで新規Appを作成

Slack APIで新規Appを作成します。

Sources: [README.md:38]()

### 2. Botユーザーを有効化

Slack Appの設定でBotユーザーを有効化します。

Sources: [README.md:39]()

### 3. OAuth & Permissionsでスコープを追加

以下のスコープを追加します：
- `app_mentions:read`
- `chat:write`
- `reactions:write`

Sources: [README.md:40-43]()

### 4. Socket Modeを有効化

Socket Modeを有効化します。

Sources: [README.md:44]()

### 5. トークンの発行

App Token（`xapp-...`）とBot Token（`xoxb-...`）を発行します。

Sources: [README.md:45]()

### 6. 環境変数に設定

`.env`ファイルにトークンを設定します。

```bash
SLACK_BOT_TOKEN=xoxb-...
SLACK_APP_TOKEN=xapp-...
```

Sources: [README.md:46-48]()

### 7. ワークスペースにインストール

スコープ追加後は再インストールが必要です。

Sources: [README.md:49]()

## 環境変数の設定

### .envファイルの作成

`.env.example`を`.env`にコピーし、必要な値を設定します。

```bash
cp .env.example .env
```

Sources: [README.md:23-26]()

### 必須環境変数

以下の環境変数を設定する必要があります：

- `SLACK_BOT_TOKEN`: Botユーザートークン（`xoxb-`で始まる）
- `SLACK_APP_TOKEN`: Appレベルトークン（`xapp-`で始まる、Socket Mode用）
- `OPENAI_API_KEY`: OpenAI APIキー
- `MCP_SEMCHE_PATH`: Semcheリポジトリのルートディレクトリ

Sources: [README.md:28-33](), [config.py:19-20](), [config.py:46]()

## プロジェクト構造

プロジェクトの構造は以下の通りです：

```
repo/slack-agent/
├── src/slack_agent/
│   ├── bot.py              # Slack Boltアプリケーション、エントリポイント
│   ├── agent.py            # エージェントグラフ生成、MCP統合
│   ├── config.py           # 環境変数設定（Slack、OpenAI）
│   ├── handlers/
│   │   └── message.py      # app_mentionイベントハンドラー
│   ├── mcp/
│   │   └── semche.py       # Semche MCPクライアント
│   └── text.py             # テキスト処理ユーティリティ
├── tests/                  # テストファイル
├── README.md               # プロジェクトドキュメント
├── pyproject.toml          # プロジェクト設定、依存関係
└── .env.example            # 環境変数テンプレート
```

Sources: [README.md](), [pyproject.toml]()

## まとめ

Slack Agentのセットアップは、`uv sync`で依存関係をインストールし、`.env`ファイルに環境変数を設定し、Slack Appで必要なスコープとSocket Modeを有効化することで完了します。開発環境の準備には、開発用ツール（ruff、mypy）をdev依存に追加します。

