<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/README.md](/README.md)
- [/pyproject.toml](/pyproject.toml)
- [/tests/test_agent.py](/tests/test_agent.py)
- [/tests/test_mcp_autoload.py](/tests/test_mcp_autoload.py)
- [/tests/test_mcp_singleton.py](/tests/test_mcp_singleton.py)
- [/tests/test_message_reaction.py](/tests/test_message_reaction.py)
- [/tests/test_semche_mcp.py](/tests/test_semche_mcp.py)
- [/tests/test_semche_policy.py](/tests/test_semche_policy.py)
- [/tests/test_text.py](/tests/test_text.py)
</details>

# テストと静的解析

pytestテスト、ruff lint、mypy型チェック、テスト構造、開発ツールの使用方法などのテストと品質管理を説明します。

関連ページ: [カスタマイズと拡張](page-customization.md)

## テスト実行

### pytest

`pytest`を使用してテストを実行します。

```bash
uv run pytest
```

Sources: [README.md:146-148]()

### テストファイル

テストファイルは`tests/`ディレクトリに配置されています。

| テストファイル | 説明 |
|--------------|------|
| `test_agent.py` | エージェントシステムのテスト |
| `test_mcp_autoload.py` | MCPツール自動ロードのテスト |
| `test_mcp_singleton.py` | MCP接続管理のシングルトンパターンのテスト |
| `test_message_reaction.py` | メッセージリアクションのテスト |
| `test_semche_mcp.py` | Semche MCPクライアントのテスト |
| `test_semche_policy.py` | Semche利用ポリシーのテスト |
| `test_text.py` | テキスト処理のテスト |

Sources: [tests/]()

## テスト例

### エージェントテスト

`test_agent.py`では、エージェントの呼び出しと会話履歴の処理をテストします。

```23:33:tests/test_agent.py
@pytest.mark.asyncio
async def test_invoke_agent_returns_last_ai_message(monkeypatch: MonkeyPatch) -> None:
    async def _fake_get_agent_graph() -> _FakeGraph:  # type: ignore[override]
        return _FakeGraph()

    monkeypatch.setattr(agent_mod, "get_agent_graph", _fake_get_agent_graph)

    result = await agent_mod.invoke_agent("hello")

    assert result == "final answer"
```

Sources: [test_agent.py:23-33]()

### テキスト処理テスト

`test_text.py`では、メンション除去機能をテストします。

```8:20:tests/test_text.py
@pytest.mark.parametrize(
    "input_text, expected",
    [
        ("<@U123> hello", "hello"),
        ("<@U123>  hello   world", "hello   world"),
        ("no mention", "no mention"),
        ("<@U123>", DEFAULT_EMPTY_MESSAGE),
        ("", DEFAULT_EMPTY_MESSAGE),
        ("   <@U123>   hey  ", "hey"),
    ],
)
def test_clean_mention_text(input_text: str, expected: str) -> None:
    assert clean_mention_text(input_text) == expected
```

Sources: [test_text.py:8-20]()

## 静的解析

### ruff lint

`ruff`を使用してLintを実行します。

```bash
uv run ruff check . --fix
```

Sources: [README.md:150-154]()

### ruff設定

`ruff`の設定は`pyproject.toml`で定義されています。

```27:38:pyproject.toml
[tool.ruff]
target-version = "py312"
line-length = 100
exclude = [".venv"]

[tool.ruff.lint]
select = ["E", "F", "I", "N", "UP", "B", "SIM"]
ignore = ["E203"]

[tool.ruff.format]
quote-style = "double"
indent-style = "space"
```

Sources: [pyproject.toml:27-38]()

### mypy型チェック

`mypy`を使用して型チェックを実行します。

```bash
uv run mypy src
```

Sources: [README.md:156-160]()

### mypy設定

`mypy`の設定は`pyproject.toml`で定義されています。

```40:47:pyproject.toml
[tool.mypy]
python_version = 3.12
strict = true
warn_return_any = true
warn_unused_configs = true
ignore_missing_imports = true
show_error_codes = true
exclude = [".venv"]
```

Sources: [pyproject.toml:40-47]()

## 開発依存関係

### 開発ツール

開発依存関係は`pyproject.toml`の`dependency-groups`で定義されています。

```49:55:pyproject.toml
[dependency-groups]
dev = [
    "mypy>=1.18.2",
    "pytest>=8.4.2",
    "pytest-asyncio>=1.2.0",
    "ruff>=0.14.3",
]
```

Sources: [pyproject.toml:49-55]()

### 開発ツールの導入

開発用ツールをdev依存に追加します。

```bash
uv add --dev ruff mypy
```

Sources: [README.md:133-140]()

## テスト構造

### テストディレクトリ

テストファイルは`tests/`ディレクトリに配置されています。

Sources: [README.md:142]()

### テスト命名規則

テスト関数は`test_`で始まる名前を使用します。

Sources: [test_agent.py:23](), [test_text.py:19]()

## まとめ

Slack Agentのテストと静的解析は、`pytest`でテストを実行し、`ruff`でLintを実行し、`mypy`で型チェックを実行します。テストファイルは`tests/`ディレクトリに配置され、開発依存関係は`pyproject.toml`の`dependency-groups`で定義されています。開発ツールの導入には`uv add --dev`コマンドを使用します。

