<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/src/slack_agent/handlers/message.py](/src/slack_agent/handlers/message.py)
- [/src/slack_agent/text.py](/src/slack_agent/text.py)
- [/src/slack_agent/agent.py](/src/slack_agent/agent.py)
- [/src/slack_agent/config.py](/src/slack_agent/config.py)
- [/src/slack_agent/bot.py](/src/slack_agent/bot.py)
</details>

# スレッド処理と会話履歴

Slack Agentは、スレッド返信仕様に基づいてメンションイベントを処理し、会話履歴を取得してエージェントに文脈として提供します。このページでは、スレッド処理と会話履歴の管理について詳細に説明します。

関連ページ: [Slack統合](page-slack-integration)、[メッセージ処理フロー](page-message-handling)

## スレッド返信仕様

Botはメンションイベント受信時、元メッセージの`thread_ts`を参照し、同一スレッド内で返信します。スレッド外からメンションされた場合は、そのメッセージを起点に新規スレッドとして返信します。

```143:144:repo/slack-agent/src/slack_agent/handlers/message.py
        # スレッド返信にする: 返信先の thread_ts は既存の thread_ts または元メッセージの ts
        thread_ts = event.get("thread_ts") or event.get("ts")
```

```182:182:repo/slack-agent/src/slack_agent/handlers/message.py
            say(answer, thread_ts=thread_ts)
```

Sources: [/src/slack_agent/handlers/message.py:143-144](), [/src/slack_agent/handlers/message.py:182]()

## 会話履歴の取得

スレッド内のメンションの場合、`conversations.replies` APIでスレッド履歴を取得し、エージェントに文脈として渡します。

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

Sources: [/src/slack_agent/handlers/message.py:98-109]()

### 履歴取得の処理フロー

```mermaid
sequenceDiagram
    participant Handler as Message Handler
    participant Slack as Slack API
    participant Agent as Agent System

    Handler->>Slack: conversations_replies(channel, thread_ts, limit)
    Slack-->>Handler: messages list
    Handler->>Handler: filter current message (ts != current_ts)
    Handler->>Handler: clean_mention_text for each message
    Handler->>Agent: invoke_agent(question, history)
    Agent->>Agent: convert history to LangChain messages
    Agent-->>Handler: answer
```

Sources: [/src/slack_agent/handlers/message.py:146-160](), [/src/slack_agent/agent.py:270-282]()

## 履歴件数の制御

履歴件数は環境変数`SLACK_HISTORY_LIMIT`で設定できます（デフォルト10、1〜50に正規化）。

```149:154:repo/slack-agent/src/slack_agent/handlers/message.py
            # 環境変数で取得件数を調整（デフォルト10）
            raw_limit = os.getenv("SLACK_HISTORY_LIMIT", "10")
            try:
                limit = max(1, min(50, int(raw_limit)))
            except Exception:
                limit = 10
```

Sources: [/src/slack_agent/handlers/message.py:149-154]()

### 履歴件数の正規化

| 入力値 | 正規化後の値 |
|--------|------------|
| 0以下 | 1 |
| 1〜50 | そのまま |
| 50超 | 50 |

Sources: [/src/slack_agent/handlers/message.py:152]()

## 重複除外

直近イベント（現在のメッセージ）が含まれている場合は除外して二重投入を防ぎます。

```156:159:repo/slack-agent/src/slack_agent/handlers/message.py
            # 直近イベント（現在のメッセージ）が含まれている場合は除外して二重投入を防ぐ
            current_ts = event.get("ts")
            if current_ts:
                history = [m for m in history if m.get("ts") != current_ts]
```

Sources: [/src/slack_agent/handlers/message.py:156-159]()

## メンション整形

履歴内の各メッセージも`<@U...>`などを除去してクリーニングします。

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

Sources: [/src/slack_agent/text.py:12-20]()

### メンション整形の処理

```mermaid
graph TD
    A[Raw Message Text] -->|clean_mention_text| B[Cleaned Text]
    B -->|empty?| C{Yes}
    C -->|Yes| D["(no message)"]
    C -->|No| E[Return cleaned text]
    B -->|No| E
```

Sources: [/src/slack_agent/text.py:12-20]()

## エージェントへの履歴提供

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

### ロール判定

| 条件 | ロール |
|------|--------|
| `bot_id`が存在 | `assistant` |
| `bot_id`が存在しない | `user` |

Sources: [/src/slack_agent/agent.py:278]()

## エラー時処理

履歴取得失敗でも警告ログのみ出力し、履歴なしで応答を継続します。

```107:109:repo/slack-agent/src/slack_agent/handlers/message.py
        except Exception as e:
            logger.warning(f"Failed to fetch thread history: {e}")
            return []
```

Sources: [/src/slack_agent/handlers/message.py:107-109]()

### エラーハンドリングのフロー

```mermaid
graph TD
    A[fetch_thread_history] -->|success| B[Return messages]
    A -->|exception| C[Log warning]
    C --> D[Return empty list]
    D --> E[Continue without history]
    B --> F[Process history]
    F --> G[Invoke agent]
    E --> G
```

Sources: [/src/slack_agent/handlers/message.py:98-109]()

## 会話履歴の処理フロー

会話履歴の処理フローを図示します：

```mermaid
sequenceDiagram
    participant Event as app_mention Event
    participant Handler as Message Handler
    participant Slack as Slack API
    participant TextUtil as Text Utilities
    participant Agent as Agent System

    Event->>Handler: event received
    Handler->>Slack: conversations_replies(channel, thread_ts, limit)
    Slack-->>Handler: messages list
    Handler->>Handler: filter current message (ts != current_ts)
    loop For each message in history
        Handler->>TextUtil: clean_mention_text(text)
        TextUtil-->>Handler: cleaned text
    end
    Handler->>Agent: invoke_agent(cleaned, history)
    Agent->>Agent: convert history to LangChain messages
    Agent->>Agent: determine role (bot_id check)
    Agent->>Agent: append current question
    Agent->>Agent: execute agent graph
    Agent-->>Handler: answer
    Handler->>Event: say(answer, thread_ts)
```

Sources: [/src/slack_agent/handlers/message.py:138-188](), [/src/slack_agent/agent.py:260-298]()

## まとめ

Slack Agentは、スレッド返信仕様に基づいてメンションイベントを処理し、会話履歴を取得してエージェントに文脈として提供します。履歴件数は環境変数で制御でき、重複除外とメンション整形により、適切な文脈をエージェントに提供します。履歴取得失敗時も警告ログのみ出力し、履歴なしで応答を継続するため、堅牢なエラーハンドリングを実現しています。

