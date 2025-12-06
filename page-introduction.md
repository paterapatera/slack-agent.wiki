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

Slack Agentは、LangChainのエージェント（OpenAI gpt-5-nano）を使用してSlackメンションに応答するSlack Botスケルトンです。Botがメンションされたとき、エージェントが応答を生成し、スレッドに返信します。MCP（Model Context Protocol）経由でSemche検索ツールを自動ロードして利用する機能も備えています。

関連ページ: [クイックスタートガイド](page-quick-start.md), [アーキテクチャ概要](page-architecture-overview.md)

## プロジェクトの目的

このプロジェクトは、Slackワークスペース内でAIエージェントを活用した対話型アシスタントを提供することを目的としています。主な用途は以下の通りです：

- Slackメンションに対する自動応答
- 社内業務情報（要件/仕様/コード/ドキュメント）の検索と回答
- スレッド内での会話履歴を活用した文脈理解
- MCP経由でのSemche検索ツールの自動統合

Sources: [README.md:1-3]()

## 主要機能

### Slack統合機能

- **メンションイベント処理**: `app_mention`イベントを受信して自動応答
- **スレッド返信**: メンションされたメッセージのスレッド内で返信
- **リアクション機能**: 処理中であることを示す`:eyes:`リアクションの自動付与
- **Socket Mode**: Slack BoltのSocket Modeを使用したリアルタイム通信

Sources: [README.md:70-81](), [bot.py:12-18]()

### エージェントシステム

- **LangChain Agents API**: LangChainのAgents APIを使用したエージェントグラフ生成
- **OpenAI統合**: gpt-5-nanoモデルを使用した応答生成
- **システムプロンプト**: 簡潔な返信とツール利用ポリシーを含むカスタムプロンプト
- **会話履歴管理**: スレッド内の会話履歴を取得してエージェントに文脈として渡す

Sources: [agent.py:222-257](), [agent.py:260-298]()

### MCP統合とSemche検索

- **自動ツールロード**: MCP経由でSemcheの検索・リストなどのツール群を自動ロード
- **永続セッション**: プロセス存続期間中、MCPセッションを維持
- **ツール利用ポリシー**: 社内業務情報に関する質問では検索ツールの利用を推奨

Sources: [README.md:83-128](), [agent.py:166-214]()

## 技術スタック

### コアライブラリ

| ライブラリ | バージョン | 用途 |
|----------|----------|------|
| slack-bolt | >=1.18.0,<2.0.0 | Slack API統合、Socket Mode |
| langchain-core | >=1.0.3 | LangChainコア機能 |
| langchain-openai | >=1.0.2 | OpenAI統合 |
| langchain | >=1.0.4 | Agents API |
| mcp[cli] | >=1.20.0 | Model Context Protocol |
| langchain-mcp-adapters | >=0.1.0 | MCPツールのLangChain統合 |

Sources: [pyproject.toml:10-18]()

### 開発ツール

| ツール | 用途 |
|--------|------|
| ruff | Lintとフォーマット |
| mypy | 型チェック |
| pytest | テスト実行 |

Sources: [pyproject.toml:49-55]()

### 実行環境

- **Python**: 3.12以上
- **パッケージ管理**: uv
- **依存管理**: pyproject.toml（uv形式）

Sources: [README.md:7](), [pyproject.toml:9]()

## プロジェクト構造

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

## 主要コンポーネント

### Slack Bot (`bot.py`)

Slack Boltアプリケーションを構築し、Socket Modeで起動するエントリポイントです。メッセージハンドラーを登録し、アプリケーションを実行します。

Sources: [bot.py:12-33]()

### エージェントシステム (`agent.py`)

LangChain Agents APIを使用してエージェントグラフを生成し、MCP経由でSemcheツールを自動ロードします。MCPConnectionManagerクラスで永続セッションを管理します。

Sources: [agent.py:26-164](), [agent.py:222-257]()

### 設定管理 (`config.py`)

環境変数からSlackとOpenAIの設定を読み込むためのデータクラスを提供します。

Sources: [config.py:9-60]()

## まとめ

Slack Agentは、LangChainエージェントとMCP統合を活用したSlack Botスケルトンです。主要な機能として、Slackメンションへの自動応答、MCP経由のSemche検索ツール統合、スレッド内での会話履歴管理が挙げられます。技術スタックは、slack-bolt、LangChain、OpenAI、MCPを中心に構成されており、Python 3.12以上とuvパッケージマネージャーを使用します。

