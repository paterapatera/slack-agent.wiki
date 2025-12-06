<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/README.md](/README.md)
- [/src/slack_agent/config.py](/src/slack_agent/config.py)
- [/src/slack_agent/agent.py](/src/slack_agent/agent.py)
- [/src/slack_agent/handlers/message.py](/src/slack_agent/handlers/message.py)
- [/src/slack_agent/mcp/semche.py](/src/slack_agent/mcp/semche.py)
</details>

# 環境変数設定

Slack Bot Token、App Token、OpenAI API Key、MCP設定、履歴制限などの環境変数の詳細な設定方法を説明します。

関連ページ: [セットアップとインストール](page-setup-installation.md), [ボットの実行](page-running-bot.md)

## 環境変数一覧

### 必須環境変数

| 変数 | 説明 | 例 |
|------|------|-----|
| `SLACK_BOT_TOKEN` | Botユーザートークン（`xoxb-`で始まる） | `xoxb-1234567890-...` |
| `SLACK_APP_TOKEN` | Appレベルトークン（`xapp-`で始まる、Socket Mode用） | `xapp-1234567890-...` |
| `OPENAI_API_KEY` | OpenAI APIキー | `sk-...` |
| `MCP_SEMCHE_PATH` | Semcheリポジトリのルートディレクトリ | `/path/to/semche` |

Sources: [README.md:28-33](), [config.py:19-20](), [config.py:46](), [agent.py:60-62]()

### 任意環境変数

| 変数 | 説明 | デフォルト値 |
|------|------|------------|
| `OPENAI_MODEL` | 使用するモデル | `gpt-5-nano` |
| `MCP_SEMCHE_TIMEOUT` | 接続・ツール取得のタイムアウト秒 | `10` |
| `SEMCHE_CHROMA_DIR` | Semcheサーバプロセスへ引き渡す Chroma DB ディレクトリ | なし |
| `SLACK_HISTORY_LIMIT` | スレッド会話履歴の取得件数（1〜50に正規化） | `10` |

Sources: [README.md:92-94](), [config.py:55](), [agent.py:64](), [handlers/message.py:150]()

## Slack設定

### SLACK_BOT_TOKEN

Botユーザートークンは、Slack AppのOAuth & Permissionsで発行されます。

```25:31:src/slack_agent/config.py
        bot = os.getenv("SLACK_BOT_TOKEN")
        app = os.getenv("SLACK_APP_TOKEN")

        if not bot:
            raise RuntimeError("SLACK_BOT_TOKEN が設定されていません")
        if not app:
            raise RuntimeError("SLACK_APP_TOKEN が設定されていません")
```

Sources: [config.py:25-31]()

### SLACK_APP_TOKEN

Appレベルトークンは、Slack AppのSocket Modeで発行されます。

Sources: [README.md:30]()

## OpenAI設定

### OPENAI_API_KEY

OpenAI APIキーは、OpenAIのダッシュボードで発行されます。

```54:58:src/slack_agent/config.py
        api_key = os.getenv("OPENAI_API_KEY")
        model = os.getenv("OPENAI_MODEL", "gpt-5-nano")

        if not api_key:
            raise RuntimeError("OPENAI_API_KEY が設定されていません")
```

Sources: [config.py:54-58]()

### OPENAI_MODEL

使用するモデルを指定します。デフォルトは`gpt-5-nano`です。

```236:239:src/slack_agent/agent.py
        settings = OpenAISettings.from_env()
        llm = ChatOpenAI(
            model=settings.model, api_key=SecretStr(settings.api_key), temperature=0.7
        )
```

Sources: [config.py:55](), [agent.py:236-239]()

## MCP設定

### MCP_SEMCHE_PATH

Semcheリポジトリのルートディレクトリを指定します。ディレクトリ必須です。

