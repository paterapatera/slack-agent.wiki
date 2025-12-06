<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/README.md](/README.md)
- [/src/slack_agent/config.py](/src/slack_agent/config.py)
- [/src/slack_agent/agent.py](/src/slack_agent/agent.py)
- [/src/slack_agent/handlers/message.py](/src/slack_agent/handlers/message.py)
- [/src/slack_agent/bot.py](/src/slack_agent/bot.py)
</details>

# 環境変数設定

このページでは、Slack Agentプロジェクトで使用する環境変数の詳細な設定方法を説明します。Slack Bot Token、App Token、OpenAI API Key、MCP設定、履歴制限などの環境変数について説明します。

関連ページ: [セットアップとインストール](page-setup-installation)、[ボットの実行](page-running-bot)

## 環境変数の読み込み

環境変数は、`python-dotenv`を使用して`.env`ファイルから読み込まれます。

```22:23:repo/slack-agent/src/slack_agent/config.py
        # .env が存在する場合は読み込む
        load_dotenv()
```

Sources: [/src/slack_agent/config.py:22-23](), [/src/slack_agent/config.py:51-52]()

## Slack設定

### SLACK_BOT_TOKEN

Botユーザートークン（`xoxb-`で始まる）です。このトークンは、Slack APIへの認証に使用されます。

| 項目 | 値 |
|------|-----|
| 必須 | ✅ |
| 形式 | `xoxb-...` |
| 説明 | Botユーザートークン |

```25:31:repo/slack-agent/src/slack_agent/config.py
        bot = os.getenv("SLACK_BOT_TOKEN")
        app = os.getenv("SLACK_APP_TOKEN")

        if not bot:
            raise RuntimeError("SLACK_BOT_TOKEN が設定されていません")
        if not app:
            raise RuntimeError("SLACK_APP_TOKEN が設定されていません")
```

Sources: [/src/slack_agent/config.py:25-31]()

### SLACK_APP_TOKEN

Appレベルトークン（`xapp-`で始まる、Socket Mode用）です。このトークンは、Socket Mode接続に使用されます。

| 項目 | 値 |
|------|-----|
| 必須 | ✅ |
| 形式 | `xapp-...` |
| 説明 | Appレベルトークン（Socket Mode用） |

Sources: [/src/slack_agent/config.py:25-31]()

## OpenAI設定

### OPENAI_API_KEY

OpenAI APIキーです。このキーは、OpenAI APIへの認証に使用されます。

| 項目 | 値 |
|------|-----|
| 必須 | ✅ |
| 形式 | `sk-...` |
| 説明 | OpenAI APIキー |

```54:58:repo/slack-agent/src/slack_agent/config.py
        api_key = os.getenv("OPENAI_API_KEY")
        model = os.getenv("OPENAI_MODEL", "gpt-5-nano")

        if not api_key:
            raise RuntimeError("OPENAI_API_KEY が設定されていません")
```

Sources: [/src/slack_agent/config.py:54-58]()

### OPENAI_MODEL

使用するOpenAIモデルです。デフォルトは`gpt-5-nano`です。

| 項目 | 値 |
|------|-----|
| 必須 | ❌ |
| デフォルト | `gpt-5-nano` |
| 説明 | 使用するOpenAIモデル |

Sources: [/src/slack_agent/config.py:55]()

## MCP設定

### MCP_SEMCHE_PATH

Semcheリポジトリのルートディレクトリです。このパスは、MCPサーバーの起動に使用されます。

| 項目 | 値 |
|------|-----|
| 必須 | ✅ |
| 形式 | ディレクトリパス |
| 説明 | Semcheリポジトリのルートディレクトリ |

```59:62:repo/slack-agent/src/slack_agent/agent.py
            path = os.getenv("MCP_SEMCHE_PATH", "")
            if not path:
                raise RuntimeError("MCP_SEMCHE_PATH が未設定のため MCP 接続を開始できません")
```

```72:73:repo/slack-agent/src/slack_agent/agent.py
            if not os.path.isdir(path):
                raise RuntimeError(f"MCP_SEMCHE_PATH はディレクトリを指定してください: {path}")
```

Sources: [/src/slack_agent/agent.py:59-62](), [/src/slack_agent/agent.py:72-73]()

### MCP_SEMCHE_TIMEOUT

MCP接続・ツール取得のタイムアウト秒です。デフォルトは`10`秒で、最小値は`1`秒です。

