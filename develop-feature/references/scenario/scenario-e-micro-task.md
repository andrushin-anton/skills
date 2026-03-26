# Scenario E: Micro-task

## When to Apply

The task is simple and isolated — no architectural decisions required. The orchestrator determines scenario E if **all** conditions are met:

1. **No more than 3 files** affected (new + modified)
2. Change volume **up to ~100 lines**
3. No new APIs, contracts, or inter-module dependencies
4. The developer can describe the task in 1-2 sentences

Typical examples:
- Renaming a class/method
- Fixing a bug with a clear cause
- Adding a field to an existing model
- Updating a config, constant, translation
- Minor refactoring within a single file

## When NOT to Apply

- If the task affects >3 files → scenario C or D
- If a new API or contract is needed → scenario B or C
- If the developer is unsure about the approach → scenario C (interview will help)
- If these are fixes to a previously implemented feature → scenario D

When in doubt — ask the developer: "The task looks simple — shall we work without ADR/SDD? Or do you need architectural planning?"

## Input Artifacts

- Task description (text from developer) — required
- Module — required (determine from context or ask)

## Saving Artifacts

Feature directory and PROGRESS.md are **not created**. A micro-task leaves no artifacts — the result is captured in VCS (commit).

## Flow

1. **Confirm scope** — repeat to the developer what you will do, which files you'll affect
2. **Load knowledge** — read module knowledge (architecture, patterns). At minimum — the module's knowledge layer
3. **Implement** — execute the task. No sub-agent needed — work yourself
4. **Verification gate** — mandatory, as for any task (5 steps)
5. **Show result** — diff and verification status

ADR, SDD, PROGRESS, and phases are **skipped**.

## Escalation

If during the process it turns out the task is more complex than expected (>3 files, needs a contract, unclear approach):

```
The task turned out to be more complex — affects {N} files / requires a new API.
Switch to scenario {C/D}?
```

Do not continue as a micro-task if the scale has grown.