```60:73:src/slack_agent/agent.py
            # 接続先（Semche MCP サーバ）: 環境変数を利用
            path = os.getenv("MCP_SEMCHE_PATH", "")
            if not path:
                raise RuntimeError("MCP_SEMCHE_PATH が未設定のため MCP 接続を開始できません")

            timeout = int(os.getenv("MCP_SEMCHE_TIMEOUT", 10))
            safe_timeout = max(1, timeout)

            chroma_dir = os.getenv("SEMCHE_CHROMA_DIR")
            env = dict(os.environ)
            if chroma_dir:
                env["SEMCHE_CHROMA_DIR"] = chroma_dir

            if not os.path.isdir(path):
                raise RuntimeError(f"MCP_SEMCHE_PATH はディレクトリを指定してください: {path}")
```

Sources: [agent.py:60-73]()

### MCP_SEMCHE_TIMEOUT

接続・ツール取得のタイムアウト秒を指定します。デフォルトは10秒です。

```64:65:src/slack_agent/agent.py
            timeout = int(os.getenv("MCP_SEMCHE_TIMEOUT", 10))
            safe_timeout = max(1, timeout)
```

Sources: [agent.py:64-65]()

### SEMCHE_CHROMA_DIR

Semcheサーバプロセスへ引き渡す Chroma DB ディレクトリを指定します。

```67:70:src/slack_agent/agent.py
            chroma_dir = os.getenv("SEMCHE_CHROMA_DIR")
            env = dict(os.environ)
            if chroma_dir:
                env["SEMCHE_CHROMA_DIR"] = chroma_dir
```

Sources: [agent.py:67-70]()

## 履歴制限設定

### SLACK_HISTORY_LIMIT

スレッド会話履歴の取得件数を指定します。デフォルトは10件で、1〜50に正規化されます。

```149:154:src/slack_agent/handlers/message.py
            # 環境変数で取得件数を調整（デフォルト10）
            raw_limit = os.getenv("SLACK_HISTORY_LIMIT", "10")
            try:
                limit = max(1, min(50, int(raw_limit)))
            except Exception:
                limit = 10
```

Sources: [handlers/message.py:149-154]()

## .envファイルの例

`.env`ファイルの設定例：

```bash
# Slack
SLACK_BOT_TOKEN=xoxb-1234567890-...
SLACK_APP_TOKEN=xapp-1234567890-...

# OpenAI
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-5-nano

# MCP Semche
MCP_SEMCHE_PATH=/path/to/semche
MCP_SEMCHE_TIMEOUT=10
SEMCHE_CHROMA_DIR=/path/to/chroma

# Slack履歴制限
SLACK_HISTORY_LIMIT=10
```

Sources: [README.md:28-34]()

## 設定の読み込み

### load_dotenv

`.env`ファイルが存在する場合は、`load_dotenv()`で自動的に読み込まれます。

```22:23:src/slack_agent/config.py
        # .env が存在する場合は読み込む
        load_dotenv()
```

Sources: [config.py:22-23](), [config.py:51-52]()

## エラーハンドリング

### 必須環境変数の検証

必須環境変数が設定されていない場合、`RuntimeError`が発生します。

```28:31:src/slack_agent/config.py
        if not bot:
            raise RuntimeError("SLACK_BOT_TOKEN が設定されていません")
        if not app:
            raise RuntimeError("SLACK_APP_TOKEN が設定されていません")
```

Sources: [config.py:28-31](), [config.py:57-58]()

## まとめ

Slack Agentの環境変数設定は、`.env`ファイルに必須環境変数（`SLACK_BOT_TOKEN`、`SLACK_APP_TOKEN`、`OPENAI_API_KEY`、`MCP_SEMCHE_PATH`）と任意環境変数（`OPENAI_MODEL`、`MCP_SEMCHE_TIMEOUT`、`SEMCHE_CHROMA_DIR`、`SLACK_HISTORY_LIMIT`）を設定することで完了します。`load_dotenv()`で自動的に読み込まれ、必須環境変数が設定されていない場合は`RuntimeError`が発生します。

