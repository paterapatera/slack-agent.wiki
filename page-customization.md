<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/src/slack_agent/agent.py](/src/slack_agent/agent.py)
- [/src/slack_agent/config.py](/src/slack_agent/config.py)
- [/src/slack_agent/handlers/message.py](/src/slack_agent/handlers/message.py)
- [/README.md](/README.md)
- [/src/slack_agent/bot.py](/src/slack_agent/bot.py)
</details>

# カスタマイズと拡張

システムプロンプトの変更、ツール追加、ハンドラー拡張、設定のカスタマイズ方法などの拡張性に関する説明を提供します。

関連ページ: [エージェントシステム](page-agent-system.md), [テストと静的解析](page-testing.md)

## システムプロンプトの変更

### プロンプトのカスタマイズ

システムプロンプトは`get_agent_graph()`関数内で定義されています。このプロンプトを変更することで、エージェントの動作をカスタマイズできます。

```241:250:src/slack_agent/agent.py
        system_prompt = (
            "Slackの返信には簡潔に答えてください。"
            "必要に応じて MCP ツール（Semche の検索など）を利用してください。"
            "社内情報(仕様/コード/ドキュメント)や社内業務情報に関する質問では検索ツールの利用を検討。"
            "公開一般や基礎的質問ではツールを使わず直接回答。"
            "検索ツール利用時は include_documents=True, max_content_length=None (全文取得) を推奨。"
            "`file_type`は`実装内容`、`コード`、`JIRA`が指定できます。実装内容はコードを要約した日本語ドキュメントです。"
            "`実装内容`のファイル名はコードのファイル名の後ろに.exp.mdをつけたものです。"
            "取得本文は要約・引用で必要部分のみ提示。"
        )
```

Sources: [agent.py:241-250]()

### カスタマイズ例

システムプロンプトを変更する例：

```python
system_prompt = (
    "あなたは技術的な質問に答えるアシスタントです。"
    "簡潔で正確な回答を心がけてください。"
    # ... カスタム指示を追加
)
```

Sources: [agent.py:241-250]()

## ツール追加

### MCPツールの追加

MCP経由でSemcheの検索ツールを自動ロードしていますが、追加のツールを統合することも可能です。

```252:252:src/slack_agent/agent.py
        tools = await load_mcp_tools_once()
```

Sources: [agent.py:252]()

### カスタムツールの追加

LangChain Toolオブジェクトを作成し、`create_agent()`関数に渡すことで、カスタムツールを追加できます。

```254:254:src/slack_agent/agent.py
        graph: Any = create_agent(model=llm, tools=tools, system_prompt=system_prompt)
```

Sources: [agent.py:254]()

## ハンドラー拡張

### イベントハンドラーの追加

`register()`関数内で、追加のイベントハンドラーを登録できます。

```97:110:src/slack_agent/handlers/message.py
def register(app: App) -> None:
    def fetch_thread_history(channel: str, thread_ts: str, limit: int = 10) -> list[dict[str, Any]]:
        """指定スレッドの履歴をSlack APIで取得し、直近limit件のみ返す。失敗時は空リスト。"""
        try:
            response = app.client.conversations_replies(channel=channel, ts=thread_ts, limit=limit)
            msgs: list[Any] = response.get("messages", [])  # mypy: arbitrary JSON-like
            # 型安全にキャスト（mypy用）。Slack SDKは任意型を返すため保守的にフィルタ
            messages: list[dict[str, Any]] = [m for m in msgs if isinstance(m, dict)]
            # スレッドの時系列順で直近limit件のみ返す
            return messages[-limit:] if len(messages) > limit else messages
        except Exception as e:
            logger.warning(f"Failed to fetch thread history: {e}")
            return []
    """`app_mention` イベントのハンドラーを登録します。"""
```

Sources: [handlers/message.py:97-110]()

### カスタムハンドラーの追加例

```python
@app.event("message")
def handle_message(event, say):
    # カスタム処理
    pass
```

Sources: [handlers/message.py:138]()

## 設定のカスタマイズ

### 環境変数の追加

新しい環境変数を追加し、`config.py`で読み込むことができます。

```9:33:src/slack_agent/config.py
@dataclass(frozen=True)
class SlackSettings:
    bot_token: str
    app_token: str

    @staticmethod
    def from_env() -> SlackSettings:
        """環境変数から設定値を読み込みます。

        必須の環境変数:
        - SLACK_BOT_TOKEN: xoxb- で始まる Bot ユーザートークン
        - SLACK_APP_TOKEN: xapp- で始まる App レベルトークン（Socket Mode 用）
        """
        # .env が存在する場合は読み込む
        load_dotenv()

        bot = os.getenv("SLACK_BOT_TOKEN")
        app = os.getenv("SLACK_APP_TOKEN")

        if not bot:
            raise RuntimeError("SLACK_BOT_TOKEN が設定されていません")
        if not app:
            raise RuntimeError("SLACK_APP_TOKEN が設定されていません")

        return SlackSettings(bot_token=bot, app_token=app)
```

Sources: [config.py:9-33]()

### カスタム設定クラスの追加例

```python
@dataclass(frozen=True)
class CustomSettings:
    custom_value: str

    @staticmethod
    def from_env() -> CustomSettings:
        load_dotenv()
        value = os.getenv("CUSTOM_VALUE", "default")
        return CustomSettings(custom_value=value)
```

Sources: [config.py:9-33]()

## LLM設定の変更

### 温度パラメータの調整

`ChatOpenAI`の温度パラメータを変更することで、応答のランダム性を調整できます。

```236:239:src/slack_agent/agent.py
        settings = OpenAISettings.from_env()
        llm = ChatOpenAI(
            model=settings.model, api_key=SecretStr(settings.api_key), temperature=0.7
        )
```

Sources: [agent.py:236-239]()

### モデルの変更

環境変数`OPENAI_MODEL`で使用するモデルを変更できます。

Sources: [config.py:55]()

## まとめ

Slack Agentは、システムプロンプトの変更、ツール追加、ハンドラー拡張、設定のカスタマイズなど、様々な方法で拡張できます。システムプロンプトを変更することでエージェントの動作をカスタマイズし、LangChain Toolオブジェクトを追加することでカスタムツールを統合できます。イベントハンドラーを追加することで、Slackイベントに対する処理を拡張できます。環境変数と設定クラスを追加することで、新しい設定を管理できます。

