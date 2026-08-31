# Installation

## Requirements

- Python 3.10 or higher
- jsonschema >= 4.0

## Install from source

```bash
git clone https://github.com/cvsz/zloop.git
cd zloop
pip install -e .
```

## Install with development dependencies

```bash
pip install -e ".[dev]"
```

## Verify installation

```bash
python -m unittest src.test_zloop_engine -v
zloop  # Run demo loop
```

## Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| jsonschema | >= 4.0 | State validation |

## Optional dependencies

| Package | Purpose |
|---------|---------|
| pytest | Testing |
| ruff | Linting |
| mypy | Type checking |
| tox | Test automation |
