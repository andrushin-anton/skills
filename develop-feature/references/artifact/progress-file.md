# PROGRESS File

The `PROGRESS.md` file in the feature directory is the persistent implementation status.

## Lifecycle

- **Created** after SDD approval (step 2.5)
- **Updated** after each checkpoint (step 3.3) and on rollback
- **Read** during context recovery and work continuation

## Creation

After SDD approval, extract all phases and tasks from it. Fill PROGRESS per the template below. All phases and tasks start in `pending` status.

This enables:
- Context recovery after compression
- Continuing development from any point in a new dialog

## Updating (step 3.3)

When updating at a checkpoint:
- Change phase status (`pending` → `in_progress` → `done` / `rolled back`)
- Mark completed tasks (`[x]`)
- Specify the task executor (`executor`) — who performed it: orchestrator, sub-agent (with model), or developer manually
- Fill in lists of created and changed files
- Record test results

## Executor Field

Record who performed the phase. Format: `{who} ({model})` for sub-agents or just `{who}` for others.

Examples:
- `subagent (sonnet)` — sub-agent on Sonnet model
- `subagent (opus)` — sub-agent on Opus model
- `orchestrator` — orchestrator did it itself
- `developer` — developer did it manually
- `subagent (sonnet) → orchestrator fix` — sub-agent implemented, orchestrator fixed

This helps during retrospective to understand: which tasks required which model, where sub-agents succeeded, and where escalation was needed.

## Template

```markdown
# Progress: {feature name}

Modules: {list of affected modules}
Scenario: {A/B/C/D}

## Artifacts

| Document | Path | Purpose |
|---|---|---|
| PRD/BRIEF | `{path}` | Product requirements — what and why we're building, target scenarios |
| UX | `{path or ---}` | Mockups and UX specification — how the interface looks and works |
| ADR | `{path}` | Architectural decision — chosen approach, trade-offs, high-level phases |
| SDD | `{path}` | Detailed implementation plan — tasks, code examples, API contracts |

## Phase 1: {name}
- Status: pending / in_progress / done / rolled back
- Executor: ---
- Tasks:
  - [ ] {task 1}
  - [ ] {task 2}
- Created: ---
- Changed: ---
- Tests: ---

## Phase 2: {name}
- Status: pending
- Executor: ---
- Tasks:
  - [ ] {task 1}
  - [ ] {task 2}
- Created: ---
- Changed: ---
- Tests: ---
```
