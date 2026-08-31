# Core Concepts

## State Machine

zLoop uses a deterministic state machine to manage the feedback loop:

```
DISCOVER → PLAN → EXECUTE → VERIFY → REVIEW → SHIPPED
                              ↓        ↓
                              └── REPAIR ←┘
                                    ↓
                                    └── VERIFY
```

### States

| State | Role | Purpose |
|-------|------|---------|
| DISCOVER | discoverer | Collect facts, requirements, constraints |
| PLAN | planner | Produce finite executable plan |
| EXECUTE | executor | Perform approved actions |
| VERIFY | verifier | Run objective checks |
| REVIEW | reviewer | Independent engineering review |
| REPAIR | repairer | Correct verified failures |
| SHIPPED | — | All gates passed |
| HANDOFF | — | Human input required |
| BUDGET_EXHAUSTED | — | Hard limit reached |
| FAILED | — | Unrecoverable error |
| POLICY_VIOLATION | — | Security/permission violated |

## Budgets

Every loop must define six budgets:

| Budget | Default | Description |
|--------|---------|-------------|
| max_iterations | 12 | Total loop iterations |
| max_repairs | 4 | Maximum repair attempts |
| max_consecutive_no_progress | 2 | Handoff after N no-progress iterations |
| token_budget | 500,000 | Cumulative token limit |
| cost_budget | $25.00 | Cumulative monetary limit |
| wall_clock_budget_seconds | 7200 | Wall-clock time limit (2 hours) |

Budgets are checked **before** and **after** each adapter call.

## Agent Roles

### Orchestrator
Owns state transitions, enforces budgets, delegates to roles.

### Discoverer
Collects relevant facts, repository state, requirements, constraints.

### Planner
Produces finite executable plan with acceptance criteria and rollback notes.

### Executor
Performs only approved plan actions in an isolated workspace.

### Verifier
Runs objective checks and returns structured evidence. Must be independent from executor.

### Reviewer
Performs correctness, security, maintainability, and scope review.

### Repairer
Uses verifier/reviewer findings to propose smallest bounded correction.

## Maker/Checker Separation

The executor cannot mark its own output as complete. Verification and review are performed by independent roles.

## Idempotency

External mutations require a stable idempotency key:
```
<loop_id>:<plan_version>:<step_id>:<target>
```

## Permission Classes

| Class | Scope | Requires approval |
|-------|-------|-------------------|
| READ_ONLY | Inspect files, logs, metadata | No |
| LOCAL_MUTATION | Edit isolated local/worktree content | No |
| REMOTE_MUTATION | Push branch, update issue, write DB | Yes |
| HIGH_IMPACT | Production deploy, destructive op | Yes + explicit |
