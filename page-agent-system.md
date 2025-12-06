<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/src/slack_agent/agent.py](/src/slack_agent/agent.py)
- [/src/slack_agent/config.py](/src/slack_agent/config.py)
- [/src/slack_agent/text.py](/src/slack_agent/text.py)
- [/src/slack_agent/handlers/message.py](/src/slack_agent/handlers/message.py)
- [/src/slack_agent/bot.py](/src/slack_agent/bot.py)
</details>

# エージェントシステム

Slack Agentのエージェントシステムは、LangChain Agents APIを使用してエージェントグラフを生成し、OpenAI gpt-5-nanoモデルとMCPツールを統合して応答を生成します。このページでは、エージェントシステムの詳細を説明します。

関連ページ: [MCP統合とSemche検索](page-mcp-integration)、[エージェントグラフ生成](page-agent-graph)

## エージェントグラフの生成

エージェントグラフは、`get_agent_graph()`関数で生成されます。この関数は、非同期で一度だけ実行され、キャッシュされます。

```222:257:repo/slack-agent/src/slack_agent/agent.py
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

Sources: [/src/slack_agent/agent.py:222-257]()

## OpenAI統合

OpenAI統合は、`ChatOpenAI`クラスを使用して実装されます。モデル名とAPIキーは`OpenAISettings`から取得されます。

```236:239:repo/slack-agent/src/slack_agent/agent.py
        settings = OpenAISettings.from_env()
        llm = ChatOpenAI(
            model=settings.model, api_key=SecretStr(settings.api_key), temperature=0.7
        )
```

Sources: [/src/slack_agent/agent.py:236-239](), [/src/slack_agent/config.py:36-60]()

### OpenAI設定

OpenAI設定は、`OpenAISettings`クラスで管理されます。

```36:60:repo/slack-agent/src/slack_agent/config.py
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

Sources: [/src/slack_agent/config.py:36-60]()

### モデル設定

| 設定項目 | 値 | 説明 |
|---------|-----|------|
| `model` | `gpt-5-nano`（デフォルト） | 使用するOpenAIモデル |
| `temperature` | `0.7` | 生成のランダム性を制御 |

Sources: [/src/slack_agent/agent.py:238](), [/src/slack_agent/config.py:55]()

## システムプロンプト

システムプロンプトは、エージェントの動作を制御するための指示を含みます。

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

### プロンプトの主要な指示

1. **簡潔な返信**: Slackの返信には簡潔に答える
2. **ツール利用の判断**: 社内情報に関する質問では検索ツールを利用、公開一般や基礎的質問では直接回答
3. **検索パラメータ**: `include_documents=True`, `max_content_length=None`を推奨
4. **ファイルタイプ**: `実装内容`、`コード`、`JIRA`が指定可能
5. **要約・引用**: 取得本文は要約・引用で必要部分のみ提示

Sources: [/src/slack_agent/agent.py:241-250]()

## ツール利用ポリシー

エージェントは、システムプロンプトに基づいてツール利用を判断します。

### 検索ツール利用を検討する場合

- 社内情報（仕様/コード/ドキュメント）に関する質問
- 社内業務情報に関する質問

### ツールを使わず直接回答する場合

- 公開一般の情報に関する質問
- 基礎的な質問（Python基礎・汎用アルゴリズムなど）

Sources: [/src/slack_agent/agent.py:243-244]()

## エージェント実行

エージェント実行は、`invoke_agent()`関数で行われます。この関数は、質問と会話履歴を受け取り、エージェントグラフを実行して応答を生成します。

```260:298:repo/slack-agent/src/slack_agent/agent.py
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

Sources: [/src/slack_agent/agent.py:260-298]()

### 会話履歴の処理

会話履歴は、LangChainのメッセージ形式に変換されてエージェントに渡されます。

```270:282:repo/slack-agent/src/slack_agent/agent.py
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
```

Sources: [/src/slack_agent/agent.py:270-282]()

### 応答の抽出

エージェントグラフの実行結果から、最後のAIメッセージの内容を抽出します。

```284:295:repo/slack-agent/src/slack_agent/agent.py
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
```

Sources: [/src/slack_agent/agent.py:284-295]()

## キャッシュメカニズム

エージェントグラフは、プロセス内で一度だけ生成され、キャッシュされます。

```217:221:repo/slack-agent/src/slack_agent/agent.py
# --- Agent graph (async, once) ---
_agent_lock = asyncio.Lock()
_agent_graph: Any | None = None
```

```228:234:repo/slack-agent/src/slack_agent/agent.py
    global _agent_graph
    if _agent_graph is not None:
        return _agent_graph

    async with _agent_lock:
        if _agent_graph is not None:
            return _agent_graph
```

Sources: [/src/slack_agent/agent.py:217-221](), [/src/slack_agent/agent.py:228-234]()

## エラーハンドリング

エージェント実行時のエラーは、ログに記録され、呼び出し元に伝播されます。

```296:298:repo/slack-agent/src/slack_agent/agent.py
    except Exception as e:  # noqa: BLE001
        logger.error("Agent invocation failed: %s", e, exc_info=True)
        raise
```

Sources: [/src/slack_agent/agent.py:296-298]()

## まとめ

Slack Agentのエージェントシステムは、LangChain Agents APIを使用してエージェントグラフを生成し、OpenAI gpt-5-nanoモデルとMCPツールを統合して応答を生成します。システムプロンプトに基づいてツール利用を判断し、会話履歴を文脈として提供することで、より適切な応答を生成します。エージェントグラフはキャッシュされ、効率的なリソース管理を実現しています。

