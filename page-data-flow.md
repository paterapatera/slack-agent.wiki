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

Slackメッセージ受信からエージェント応答生成、返信までのデータフローと処理ステップを説明します。

関連ページ: [アーキテクチャ概要](page-architecture-overview.md), [メッセージ処理フロー](page-message-handling.md)

## データフロー概要

Slack Agentのデータフローは、以下の主要ステップで構成されています：

1. **メッセージ受信**: Slackから`app_mention`イベントを受信
2. **テキスト処理**: メンション部分を除去してテキストをクリーニング
3. **スレッド履歴取得**: スレッド内の会話履歴を取得
4. **リアクション付与**: 処理中であることを示す`:eyes:`リアクションを付与
5. **エージェント呼び出し**: エージェントに質問と履歴を渡して応答を生成
6. **返信送信**: 生成された応答をスレッドに返信

## データフロー図

```mermaid
graph TD
    A[Slack app_mention event] -->|event payload| B[Message Handler]
    B -->|extract text| C[clean_mention_text]
    C -->|cleaned text| D[fetch_thread_history]
    D -->|history messages| E[_try_add_eyes_reaction]
    E -->|reaction added| F[_run_in_background]
    F -->|invoke_agent| G[Agent System]
    G -->|load tools| H[MCP Tools]
    H -->|search| I[Semche MCP Server]
    G -->|generate| J[OpenAI API]
    J -->|response| G
    G -->|answer| F
    F -->|answer| B
    B -->|say| K[Slack Thread Reply]
```

Sources: [handlers/message.py:138-188](), [agent.py:260-298]()

## 詳細な処理ステップ

### 1. メッセージ受信とテキスト処理

`app_mention`イベントを受信し、メンション部分を除去してテキストをクリーニングします。

```138:143:src/slack_agent/handlers/message.py
    @app.event("app_mention")
    def handle_app_mention(event: Mapping[str, Any], say: Say) -> None:
        # event は Slack から送られてくる生のイベントペイロード
        text: str = event.get("text", "")
        cleaned = clean_mention_text(text)
        # スレッド返信にする: 返信先の thread_ts は既存の thread_ts または元メッセージの ts
        thread_ts = event.get("thread_ts") or event.get("ts")
```

`clean_mention_text()`関数は、先頭のメンション（`<@U...>`）を取り除き、前後の空白を除去します。

```12:21:src/slack_agent/text.py
def clean_mention_text(text: str) -> str:
    """メンション（先頭の <@U...>）を取り除き、前後の空白を除去した文字列を返します。

    - 入力テキストが空、またはメンション以外何も残らない場合は "(no message)" を返します。
    - 先頭にメンションがない場合はそのままトリミングのみ行います。
    """
    # 先頭のメンション（<@U...>）とその前後の空白のみを除去し、内部の空白は保持する
    cleaned = _LEADING_MENTION_RE.sub("", text, count=1).strip()
    return cleaned if cleaned else DEFAULT_EMPTY_MESSAGE
```

Sources: [handlers/message.py:138-143](), [text.py:12-21]()

### 2. スレッド履歴取得

スレッド内の会話履歴を取得し、現在のメッセージを除外します。

```144:160:src/slack_agent/handlers/message.py
        channel = event.get("channel")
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

`fetch_thread_history()`関数は、Slack APIの`conversations.replies`を使用してスレッド履歴を取得します。

```98:109:src/slack_agent/handlers/message.py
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

Sources: [handlers/message.py:144-160](), [handlers/message.py:98-109]()

### 3. リアクション付与

応答生成前に`:eyes:`リアクションを付与して、処理中であることを可視化します。

```168:169:src/slack_agent/handlers/message.py
        # 応答生成前に :eyes: リアクションを追加して「処理中」であることを可視化
        _try_add_eyes_reaction(app, event)
```

`_try_add_eyes_reaction()`関数は、リアクション付与が失敗しても処理を継続します。

```113:137:src/slack_agent/handlers/message.py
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

Sources: [handlers/message.py:168-169](), [handlers/message.py:113-137]()

### 4. エージェント呼び出し

背景イベントループ上でエージェントを呼び出し、応答を生成します。

```171:179:src/slack_agent/handlers/message.py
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

`_run_in_background()`関数は、永続イベントループでコルーチンを同期的に実行します。

```88:94:src/slack_agent/handlers/message.py
def _run_in_background(coro: Coroutine[Any, Any, T]) -> T:  # noqa: UP047 - 単純な汎用同期ヘルパ
    """永続イベントループでコルーチンを同期的に実行して結果を返す。"""
    if _bg_loop is None:
        _start_background_loop()
    assert _bg_loop is not None  # for type checker
    fut: Future[T] = asyncio.run_coroutine_threadsafe(coro, _bg_loop)
    return fut.result()
```

Sources: [handlers/message.py:171-179](), [handlers/message.py:88-94]()

### 5. エージェント内部のデータフロー

`invoke_agent()`関数は、スレッド履歴をLangChainメッセージ形式に変換し、エージェントグラフに渡します。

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

### 6. 返信送信

生成された応答をスレッドに返信します。

```181:188:src/slack_agent/handlers/message.py
            # 応答をスレッドに返信
            say(answer, thread_ts=thread_ts)

        except Exception as e:
            # エラーハンドリング: ユーザーフレンドリーなメッセージを返信
            error_message = f"申し訳ありません。エラーが発生しました: {e}"
            logger.error("Error invoking agent: %s", e, exc_info=True)
            say(error_message, thread_ts=thread_ts)
```

Sources: [handlers/message.py:181-188]()

## シーケンス図

データフローの詳細なシーケンス図を示します。

```mermaid
sequenceDiagram
    participant S as Slack
    participant M as Message Handler
    participant T as Text Utils
    participant A as Agent System
    participant MCP as MCP Manager
    participant O as OpenAI

    S->>M: app_mention event
    M->>T: clean_mention_text(text)
    T-->>M: cleaned text
    M->>M: fetch_thread_history()
    M->>S: conversations.replies()
    S-->>M: history messages
    M->>S: reactions_add(:eyes:)
    M->>A: invoke_agent(cleaned, history)
    A->>A: get_agent_graph()
    A->>MCP: load_mcp_tools_once()
    MCP-->>A: tools
    A->>A: convert history to LC messages
    A->>O: generate response
    O-->>A: answer
    A-->>M: answer
    M->>S: say(answer, thread_ts)
    S-->>S: thread reply
```

Sources: [handlers/message.py:138-188](), [agent.py:260-298]()

## データ変換

### SlackメッセージからLangChainメッセージへの変換

スレッド履歴のSlackメッセージをLangChainメッセージ形式に変換します。

| Slackメッセージ | LangChainメッセージ |
|----------------|-------------------|
| `{"text": "...", "bot_id": "B123"}` | `{"role": "assistant", "content": "..."}` |
| `{"text": "...", "bot_id": null}` | `{"role": "user", "content": "..."}` |

Sources: [agent.py:272-279]()

## まとめ

Slack Agentのデータフローは、メッセージ受信、テキスト処理、スレッド履歴取得、リアクション付与、エージェント呼び出し、返信送信のステップで構成されています。エージェント内部では、スレッド履歴をLangChainメッセージ形式に変換し、MCPツールとOpenAI APIを活用して応答を生成します。背景イベントループを使用することで、MCPセッションを維持しながら非同期処理を実行します。

