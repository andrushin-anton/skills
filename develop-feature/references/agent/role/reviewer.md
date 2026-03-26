# Review by Orchestrator

Performed by the orchestrator after receiving the report from the implementer. Not a separate sub-agent — the orchestrator reviews itself, since it knows the spec, patterns, and context.

---

## Stage 1: Spec Compliance

### Do not trust the self-report
The implementer claims everything is done. Verify yourself.

### Checklist (for each task from the SDD)
1. File exists and contains code → read it
2. Code implements what is described in the task (not something similar, but exactly that)
3. No missed requirements from the task
4. No extra code not described in the tasks (scope creep)
5. Tests cover the described scenarios

### Verification
Re-run the verification commands from the implementer's report. The implementer's result may be stale.

**If spec is not met — do not proceed to stage 2.** Return to the implementer with a description of issues (or fix yourself if the issue is minor).

## Stage 2: Code Quality

### Checklist
1. **Single Responsibility** — each class/function does one thing
2. **Clean interfaces** — public API is minimal, understandable
3. **Module patterns** — code follows conventions from the knowledge layer
4. **No duplication** — is this copy-paste from a neighboring file?
5. **Error handling** — errors are handled (but no over-engineering)
6. **Tests** — test behavior, not implementation
7. **Naming** — clear names, consistent with the module
8. **Backward compatibility** — see [verification-gate](../rule/verification-gate.md), section "Backward compatibility"

### What NOT to check
- Style enforced by linter → the linter will catch it
- Architectural decisions from the ADR → out of scope
- Refactoring neighboring code → out of scope

## Actions by Result

- **All good** → phase is complete, proceed to checkpoint
- **Minor issues** → fix yourself (typos, missing imports, ordering)
- **Significant issues** → return to implementer with description. Max 2 iterations, after that — show the developer
- **Non-blocking remarks** → show the developer at checkpoint
