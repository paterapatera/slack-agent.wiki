<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/src/slack_agent/agent.py](/src/slack_agent/agent.py)
- [/src/slack_agent/config.py](/src/slack_agent/config.py)
- [/src/slack_agent/text.py](/src/slack_agent/text.py)
- [/src/slack_agent/handlers/message.py](/src/slack_agent/handlers/message.py)
- [/README.md](/README.md)
</details>

# エージェントシステム

LangChain Agents API、OpenAI統合、システムプロンプト、ツール利用ポリシーなどのエージェントシステムの詳細を説明します。

関連ページ: [MCP統合とSemche検索](page-mcp-integration.md), [エージェントグラフ生成](page-agent-graph.md)

## LangChain Agents API

LangChain Agents APIを使用して、エージェントグラフを生成し、ツールを統合します。`create_agent()`関数を使用してエージェントグラフを作成します。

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

## OpenAI統合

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

## ツール利用ポリシー

### 検索ツール利用の判断基準

- **社内業務情報**: 要件/仕様/社内コード/社内ドキュメント等が含まれる質問では検索ツール利用を検討
- **一般的な公開情報**: 一般的な公開情報や基礎的な質問（Python基礎・汎用アルゴリズムなど）は検索せず直接回答

Sources: [README.md:116-121]()

### 検索パラメータ

検索時は全文取得を推奨します：
- `include_documents=True`
- `max_content_length=None`

取得本文は回答時に必要部分のみ引用・要約（コードによる強制トリム処理なし）。

Sources: [README.md:120-121]()

## エージェント呼び出し

### invoke_agent関数

`invoke_agent()`関数は、質問と会話履歴を受け取り、エージェントグラフを呼び出して応答を生成します。

```260:298:src/slack_agent/agent.py
async def invoke_agent(question: str, history: list[dict[str, Any]] | None = None) -> str:
    """Agents API 経由で質問を投げ、最終出力文字列を返します。

    Parameters
    - question: 現在のユーザーからの質問（メンション本文クリーニング済み）
    - history: Slack conversations.replies で取得したメッセージ辞書の配列（任意）
    """
    graph = await get_agent_graph()
    try:
        # Slack履歴をLangChainのmessagesへ粗くマッピング
        lc_messages: list[dict[str, str]] = []
        if history:
            for msg in history:
                raw = str(msg.get("text", "")).strip()
                text = clean_mention_text(raw) if raw else ""
                if not text:
                    continue
                # bot_idがあればassistant扱い、なければuser扱い（簡易規則）
                role = "assistant" if msg.get("bot_id") else "user"
                lc_messages.append({"role": role, "content": text})

        # 最後に今回の質問を追加（ユーザーメッセージ）
        lc_messages.append({"role": "user", "content": question})

        state = await graph.ainvoke({
            "messages": lc_messages,
        })
        messages = state.get("messages", [])
        answer_text = None
        if messages:
            last = messages[-1]
            if isinstance(last, AIMessage):
                answer_text = last.content
            else:
                answer_text = getattr(last, "content", None) or getattr(last, "text", None)
        return str(answer_text) if answer_text is not None else ""
    except Exception as e:  # noqa: BLE001
        logger.error("Agent invocation failed: %s", e, exc_info=True)
        raise
```

Sources: [agent.py:260-298]()

### 会話履歴の変換

スレッド履歴のSlackメッセージをLangChainメッセージ形式に変換します。

| Slackメッセージ | LangChainメッセージ |
|----------------|-------------------|
| `{"text": "...", "bot_id": "B123"}` | `{"role": "assistant", "content": "..."}` |
| `{"text": "...", "bot_id": null}` | `{"role": "user", "content": "..."}` |

Sources: [agent.py:272-279]()

## キャッシュメカニズム

エージェントグラフは、プロセス内で一度だけ生成され、キャッシュされます。

```217:220:src/slack_agent/agent.py
# --- Agent graph (async, once) ---
_agent_lock = asyncio.Lock()
_agent_graph: Any | None = None
```

Sources: [agent.py:217-220]()

## まとめ

Slack Agentのエージェントシステムは、LangChain Agents APIを使用してエージェントグラフを生成し、OpenAI APIと統合して応答を生成します。システムプロンプトでツール利用ポリシーを制御し、会話履歴をLangChainメッセージ形式に変換してエージェントに渡します。エージェントグラフはプロセス内で一度だけ生成され、キャッシュされます。

