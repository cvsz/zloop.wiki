# Skills

## Loop Orchestration

Use when running a bounded autonomous engineering loop with discovery, planning, execution, verification, repair, and handoff decisions.

### Procedure
1. Load goal, state, memory, permissions, and budgets
2. Validate required configuration
3. Run discovery
4. Require a finite plan
5. Execute approved actions
6. Run independent verification and review
7. If blocking failures exist, invoke bounded repair
8. Detect no-progress/repeated failures
9. Ship only after all required gates pass

## Repository Discovery

Use when starting work in a repository and needing targeted context.

### Procedure
1. Inspect project instructions first (AGENTS.md, README)
2. Targeted source inspection (grep/glob, not whole-repo dumps)
3. Dependency analysis
4. Failure evidence collection

## Execution Planning

Use when requirements must become a finite executable plan.

### Procedure
1. Translate requirements to acceptance criteria (SMART)
2. Break work into ordered steps
3. Attach validation and rollback to each step
4. Estimate budget class (small/medium/large)

## Bounded Execution

Use when executing approved implementation or operational plan steps.

### Procedure
1. Create or select an isolated workspace
2. Execute one plan step at a time
3. Record outputs and evidence
4. Stop on unexpected destructive changes or permission errors

## Independent Verification

Use when checking whether completed work meets acceptance criteria.

### Procedure
1. Map each acceptance criterion to verification method
2. Run narrow-to-broad checks
3. Return PASS/FAIL/INCONCLUSIVE per criterion

## Repair Loop

Use when verification or review finds failures needing bounded correction.

### Procedure
1. Cluster failures by root cause
2. Choose smallest repair addressing highest-priority blocker
3. Apply one repair batch
4. Re-run affected verification
5. Compare failure signature with previous

## Persistent Memory

Use when a loop must persist factual state outside model context.

### Store
- Decisions and rationale
- Attempt history
- Verification evidence
- Blockers
- Architecture constraints
- Reusable lessons

### Do not store
- Secrets, raw credentials
- Unnecessary private data
- Transient chain-of-thought

## Worktree Isolation

Use when multiple agents may mutate a repository concurrently.

### Procedure
1. Assign each mutating agent a unique branch/worktree
2. Define file ownership when practical
3. Sync from a known base revision
4. Merge only after verification

## Cost Governance

Use when an agent loop needs explicit budget and context control.

### Controls
- Hard token, monetary, wall-clock budgets
- Iteration, repair, no-progress caps
- Per-agent context allowance
- Summarization threshold
- Duplicate-read detection
