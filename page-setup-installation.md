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

このページでは、Slack Agentプロジェクトのセットアップとインストール手順を詳細に説明します。依存関係のインストール、uvの使用方法、開発環境の準備、Slack App設定手順などを含みます。

関連ページ: [クイックスタートガイド](page-quick-start)、[環境変数設定](page-environment-config)

## 前提条件

プロジェクトを実行するには、以下の前提条件を満たす必要があります：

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

### 主要な依存関係

プロジェクトの主要な依存関係は以下の通りです：

| パッケージ | バージョン | 用途 |
|---------|---------|------|
| slack-bolt | >=1.18.0,<2.0.0 | Slack統合フレームワーク |
| langchain-core | >=1.0.3 | LangChainコア機能 |
| langchain-openai | >=1.0.2 | OpenAI統合 |
| langchain | >=1.0.4 | LangChain Agents API |
| mcp[cli] | >=1.20.0 | Model Context Protocol |
| langchain-mcp-adapters | >=0.1.0 | MCPツールのLangChain統合 |

Sources: [/pyproject.toml:10-18]()

### 開発依存関係

開発環境では以下のツールが使用可能です：

| ツール | バージョン | 用途 |
|------|---------|------|
| mypy | >=1.18.2 | 型チェック |
| pytest | >=8.4.2 | テストフレームワーク |
| pytest-asyncio | >=1.2.0 | 非同期テストサポート |
| ruff | >=0.14.3 | リンターとフォーマッター |

Sources: [/pyproject.toml:49-55]()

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

1. **Slack APIで新規Appを作成**
2. **Botユーザーを有効化**
3. **OAuth & Permissionsで以下のスコープを追加**
   - `app_mentions:read`
   - `chat:write`
   - `reactions:write`
4. **Socket Modeを有効化**
5. **App Token（`xapp-...`）とBot Token（`xoxb-...`）を発行**
6. **`.env`に下記を記載**
   - `SLACK_BOT_TOKEN=xoxb-...`
   - `SLACK_APP_TOKEN=xapp-...`
7. **Appをワークスペースにインストール**（スコープ追加後は再インストール）

Sources: [/README.md:36-49]()

## 開発ツールの導入

開発用ツールを導入するには、以下のコマンドを実行します：

```bash
# 開発用ツールを dev 依存に追加
uv add --dev ruff mypy
```

### 開発ツールの実行

開発ツールは以下のコマンドで実行できます：

```bash
# Lint（ruff）
uv run ruff check . --fix

# 型チェック（mypy）
uv run mypy src
```

Sources: [/README.md:131-140]()

## プロジェクト構造

プロジェクトの主要なディレクトリ構造は以下の通りです：

```
repo/slack-agent/
├── src/slack_agent/
│   ├── bot.py              # エントリポイントとSlack Bolt App構築
│   ├── agent.py            # エージェントシステムとMCP統合
│   ├── config.py           # 設定管理
│   ├── text.py             # テキスト処理ユーティリティ
│   ├── handlers/
│   │   └── message.py      # メッセージハンドラー
│   └── mcp/
│       └── semche.py       # Semche MCPクライアント
├── tests/                  # テストファイル
├── README.md               # プロジェクトドキュメント
└── pyproject.toml          # プロジェクト設定と依存関係
```

Sources: [/README.md](), [/pyproject.toml]()

## 実行方法

プロジェクトの実行は、`uv`を使用して以下のコマンドで行います：

```bash
# プロジェクト環境でコマンド実行
uv run slack-agent
# もしくは
uv run -m slack_agent.bot
```

エントリポイントは`slack_agent.bot:main`です。

Sources: [/README.md:51-60](), [/pyproject.toml:20-21](), [/src/slack_agent/bot.py:21-34]()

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

## まとめ

Slack Agentプロジェクトのセットアップとインストールは、`uv sync`で依存関係をインストールし、`.env`ファイルに必要な環境変数を設定し、Slack Appを設定することで完了します。開発ツールの導入により、コードの品質管理とテストが可能になります。プロジェクトの実行は`uv run slack-agent`コマンドで行い、動作確認はSlackワークスペースでBotにメンションを送信することで行います。

