# emil-wardjcb-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m emil_wardjcb_kit.cli --help
```

```python
from emil_wardjcb_kit.core import EmilWardjcbTool

tool = EmilWardjcbTool()
print(tool)
```

## Layout

```
emil_wardjcb_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 emil-wardjcb
