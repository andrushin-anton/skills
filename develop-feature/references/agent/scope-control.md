# Procedure: Scope Control

## When to Apply

1. After context preparation (step 1) — establish initial scope
2. At each checkpoint (step 3.3) — check for scope drift
3. On any decision that adds files/classes not in the SDD

## Initial Scope

After determining the task plan, show:

```
## Scope

### IN SCOPE
- {module}: {what changes}
- Files: {list or pattern}

### NOT IN SCOPE
- {what is explicitly excluded}
- {adjacent tasks that we are NOT solving}
```

## Auto-triggers

Check at each checkpoint:

| Signal | Action |
|--------|--------|
| Number of files significantly exceeds what's expected for the phase | Suggest scope reduction |
| Changes in files outside scope | STOP — discuss with developer |
| Sub-agent suggests "fixing something while we're at it" | Reject — out of scope |

What counts as "significantly" depends on context: a backend feature with model + controller + migration + tests naturally affects more files than a targeted fix. Use the plan from SDD/ADR as a reference — if the actual diff goes beyond the plan, that's a signal.

## Format at Checkpoint

```
### Scope check
- Files changed: {N} (expected per plan: ~{E})
- Scope drift: {none / description of drift}
```

## Scope Reduction

If a trigger fires:
1. Show what went out of scope
2. Suggest what can be removed or moved to a separate task
3. Wait for the developer's decision

## For Sub-agents

Sub-agents receive scope from the task list — they should not go beyond the listed tasks. The "Scope" rule in the implementer prompt prohibits changing files outside the list.