| 項目 | 値 |
|------|-----|
| 必須 | ❌ |
| デフォルト | `10` |
| 最小値 | `1` |
| 説明 | MCP接続・ツール取得のタイムアウト秒 |

```64:65:repo/slack-agent/src/slack_agent/agent.py
            timeout = int(os.getenv("MCP_SEMCHE_TIMEOUT", 10))
            safe_timeout = max(1, timeout)
```

Sources: [/src/slack_agent/agent.py:64-65]()

### SEMCHE_CHROMA_DIR

Semcheサーバプロセスへ引き渡すChroma DBディレクトリです。

| 項目 | 値 |
|------|-----|
| 必須 | ❌ |
| 形式 | ディレクトリパス |
| 説明 | Semcheサーバプロセスへ引き渡すChroma DBディレクトリ |

```67:70:repo/slack-agent/src/slack_agent/agent.py
            chroma_dir = os.getenv("SEMCHE_CHROMA_DIR")
            env = dict(os.environ)
            if chroma_dir:
                env["SEMCHE_CHROMA_DIR"] = chroma_dir
```

Sources: [/src/slack_agent/agent.py:67-70]()

## スレッド履歴設定

### SLACK_HISTORY_LIMIT

スレッド会話履歴の取得件数です。デフォルトは`10`件で、`1`〜`50`に正規化されます。

| 項目 | 値 |
|------|-----|
| 必須 | ❌ |
| デフォルト | `10` |
| 範囲 | `1`〜`50` |
| 説明 | スレッド会話履歴の取得件数 |

```149:154:repo/slack-agent/src/slack_agent/handlers/message.py
            # 環境変数で取得件数を調整（デフォルト10）
            raw_limit = os.getenv("SLACK_HISTORY_LIMIT", "10")
            try:
                limit = max(1, min(50, int(raw_limit)))
            except Exception:
                limit = 10
```

Sources: [/src/slack_agent/handlers/message.py:149-154]()

## 環境変数の設定例

`.env`ファイルの設定例は以下の通りです：

```bash
# Slack設定
SLACK_BOT_TOKEN=xoxb-1234567890-1234567890123-abcdefghijklmnopqrstuvwx
SLACK_APP_TOKEN=xapp-1-A1234567890-1234567890123-abcdefghijklmnopqrstuvwxyz

# OpenAI設定
OPENAI_API_KEY=sk-abcdefghijklmnopqrstuvwxyz1234567890
OPENAI_MODEL=gpt-5-nano

# MCP設定
MCP_SEMCHE_PATH=/path/to/semche
MCP_SEMCHE_TIMEOUT=10
SEMCHE_CHROMA_DIR=/path/to/chroma_db

# スレッド履歴設定
SLACK_HISTORY_LIMIT=10
```

Sources: [/README.md:21-34](), [/src/slack_agent/config.py:9-61](), [/src/slack_agent/agent.py:59-70](), [/src/slack_agent/handlers/message.py:149-154]()

## 環境変数の検証

環境変数が設定されていない場合、以下のエラーが発生します：

### Slack設定エラー

- `SLACK_BOT_TOKEN が設定されていません`
- `SLACK_APP_TOKEN が設定されていません`

Sources: [/src/slack_agent/config.py:28-31]()

### OpenAI設定エラー

- `OPENAI_API_KEY が設定されていません`

Sources: [/src/slack_agent/config.py:57-58]()

### MCP設定エラー

- `MCP_SEMCHE_PATH が未設定のため MCP 接続を開始できません`
- `MCP_SEMCHE_PATH はディレクトリを指定してください`
- `MCP サーバースクリプトが見つかりません`

Sources: [/src/slack_agent/agent.py:61-62](), [/src/slack_agent/agent.py:72-73](), [/src/slack_agent/agent.py:78-79]()

## 環境変数の優先順位

環境変数の優先順位は以下の通りです：

1. システム環境変数
2. `.env`ファイル（`load_dotenv()`で読み込まれる）

Sources: [/src/slack_agent/config.py:22-23]()

## まとめ

Slack Agentプロジェクトで使用する環境変数は、`.env`ファイルに設定します。必須環境変数は`SLACK_BOT_TOKEN`、`SLACK_APP_TOKEN`、`OPENAI_API_KEY`、`MCP_SEMCHE_PATH`です。オプション環境変数は`OPENAI_MODEL`、`MCP_SEMCHE_TIMEOUT`、`SEMCHE_CHROMA_DIR`、`SLACK_HISTORY_LIMIT`です。環境変数が設定されていない場合、適切なエラーメッセージが表示されます。

