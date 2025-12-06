<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/src/slack_agent/agent.py](/src/slack_agent/agent.py)
- [/src/slack_agent/config.py](/src/slack_agent/config.py)
- [/src/slack_agent/handlers/message.py](/src/slack_agent/handlers/message.py)
- [/src/slack_agent/bot.py](/src/slack_agent/bot.py)
- [/src/slack_agent/text.py](/src/slack_agent/text.py)
</details>

# エージェントグラフ生成

エージェントグラフは、LangChain Agents APIを使用して生成されます。MCPツールは自動ロードされ、OpenAI設定とシステムプロンプトが適用されます。このページでは、エージェントグラフ生成の詳細を説明します。

関連ページ: [エージェントシステム](page-agent-system)、[MCP接続管理](page-mcp-connection)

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

## 生成フロー

エージェントグラフの生成フローは以下の通りです：

```mermaid
sequenceDiagram
    participant Caller as Caller
    participant Function as get_agent_graph
    participant Config as OpenAISettings
    participant LLM as ChatOpenAI
    participant MCP as load_mcp_tools_once
    participant LangChain as create_agent

    Caller->>Function: get_agent_graph()
    alt Already cached
        Function-->>Caller: return cached graph
    else Not cached
        Function->>Config: from_env()
        Config-->>Function: settings
        Function->>LLM: ChatOpenAI(model, api_key, temperature)
        LLM-->>Function: llm
        Function->>MCP: load_mcp_tools_once()
        MCP-->>Function: tools
        Function->>LangChain: create_agent(llm, tools, prompt)
        LangChain-->>Function: graph
        Function->>Function: cache graph
        Function-->>Caller: return graph
    end
```

Sources: [/src/slack_agent/agent.py:222-257]()

## ツールロード

MCPツールは、`load_mcp_tools_once()`関数で自動ロードされます。この関数は、プロセス中1回のみ接続・取得し、後続はキャッシュを返します。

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

## LLM設定

LLM設定は、`ChatOpenAI`クラスを使用して実装されます。モデル名とAPIキーは`OpenAISettings`から取得されます。

```236:239:repo/slack-agent/src/slack_agent/agent.py
        settings = OpenAISettings.from_env()
        llm = ChatOpenAI(
            model=settings.model, api_key=SecretStr(settings.api_key), temperature=0.7
        )
```

Sources: [/src/slack_agent/agent.py:236-239]()

### LLM設定パラメータ

| パラメータ | 値 | 説明 |
|----------|-----|------|
| `model` | `gpt-5-nano`（デフォルト） | 使用するOpenAIモデル |
| `api_key` | 環境変数から取得 | OpenAI APIキー |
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

### キャッシュの利点

- **パフォーマンス**: エージェントグラフの生成は一度だけ実行されるため、後続の呼び出しは高速
- **リソース効率**: MCPツールのロードも一度だけ実行されるため、リソースを効率的に使用
- **一貫性**: 同じエージェントグラフが使用されるため、動作が一貫している

Sources: [/src/slack_agent/agent.py:228-234]()

## エージェントグラフの実行

エージェントグラフの実行は、`invoke_agent()`関数で行われます。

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

## まとめ

エージェントグラフは、LangChain Agents APIを使用して生成されます。MCPツールは自動ロードされ、OpenAI設定とシステムプロンプトが適用されます。エージェントグラフはキャッシュされ、効率的なリソース管理とパフォーマンスを実現しています。エージェントグラフの実行は、会話履歴を文脈として提供することで、より適切な応答を生成します。

