<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/src/slack_agent/agent.py](/src/slack_agent/agent.py)
- [/src/slack_agent/config.py](/src/slack_agent/config.py)
- [/src/slack_agent/handlers/message.py](/src/slack_agent/handlers/message.py)
- [/src/slack_agent/bot.py](/src/slack_agent/bot.py)
- [/src/slack_agent/text.py](/src/slack_agent/text.py)
</details>

# カスタマイズと拡張

このページでは、Slack Agentプロジェクトのカスタマイズと拡張方法を説明します。システムプロンプトの変更、ツール追加、ハンドラー拡張、設定のカスタマイズ方法などの拡張性に関する説明を提供します。

関連ページ: [エージェントシステム](page-agent-system)、[テストと静的解析](page-testing)

## システムプロンプトの変更

システムプロンプトは、`get_agent_graph()`関数内で定義されています。このプロンプトを変更することで、エージェントの動作をカスタマイズできます。

```241:250:repo/slack-agent/src/slack_agent/agent.py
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

Sources: [/src/slack_agent/agent.py:241-250]()

### カスタマイズ例

システムプロンプトを変更するには、`get_agent_graph()`関数内の`system_prompt`変数を編集します。

```python
system_prompt = (
    "あなたは親切なアシスタントです。"
    "ユーザーの質問に対して、丁寧に回答してください。"
    # ... カスタマイズ内容
)
```

Sources: [/src/slack_agent/agent.py:241-250]()

## ツール追加

MCPツールは、`load_mcp_tools_once()`関数で自動ロードされます。追加のツールを利用するには、MCPサーバー側でツールを追加する必要があります。

```166:214:repo/slack-agent/src/slack_agent/agent.py
async def load_mcp_tools_once() -> list[Any]:
    """MCP セッションから LangChain Tool 群を一度だけ自動ロードして返す。

    要件:
      - langchain_mcp_adapters が必須。未導入/失敗時は RuntimeError。
      - ツール0件や初期化失敗時も RuntimeError。
    キャッシュ:
      - プロセス中 1 回のみ接続・取得し、後続はキャッシュを返す。
    """
    global _cached_tools
    if _cached_tools is not None:
        return _cached_tools

    async with _tools_lock:
        if _cached_tools is not None:
            return _cached_tools

        # 永続セッションが未開始であれば開始
        await _mcp_manager.ensure_started()

        try:
            from langchain_mcp_adapters.tools import load_mcp_tools
        except Exception as e:  # noqa: BLE001
            logger.error("langchain_mcp_adapters が見つかりません: %s", e)
            raise RuntimeError(
                "langchain_mcp_adapters が未導入のため MCP ツールの自動ロードに失敗しました"
            ) from e

        session = _mcp_manager.session
        if session is None:
            raise RuntimeError("MCP セッションが初期化されていません")

        timeout = int(os.getenv("MCP_SEMCHE_TIMEOUT", 10))
        safe_timeout = max(1, timeout)

        try:
            tools = await asyncio.wait_for(load_mcp_tools(session), timeout=safe_timeout)
        except Exception as e:  # noqa: BLE001
            logger.error("MCP ツールの自動ロード中に失敗しました: %s", e, exc_info=True)
            raise RuntimeError("MCP ツールの自動ロードに失敗しました") from e

        if not tools:
            raise RuntimeError("MCP から取得できるツールが 0 件でした")

        tool_list = list(tools)
        _mcp_manager.set_tools(tool_list)
        _cached_tools = tool_list
        logger.info("MCP ツールを %d 件ロードしました", len(_cached_tools))
        return _cached_tools
```

Sources: [/src/slack_agent/agent.py:166-214]()

### 手動ツール追加

手動でツールを追加するには、`get_agent_graph()`関数内でツールリストを拡張します。

```python
tools = await load_mcp_tools_once()
# 手動ツールを追加
custom_tool = CustomTool()
tools.append(custom_tool)
```

Sources: [/src/slack_agent/agent.py:252]()

## ハンドラー拡張

メッセージハンドラーは、`register()`関数で登録されます。新しいハンドラーを追加するには、`register()`関数を拡張します。

```97:110:repo/slack-agent/src/slack_agent/handlers/message.py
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
    logger = logging.getLogger("slack_agent.handlers.message")
```

Sources: [/src/slack_agent/handlers/message.py:97-110]()

### 新しいイベントハンドラーの追加

新しいイベントハンドラーを追加するには、`register()`関数内で新しいデコレータを追加します。

```python
@app.event("message")
def handle_message(event: Mapping[str, Any], say: Say) -> None:
    # カスタム処理
    pass
```

Sources: [/src/slack_agent/handlers/message.py:138]()

## 設定のカスタマイズ

設定は、`config.py`で管理されます。新しい設定を追加するには、新しい設定クラスを追加します。

```9:33:repo/slack-agent/src/slack_agent/config.py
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

Sources: [/src/slack_agent/config.py:9-33]()

### 新しい設定クラスの追加

新しい設定クラスを追加するには、`config.py`に新しいクラスを定義します。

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

Sources: [/src/slack_agent/config.py:9-33]()

## LLM設定のカスタマイズ

LLM設定は、`get_agent_graph()`関数内で定義されています。この設定を変更することで、LLMの動作をカスタマイズできます。

```236:239:repo/slack-agent/src/slack_agent/agent.py
        settings = OpenAISettings.from_env()
        llm = ChatOpenAI(
            model=settings.model, api_key=SecretStr(settings.api_key), temperature=0.7
        )
```

Sources: [/src/slack_agent/agent.py:236-239]()

### カスタマイズ例

LLM設定を変更するには、`ChatOpenAI`のパラメータを調整します。

```python
llm = ChatOpenAI(
    model=settings.model,
    api_key=SecretStr(settings.api_key),
    temperature=0.5,  # 温度を変更
    max_tokens=1000,  # 最大トークン数を設定
)
```

Sources: [/src/slack_agent/agent.py:237-238]()

## まとめ

Slack Agentプロジェクトのカスタマイズと拡張は、システムプロンプトの変更、ツール追加、ハンドラー拡張、設定のカスタマイズなど、様々な方法で実現できます。システムプロンプトを変更することで、エージェントの動作をカスタマイズでき、MCPツールを追加することで、機能を拡張できます。ハンドラーを拡張することで、新しいイベントに対応でき、設定をカスタマイズすることで、動作を調整できます。

