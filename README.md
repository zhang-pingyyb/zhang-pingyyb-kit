# zhang-pingyyb-kit

Sort a folder of files into per-type subfolders.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m zhang_pingyyb_kit.cli --help
```

```python
from zhang_pingyyb_kit.core import ZhangPingyybTool

tool = ZhangPingyybTool()
print(tool)
```

## Layout

```
zhang_pingyyb_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 zhang-pingyyb
