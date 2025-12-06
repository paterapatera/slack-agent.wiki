<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/src/slack_agent/handlers/message.py](/src/slack_agent/handlers/message.py)
- [/src/slack_agent/agent.py](/src/slack_agent/agent.py)
- [/src/slack_agent/text.py](/src/slack_agent/text.py)
- [/src/slack_agent/bot.py](/src/slack_agent/bot.py)
- [/src/slack_agent/config.py](/src/slack_agent/config.py)
</details>

# データフロー

Slack Agentシステムでは、Slackメッセージ受信からエージェント応答生成、返信までのデータフローが複数のステップで処理されます。このページでは、各処理ステップとデータの流れを詳細に説明します。

関連ページ: [アーキテクチャ概要](page-architecture-overview)、[メッセージ処理フロー](page-message-handling)

## データフロー概要

システムのデータフローは以下のステップで構成されます：

```mermaid
graph TD
    A[Slack Workspace] -->|1. app_mention event| B[Message Handler]
    B -->|2. fetch_thread_history| C[Slack API]
    C -->|3. thread history| B
    B -->|4. clean_mention_text| D[Text Utilities]
    D -->|5. cleaned text| B
    B -->|6. _try_add_eyes_reaction| A
    B -->|7. invoke_agent| E[Agent System]
    E -->|8. get_agent_graph| F[Agent Graph]
    F -->|9. load_mcp_tools_once| G[MCP Connection Manager]
    G -->|10. tools| F
    F -->|11. LLM call| H[OpenAI API]
    H -->|12. response| F
    F -->|13. answer| E
    E -->|14. answer| B
    B -->|15. say| A
```

Sources: [/src/slack_agent/handlers/message.py:138-188](), [/src/slack_agent/agent.py:260-298]()

## 詳細なデータフロー

### ステップ1: イベント受信

Slackワークスペースから`app_mention`イベントが受信されます。イベントには、メッセージテキスト、チャンネルID、タイムスタンプ、スレッドタイムスタンプなどの情報が含まれます。

```138:145:repo/slack-agent/src/slack_agent/handlers/message.py
    @app.event("app_mention")
    def handle_app_mention(event: Mapping[str, Any], say: Say) -> None:
        # event は Slack から送られてくる生のイベントペイロード
        text: str = event.get("text", "")
        cleaned = clean_mention_text(text)
        # スレッド返信にする: 返信先の thread_ts は既存の thread_ts または元メッセージの ts
        thread_ts = event.get("thread_ts") or event.get("ts")
        channel = event.get("channel")
```

Sources: [/src/slack_agent/handlers/message.py:138-145]()

### ステップ2-3: 会話履歴の取得

スレッド内の会話履歴を取得します。`fetch_thread_history()`関数がSlack APIを呼び出し、直近のメッセージを取得します。

```98:109:repo/slack-agent/src/slack_agent/handlers/message.py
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
```

```146:160:repo/slack-agent/src/slack_agent/handlers/message.py
        # スレッド履歴を取得
        history: list[dict[str, Any]] = []
        if channel and thread_ts:
            # 環境変数で取得件数を調整（デフォルト10）
            raw_limit = os.getenv("SLACK_HISTORY_LIMIT", "10")
            try:
                limit = max(1, min(50, int(raw_limit)))
            except Exception:
                limit = 10
            history = fetch_thread_history(channel, thread_ts, limit=limit)
            # 直近イベント（現在のメッセージ）が含まれている場合は除外して二重投入を防ぐ
            current_ts = event.get("ts")
            if current_ts:
                history = [m for m in history if m.get("ts") != current_ts]
        logger.info("Fetched thread history: %d messages", len(history))
```

Sources: [/src/slack_agent/handlers/message.py:98-109](), [/src/slack_agent/handlers/message.py:146-160]()

### ステップ4-5: メンションテキストのクリーニング

メッセージテキストからメンション（`<@U...>`）を除去し、クリーニングされたテキストを取得します。

```12:20:repo/slack-agent/src/slack_agent/text.py
def clean_mention_text(text: str) -> str:
    """メンション（先頭の <@U...>）を取り除き、前後の空白を除去した文字列を返します。

    - 入力テキストが空、またはメンション以外何も残らない場合は "(no message)" を返します。
    - 先頭にメンションがない場合はそのままトリミングのみ行います。
    """
    # 先頭のメンション（<@U...>）とその前後の空白のみを除去し、内部の空白は保持する
    cleaned = _LEADING_MENTION_RE.sub("", text, count=1).strip()
    return cleaned if cleaned else DEFAULT_EMPTY_MESSAGE
```

Sources: [/src/slack_agent/text.py:12-20](), [/src/slack_agent/handlers/message.py:142]()

### ステップ6: リアクションの付与

応答生成前に:eyes:リアクションを付与して、処理中であることを可視化します。

```113:137:repo/slack-agent/src/slack_agent/handlers/message.py
    def _try_add_eyes_reaction(app: App, event: Mapping[str, Any]) -> None:
        """対象メッセージに :eyes: リアクションを付与（失敗しても処理は継続）。"""
        channel = event.get("channel")
        ts = event.get("ts")
        if not channel or not ts:
            logger.debug("Skip adding reaction: missing channel/ts in event")
            return
        try:
            app.client.reactions_add(channel=channel, name="eyes", timestamp=ts)
            logger.info(":eyes: reaction added channel=%s ts=%s", channel, ts)
        except SlackApiError as e:  # pragma: no cover - 詳細分岐は別テストでモック
            err = e.response.get("error") if hasattr(e, "response") else None
            if err == "already_reacted":
                logger.info("Reaction already exists for channel=%s ts=%s", channel, ts)
            elif err == "missing_scope":
                logger.warning("Cannot add reaction (missing_scope) channel=%s ts=%s", channel, ts)
            elif err == "ratelimited":
                logger.warning("Rate limited adding reaction channel=%s ts=%s", channel, ts)
            else:
                logger.warning(
                    "Failed to add :eyes: reaction err=%s channel=%s ts=%s", err, channel, ts
                )
        except Exception as e:
            logger.warning("Unexpected error adding reaction: %s", e)
```

