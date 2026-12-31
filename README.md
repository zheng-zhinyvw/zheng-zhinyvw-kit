# zheng-zhinyvw-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m zheng_zhinyvw_kit.cli --help
```

```python
from zheng_zhinyvw_kit.core import ZhengZhinyvwTool

tool = ZhengZhinyvwTool()
print(tool)
```

## Layout

```
zheng_zhinyvw_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 zheng-zhinyvw
