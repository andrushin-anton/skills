# Rule: Escalation Protocol

## 4 Sub-agent Statuses

| Status | Meaning | Orchestrator action |
|--------|---------|---------------------|
| **DONE** | All tasks completed, verification passed | → Review by orchestrator |
| **DONE_WITH_CONCERNS** | Completed, but with doubts | → Read concerns, then review |
| **NEEDS_CONTEXT** | Missing information | → Provide context, restart |
| **BLOCKED** | Cannot continue | → Restart or escalation |

## Restart Limit

**Maximum 2 restarts for any sub-agent**, regardless of reason. After that — show the developer.

Each restart must differ from the previous: more context, different task decomposition, approach hint. Retry without changes is prohibited.

| Attempt | What to do |
|---------|-----------|
| 1st restart | Add context or clarify the task |
| 2nd restart | Change approach (different decomposition, hint) |
| After 2nd | **STOP** → show the developer diagnostics and suggest options |

## Options After Exhausting the Limit

- Retry with changed context (developer will advise)
- Execute manually (developer or orchestrator)
- Skip the phase (if it doesn't block dependents)
- Roll back (see "Phase rollback" in SKILL.md)

## Principle

Don't fight the problem — escalate quickly. Two failed restarts = the problem isn't context, it's the approach. The developer will resolve it more efficiently.