```168:169:repo/slack-agent/src/slack_agent/handlers/message.py
        # 応答生成前に :eyes: リアクションを追加して「処理中」であることを可視化
        _try_add_eyes_reaction(app, event)
```

Sources: [/src/slack_agent/handlers/message.py:113-137](), [/src/slack_agent/handlers/message.py:168-169]()

### ステップ7-14: エージェント実行と応答生成

エージェントシステムに質問を投げ、応答を生成します。この処理は、永続イベントループ上で非同期に実行されます。

```171:179:repo/slack-agent/src/slack_agent/handlers/message.py
        try:
            # エージェントに質問を投げて応答を取得（永続ループ上で実行）
            # 履歴も渡す（今後の拡張で利用）。ただし古いシグネチャ互換のためフォールバックあり。
            try:
                answer = _run_in_background(invoke_agent(cleaned, history=history))
            except TypeError:
                # 旧版のinvoke_agent(question: str)のみのモック等に対応
                answer = _run_in_background(invoke_agent(cleaned))
            logger.info("Agent answer: %r", answer)
```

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

Sources: [/src/slack_agent/handlers/message.py:171-179](), [/src/slack_agent/agent.py:260-298]()

### ステップ15: 応答の返信

生成された応答をスレッド内に返信します。

```181:188:repo/slack-agent/src/slack_agent/handlers/message.py
            # 応答をスレッドに返信
            say(answer, thread_ts=thread_ts)

        except Exception as e:
            # エラーハンドリング: ユーザーフレンドリーなメッセージを返信
            error_message = f"申し訳ありません。エラーが発生しました: {e}"
            logger.error("Error invoking agent: %s", e, exc_info=True)
            say(error_message, thread_ts=thread_ts)
```

Sources: [/src/slack_agent/handlers/message.py:181-188]()

## シーケンス図

データフローのシーケンス図は以下の通りです：

```mermaid
sequenceDiagram
    participant Slack as Slack Workspace
    participant Handler as Message Handler
    participant TextUtil as Text Utilities
    participant Agent as Agent System
    participant Graph as Agent Graph
    participant MCP as MCP Connection Manager
    participant OpenAI as OpenAI API

    Slack->>Handler: app_mention event
    Handler->>Slack: conversations_replies
    Slack-->>Handler: thread history
    Handler->>TextUtil: clean_mention_text
    TextUtil-->>Handler: cleaned text
    Handler->>Slack: reactions_add(:eyes:)
    Handler->>Agent: invoke_agent(question, history)
    Agent->>Graph: get_agent_graph
    Graph->>MCP: load_mcp_tools_once
    MCP-->>Graph: tools
    Graph->>OpenAI: LLM call with messages
    OpenAI-->>Graph: AI response
    Graph-->>Agent: answer
    Agent-->>Handler: answer
    Handler->>Slack: say(answer, thread_ts)
```

Sources: [/src/slack_agent/handlers/message.py:138-188](), [/src/slack_agent/agent.py:260-298]()

## 会話履歴の処理

会話履歴は、LangChainのメッセージ形式に変換されてエージェントに渡されます。変換処理は以下の通りです：

1. **履歴の取得**: Slack APIからスレッド履歴を取得
2. **重複除外**: 現在のメッセージと同一`ts`の履歴要素を除外
3. **メンション整形**: 履歴内の各メッセージからメンションを除去
4. **ロール判定**: `bot_id`があれば`assistant`、なければ`user`として扱う
5. **メッセージ構築**: LangChainのメッセージ形式に変換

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

## エラーハンドリング

データフローの各ステップでエラーが発生した場合の処理は以下の通りです：

- **会話履歴取得失敗**: 警告ログを出力し、履歴なしで応答を継続
- **リアクション付与失敗**: エラーをログに記録するが、処理は継続
- **エージェント実行失敗**: エラーメッセージをユーザーに返信

```107:109:repo/slack-agent/src/slack_agent/handlers/message.py
        except Exception as e:
            logger.warning(f"Failed to fetch thread history: {e}")
            return []
```

```184:188:repo/slack-agent/src/slack_agent/handlers/message.py
        except Exception as e:
            # エラーハンドリング: ユーザーフレンドリーなメッセージを返信
            error_message = f"申し訳ありません。エラーが発生しました: {e}"
            logger.error("Error invoking agent: %s", e, exc_info=True)
            say(error_message, thread_ts=thread_ts)
```

Sources: [/src/slack_agent/handlers/message.py:107-109](), [/src/slack_agent/handlers/message.py:184-188]()

## まとめ

Slack Agentシステムのデータフローは、Slackメッセージ受信からエージェント応答生成、返信までの複数のステップで構成されています。各ステップでは、イベント受信、会話履歴取得、テキストクリーニング、リアクション付与、エージェント実行、応答返信が順次実行されます。会話履歴はLangChainのメッセージ形式に変換され、エージェントに文脈として提供されます。エラーハンドリングにより、部分的な失敗でも処理を継続できるようになっています。

