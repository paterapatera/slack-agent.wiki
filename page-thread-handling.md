<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/src/slack_agent/handlers/message.py](/src/slack_agent/handlers/message.py)
- [/src/slack_agent/text.py](/src/slack_agent/text.py)
- [/README.md](/README.md)
- [/src/slack_agent/agent.py](/src/slack_agent/agent.py)
- [/src/slack_agent/config.py](/src/slack_agent/config.py)
</details>

# スレッド処理と会話履歴

スレッド返信仕様、会話履歴の取得と管理、メンション整形、履歴件数の制御などの詳細を説明します。

関連ページ: [Slack統合](page-slack-integration.md), [メッセージ処理フロー](page-message-handling.md)

## スレッド返信仕様

### 基本仕様

Botはメンションイベント受信時、元メッセージの`thread_ts`を参照し、同一スレッド内で返信します。スレッド外からメンションされた場合は、そのメッセージを起点に新規スレッドとして返信します。

```144:144:src/slack_agent/handlers/message.py
        thread_ts = event.get("thread_ts") or event.get("ts")
```

Sources: [README.md:72-73](), [handlers/message.py:144]()

### 返信送信

`say()`関数を使用してスレッドに返信します。

```181:182:src/slack_agent/handlers/message.py
            # 応答をスレッドに返信
            say(answer, thread_ts=thread_ts)
```

Sources: [handlers/message.py:181-182]()

## 会話履歴の取得

### スレッド履歴取得

スレッド内のメンションの場合、`conversations.replies` APIでスレッド履歴を取得しエージェントに文脈として渡します。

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

Sources: [handlers/message.py:144-160]()

### fetch_thread_history関数

`fetch_thread_history()`関数は、指定スレッドの履歴をSlack APIで取得し、直近limit件のみ返します。失敗時は空リストを返します。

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

Sources: [handlers/message.py:98-109]()

## 履歴件数の制御

### 環境変数による制御

履歴件数は環境変数`SLACK_HISTORY_LIMIT`で設定できます（デフォルト10、1〜50に正規化）。

```149:154:src/slack_agent/handlers/message.py
            # 環境変数で取得件数を調整（デフォルト10）
            raw_limit = os.getenv("SLACK_HISTORY_LIMIT", "10")
            try:
                limit = max(1, min(50, int(raw_limit)))
            except Exception:
                limit = 10
```

Sources: [README.md:75](), [handlers/message.py:149-154]()

### 正規化処理

取得件数は1〜50の範囲に正規化されます。無効な値が指定された場合はデフォルト値10が使用されます。

Sources: [handlers/message.py:151-153]()

## 重複除外

### 現在のメッセージの除外

直近イベント（現在のメッセージ）が含まれている場合は除外して二重投入を防ぎます。

```156:159:src/slack_agent/handlers/message.py
            # 直近イベント（現在のメッセージ）が含まれている場合は除外して二重投入を防ぐ
            current_ts = event.get("ts")
            if current_ts:
                history = [m for m in history if m.get("ts") != current_ts]
```

Sources: [README.md:76](), [handlers/message.py:156-159]()

## メンション整形

### clean_mention_text関数

履歴内の各メッセージも`<@U...>`などを除去します。`clean_mention_text()`関数は、先頭のメンション（`<@U...>`）を取り除き、前後の空白を除去します。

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

Sources: [README.md:77](), [text.py:12-21]()

### 正規表現パターン

メンション除去には正規表現パターン`_LEADING_MENTION_RE`を使用します。

```9:9:src/slack_agent/text.py
_LEADING_MENTION_RE: Final[re.Pattern[str]] = re.compile(r"^\s*<@[^>]+>\s*")
```

Sources: [text.py:9]()

## エラーハンドリング

### 履歴取得失敗時の処理

履歴取得失敗でも警告ログのみ出力し、履歴なしで応答を継続します。

```107:109:src/slack_agent/handlers/message.py
        except Exception as e:
            logger.warning(f"Failed to fetch thread history: {e}")
            return []
```

Sources: [README.md:78](), [handlers/message.py:107-109]()

## 会話履歴の変換

### LangChainメッセージへの変換

スレッド履歴のSlackメッセージをLangChainメッセージ形式に変換します。

```270:279:src/slack_agent/agent.py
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
```

Sources: [agent.py:270-279]()

### ロール判定

- `bot_id`があるメッセージ: `assistant`ロール
- `bot_id`がないメッセージ: `user`ロール

Sources: [agent.py:278]()

## まとめ

Slack Agentは、スレッド返信仕様に従ってメンションイベントを処理します。スレッド内のメンションの場合、`conversations.replies` APIでスレッド履歴を取得し、環境変数`SLACK_HISTORY_LIMIT`で取得件数を制御します。履歴内の各メッセージからメンションを除去し、LangChainメッセージ形式に変換してエージェントに渡します。履歴取得失敗時は警告ログのみ出力し、履歴なしで応答を継続します。

