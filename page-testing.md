<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [/README.md](/README.md)
- [/pyproject.toml](/pyproject.toml)
- [/src/slack_agent/agent.py](/src/slack_agent/agent.py)
- [/src/slack_agent/handlers/message.py](/src/slack_agent/handlers/message.py)
- [/src/slack_agent/text.py](/src/slack_agent/text.py)
</details>

# テストと静的解析

このページでは、Slack Agentプロジェクトのテストと静的解析の実行方法を説明します。pytestテスト、ruff lint、mypy型チェック、テスト構造、開発ツールの使用方法などのテストと品質管理を説明します。

関連ページ: [カスタマイズと拡張](page-customization)

## テスト（pytest）

プロジェクトのテストは、`pytest`を使用して実行します。

```bash
uv run pytest
```

Sources: [/README.md:144-148]()

### テスト構造

テストファイルは`tests/`ディレクトリに配置されます。テストファイルの命名規則は`test_*.py`です。

Sources: [/README.md:142-160]()

### テストの例

テストの例は以下の通りです：

```python
import pytest
from slack_agent.text import clean_mention_text

@pytest.mark.parametrize(
    "input_text, expected",
    [
        ("<@U123> hello", "hello"),
        ("<@U123>  hello   world", "hello   world"),
        ("no mention", "no mention"),
    ],
)
def test_clean_mention_text(input_text: str, expected: str) -> None:
    assert clean_mention_text(input_text) == expected
```

Sources: [/README.md:142-160]()

## Lint（ruff）

プロジェクトのLintは、`ruff`を使用して実行します。

```bash
uv run ruff check . --fix
```

Sources: [/README.md:150-154]()

### Ruff設定

Ruff設定は、`pyproject.toml`で定義されます。

```27:38:repo/slack-agent/pyproject.toml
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

Sources: [/pyproject.toml:27-38]()

### Ruff設定の説明

| 設定項目 | 値 | 説明 |
|---------|-----|------|
| `target-version` | `py312` | 対象Pythonバージョン |
| `line-length` | `100` | 行の最大長 |
| `select` | `["E", "F", "I", "N", "UP", "B", "SIM"]` | 有効にするルール |
| `ignore` | `["E203"]` | 無視するルール |

Sources: [/pyproject.toml:28-35]()

## 型チェック（mypy）

プロジェクトの型チェックは、`mypy`を使用して実行します。

```bash
uv run mypy src
```

Sources: [/README.md:156-160]()

### Mypy設定

Mypy設定は、`pyproject.toml`で定義されます。

```40:47:repo/slack-agent/pyproject.toml
[tool.mypy]
python_version = 3.12
strict = true
warn_return_any = true
warn_unused_configs = true
ignore_missing_imports = true
show_error_codes = true
exclude = [".venv"]
```

Sources: [/pyproject.toml:40-47]()

### Mypy設定の説明

| 設定項目 | 値 | 説明 |
|---------|-----|------|
| `python_version` | `3.12` | 対象Pythonバージョン |
| `strict` | `true` | 厳密モード |
| `warn_return_any` | `true` | `Any`型の戻り値に警告 |
| `warn_unused_configs` | `true` | 未使用設定に警告 |
| `ignore_missing_imports` | `true` | インポートエラーを無視 |
| `show_error_codes` | `true` | エラーコードを表示 |

Sources: [/pyproject.toml:41-46]()

## 開発ツールの導入

開発用ツールを導入するには、以下のコマンドを実行します：

```bash
# 開発用ツールを dev 依存に追加
uv add --dev ruff mypy
```

Sources: [/README.md:131-140]()

### 開発依存関係

開発依存関係は、`pyproject.toml`で定義されます。

```49:55:repo/slack-agent/pyproject.toml
[dependency-groups]
dev = [
    "mypy>=1.18.2",
    "pytest>=8.4.2",
    "pytest-asyncio>=1.2.0",
    "ruff>=0.14.3",
]
```

Sources: [/pyproject.toml:49-55]()

## テストの実行方法

### 全テストの実行

全テストを実行するには、以下のコマンドを実行します：

```bash
uv run pytest
```

Sources: [/README.md:144-148]()

### 特定のテストファイルの実行

特定のテストファイルを実行するには、以下のコマンドを実行します：

```bash
uv run pytest tests/test_text.py
```

Sources: [/README.md:144-148]()

### 非同期テスト

非同期テストは、`pytest-asyncio`を使用して実行されます。

```python
@pytest.mark.asyncio
async def test_async_function() -> None:
    result = await async_function()
    assert result == expected
```

Sources: [/README.md:142-160]()

## 静的解析の実行方法

### Lintの実行

Lintを実行するには、以下のコマンドを実行します：

```bash
uv run ruff check . --fix
```

Sources: [/README.md:150-154]()

### 型チェックの実行

型チェックを実行するには、以下のコマンドを実行します：

```bash
uv run mypy src
```

Sources: [/README.md:156-160]()

## テストカバレッジ

テストカバレッジを確認するには、`pytest-cov`を使用します（オプション）。

```bash
uv run pytest --cov=src --cov-report=html
```

Sources: [/README.md:142-160]()

## まとめ

Slack Agentプロジェクトのテストと静的解析は、`pytest`、`ruff`、`mypy`を使用して実行します。テストは`tests/`ディレクトリに配置され、`pytest`で実行されます。Lintは`ruff`で実行され、型チェックは`mypy`で実行されます。開発依存関係は`pyproject.toml`で管理され、`uv add --dev`で追加できます。

