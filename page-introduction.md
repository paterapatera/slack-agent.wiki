<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/README.md](/README.md)
- [/pyproject.toml](/pyproject.toml)
- [/src/slack_agent/bot.py](/src/slack_agent/bot.py)
- [/src/slack_agent/agent.py](/src/slack_agent/agent.py)
- [/src/slack_agent/config.py](/src/slack_agent/config.py)
</details>

# プロジェクト概要

Slack Agentは、Slack Botスケルトンプロジェクトです。Botがメンションされたときに、LangChainのエージェント（OpenAI gpt-5-nano）を使用して応答を生成し、スレッドに返信します。MCP（Model Context Protocol）経由でSemche検索ツールを自動ロードし、社内情報やコードベースに関する質問に対して検索機能を活用できます。

このプロジェクトは、Slack Boltフレームワークを使用してSlack統合を実現し、Socket Modeで動作します。エージェントシステムはLangChain Agents APIを基盤とし、非同期処理と永続的なMCPセッション管理を備えています。

関連ページ: [クイックスタートガイド](page-quick-start)、[アーキテクチャ概要](page-architecture-overview)

## プロジェクトの目的と主要機能

Slack Agentプロジェクトは、Slackワークスペース内でAIエージェントを活用した対話型ボットを提供することを目的としています。主要な機能は以下の通りです：

- **Slack統合**: Slack Boltを使用したメンションイベントの処理とスレッド返信
- **AIエージェント**: LangChain Agents APIとOpenAI gpt-5-nanoモデルによる応答生成
- **MCP統合**: Model Context Protocol経由でのSemche検索ツール自動ロード
- **会話履歴管理**: スレッド内の会話履歴を取得し、エージェントに文脈として提供
- **リアクション機能**: 処理中であることを示す:eyes:リアクションの自動付与

Sources: [/README.md:1-3](), [/src/slack_agent/bot.py:12-18]()

## 技術スタック

### コア依存関係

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

### 開発ツール

開発環境では以下のツールが使用可能です：

| ツール | 用途 |
|------|------|
| ruff | リンターとフォーマッター |
| mypy | 型チェック |
| pytest | テストフレームワーク |

Sources: [/pyproject.toml:49-55](), [/README.md:131-160]()

### Python要件

プロジェクトはPython 3.12以上を必要とします。

Sources: [/pyproject.toml:9]()

## システムアーキテクチャ概要

Slack Agentのアーキテクチャは、以下の主要コンポーネントで構成されています：

```mermaid
graph TD
    A[Slack Workspace] -->|app_mention event| B[Slack Bolt App]
    B -->|register handler| C[Message Handler]
    C -->|fetch history| D[Slack API]
    C -->|invoke agent| E[Agent System]
    E -->|load tools| F[MCP Connection Manager]
    F -->|stdio connection| G[Semche MCP Server]
    E -->|LLM call| H[OpenAI API]
    E -->|generate response| C
    C -->|thread reply| A
```

Sources: [/src/slack_agent/bot.py:12-18](), [/src/slack_agent/handlers/message.py:97-110](), [/src/slack_agent/agent.py:26-144]()

### 主要コンポーネント

1. **Slack Bolt App** (`bot.py`): Slack統合のエントリポイント
2. **Message Handler** (`handlers/message.py`): メンションイベントの処理と会話履歴の取得
3. **Agent System** (`agent.py`): LangChain Agents APIを使用したエージェントグラフの生成と実行
4. **MCP Connection Manager** (`agent.py`): 永続的なMCPセッションの管理
5. **Configuration** (`config.py`): 環境変数からの設定読み込み

Sources: [/src/slack_agent/bot.py:12-18](), [/src/slack_agent/agent.py:26-144](), [/src/slack_agent/config.py:9-61]()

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
uv run slack-agent
# もしくは
uv run -m slack_agent.bot
```

エントリポイントは`slack_agent.bot:main`です。

Sources: [/README.md:51-60](), [/pyproject.toml:20-21](), [/src/slack_agent/bot.py:21-34]()

## 前提条件

プロジェクトを実行するには、以下の前提条件を満たす必要があります：

- Python 3.12+
- Slack Appの作成（Botユーザー有効）
- Socket Modeの有効化
- Bot Token Scopes: `app_mentions:read`, `chat:write`, `reactions:write`

Sources: [/README.md:5-10]()

## まとめ

Slack Agentは、Slackワークスペース内でAIエージェントを活用した対話型ボットを提供するプロジェクトです。LangChain Agents APIとOpenAI gpt-5-nanoモデルを使用して応答を生成し、MCP経由でSemche検索ツールを自動ロードすることで、社内情報やコードベースに関する質問に対して検索機能を活用できます。Slack Boltフレームワークを使用したSlack統合、Socket Modeでの動作、非同期処理と永続的なMCPセッション管理を備えた堅牢なシステムアーキテクチャを実現しています。

