# Production Deployment

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Orchestrator                            │
│                    (LoopEngine)                              │
├─────────┬─────────┬─────────┬─────────┬─────────┬───────────┤
│Discover │ Plan    │ Execute │ Verify  │ Review  │ Repair    │
├─────────┴─────────┴─────────┴─────────┴─────────┴───────────┤
│                    Memory Store                              │
│                (JsonlMemoryStore)                            │
└─────────────────────────────────────────────────────────────┘
```

## Persistence

### Single machine
```python
from zloop import JsonlMemoryStore
memory = JsonlMemoryStore(".zloop/memory.jsonl")
```

### Custom backend (PostgreSQL example)
```python
class PostgresMemoryStore:
    def __init__(self, dsn: str):
        self.conn = psycopg2.connect(dsn)

    def save(self, state: LoopState) -> None:
        self.conn.execute(
            "INSERT INTO loop_state (loop_id, data) VALUES (%s, %s) "
            "ON CONFLICT (loop_id) DO UPDATE SET data = EXCLUDED.data",
            (state.loop_id, json.dumps(asdict(state))),
        )
        self.conn.commit()
```

## Concurrency

### File locking
`JsonlMemoryStore` uses `fcntl.LOCK_EX` for process-safe concurrent writes.

### Worktree isolation
```bash
git worktree add .worktrees/agent-<id> -b agent/<id>
```

## Observability

### Structured logging
```python
import logging
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
)
```

### Budget tracking
```python
result = engine.run(goal, criteria, budgets)
print(f"Tokens used: {result.usage.tokens}")
print(f"Cost: ${result.usage.cost:.4f}")
print(f"Iterations: {result.iteration}")
```

## Security

### Permission classes
- `READ_ONLY`: No approval needed
- `LOCAL_MUTATION`: No approval needed
- `REMOTE_MUTATION`: Requires approval
- `HIGH_IMPACT`: Requires explicit approval

### Memory policy
Never store:
- Credentials, tokens, API keys
- Unnecessary personal data
- Raw chain-of-thought reasoning

## Recommended Production Stack

| Component | Recommendation |
|-----------|----------------|
| Persistence | PostgreSQL or SQLite |
| Queue | Redis or RabbitMQ |
| Artifacts | S3 or MinIO |
| Workers | Isolated containers |
| Logs | Structured JSON |
| Traces | OpenTelemetry |
| Metrics | Prometheus |

## CI/CD

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.10", "3.11", "3.12"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
      - run: pip install -e ".[dev]"
      - run: python -m unittest src.test_zloop_engine -v
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -e ".[dev]"
      - run: ruff check src/
      - run: mypy src/
```
