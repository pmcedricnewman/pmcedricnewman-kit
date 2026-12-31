# pmcedricnewman-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m pmcedricnewman_kit.cli --help
```

```python
from pmcedricnewman_kit.core import PmcedricnewmanTool

tool = PmcedricnewmanTool()
print(tool)
```

## Layout

```
pmcedricnewman_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 pmcedricnewman
