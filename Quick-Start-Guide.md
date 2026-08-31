# Quick Start Guide

## Run the demo

```bash
zloop
```

This executes a bounded self-correcting engineering loop that demonstrates:
- Discovery → Planning → Execution → Verification → Review → Repair → Ship

## Create your own loop

```python
from zloop import LoopEngine, JsonlMemoryStore, Budgets, State, AgentResult, Usage

class MyAdapter:
    def run(self, role: str, state) -> AgentResult:
        if role == "discoverer":
            return AgentResult(
                status="OK",
                summary="Found relevant files",
                evidence=["src/main.py:42 — entry point"],
            )
        elif role == "planner":
            return AgentResult(
                status="OK",
                summary="Plan: add input validation",
                evidence=["step1: modify src/main.py:42-58"],
            )
        elif role == "executor":
            return AgentResult(
                status="OK",
                summary="Implementation complete",
                artifacts=["src/main.py"],
            )
        elif role == "verifier":
            return AgentResult(
                status="OK",
                summary="All tests pass",
                verification_passed=True,
            )
        elif role == "reviewer":
            return AgentResult(
                status="OK",
                summary="Review complete",
                blocking_review_findings=False,
            )
        return AgentResult(status="OK", summary=f"{role} done")

engine = LoopEngine(
    adapter=MyAdapter(),
    memory=JsonlMemoryStore(".zloop/memory.jsonl"),
)

result = engine.run(
    goal="Add input validation to /api/endpoint",
    acceptance_criteria=["tests pass", "lint clean"],
    budgets=Budgets(max_iterations=10, token_budget=200_000),
)

print(f"Result: {result.state}")
print(f"Iterations: {result.iteration}")
print(f"Evidence: {result.evidence}")
```

## Terminal states

| State | Meaning |
|-------|---------|
| `SHIPPED` | All verification and review gates passed |
| `HANDOFF` | Human input required |
| `BUDGET_EXHAUSTED` | Hard limit reached |
| `FAILED` | Unrecoverable error |
| `POLICY_VIOLATION` | Security/permission violated |
