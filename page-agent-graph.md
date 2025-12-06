<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/src/slack_agent/agent.py](/src/slack_agent/agent.py)
- [/src/slack_agent/config.py](/src/slack_agent/config.py)
- [/src/slack_agent/handlers/message.py](/src/slack_agent/handlers/message.py)
- [/README.md](/README.md)
- [/src/slack_agent/text.py](/src/slack_agent/text.py)
</details>

# エージェントグラフ生成

LangChain Agents APIでのエージェントグラフ生成、ツールロード、LLM設定、キャッシュメカニズムの詳細を説明します。

関連ページ: [エージェントシステム](page-agent-system.md), [MCP接続管理](page-mcp-connection.md)

## エージェントグラフ生成

### get_agent_graph関数

`get_agent_graph()`関数は、LangChain Agents APIでcompiled agent graphを生成します（非同期・一度だけ）。

```222:257:src/slack_agent/agent.py
async def get_agent_graph() -> Any:
    """LangChain Agents API で compiled agent graph を生成（非同期・一度だけ）。

    - MCP ツールは load_mcp_tools_once() で自動ロード（失敗時はエラー）。
    - OpenAI 設定とシステムプロンプトは現状踏襲。
    """
    global _agent_graph
    if _agent_graph is not None:
        return _agent_graph

    async with _agent_lock:
        if _agent_graph is not None:
            return _agent_graph

        settings = OpenAISettings.from_env()
        llm = ChatOpenAI(
            model=settings.model, api_key=SecretStr(settings.api_key), temperature=0.7
        )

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

        tools = await load_mcp_tools_once()

        graph: Any = create_agent(model=llm, tools=tools, system_prompt=system_prompt)
        logger.info("Agent graph created with model=%s (tools=%d)", settings.model, len(tools))
        _agent_graph = graph
        return _agent_graph
```

Sources: [agent.py:222-257]()

## ツールロード

### load_mcp_tools_once関数

MCPツールは`load_mcp_tools_once()`関数で自動ロードされます（失敗時はエラー）。

```252:252:src/slack_agent/agent.py
        tools = await load_mcp_tools_once()
```

Sources: [agent.py:252]()

## LLM設定

### ChatOpenAI

`ChatOpenAI`クラスを使用してOpenAI APIと統合します。モデル、APIキー、温度パラメータを設定します。

```236:239:src/slack_agent/agent.py
        settings = OpenAISettings.from_env()
        llm = ChatOpenAI(
            model=settings.model, api_key=SecretStr(settings.api_key), temperature=0.7
        )
```

Sources: [agent.py:236-239]()

### OpenAISettings

`OpenAISettings`クラスは、環境変数からOpenAIの設定を読み込みます。

```36:60:src/slack_agent/config.py
@dataclass(frozen=True)
class OpenAISettings:
    api_key: str
    model: str

    @staticmethod
    def from_env() -> OpenAISettings:
        """環境変数から設定値を読み込みます。

        必須の環境変数:
        - OPENAI_API_KEY: OpenAI API キー

        オプションの環境変数:
        - OPENAI_MODEL: 使用するモデル（デフォルト: gpt-5-nano）
        """
        # .env が存在する場合は読み込む
        load_dotenv()

        api_key = os.getenv("OPENAI_API_KEY")
        model = os.getenv("OPENAI_MODEL", "gpt-5-nano")

        if not api_key:
            raise RuntimeError("OPENAI_API_KEY が設定されていません")

        return OpenAISettings(api_key=api_key, model=model)
```

Sources: [config.py:36-60]()

## システムプロンプト

### プロンプト内容

システムプロンプトは、エージェントの動作を制御するための指示を含みます。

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

## キャッシュメカニズム

### グローバル変数

エージェントグラフは、プロセス内で一度だけ生成され、キャッシュされます。

```217:220:src/slack_agent/agent.py
# --- Agent graph (async, once) ---
_agent_lock = asyncio.Lock()
_agent_graph: Any | None = None
```

Sources: [agent.py:217-220]()

### 二重チェックロッキング

`async with _agent_lock:`を使用して、二重チェックロッキングパターンを実装しています。

```229:234:src/slack_agent/agent.py
    async with _agent_lock:
        if _agent_graph is not None:
            return _agent_graph

        settings = OpenAISettings.from_env()
```

Sources: [agent.py:229-234]()

## create_agent関数

### エージェントグラフの作成

`create_agent()`関数を使用して、エージェントグラフを作成します。

```254:254:src/slack_agent/agent.py
        graph: Any = create_agent(model=llm, tools=tools, system_prompt=system_prompt)
```

Sources: [agent.py:254]()

## ログ出力

### 生成完了ログ

エージェントグラフ生成完了時に、モデル名とツール数をログ出力します。

```255:256:src/slack_agent/agent.py
        logger.info("Agent graph created with model=%s (tools=%d)", settings.model, len(tools))
        _agent_graph = graph
```

Sources: [agent.py:255-256]()

## まとめ

`get_agent_graph()`関数は、LangChain Agents APIでcompiled agent graphを生成します。MCPツールは`load_mcp_tools_once()`関数で自動ロードされ、`ChatOpenAI`クラスでOpenAI APIと統合します。システムプロンプトでエージェントの動作を制御し、エージェントグラフはプロセス内で一度だけ生成され、キャッシュされます。二重チェックロッキングパターンを使用して、スレッドセーフにエージェントグラフを生成します。

