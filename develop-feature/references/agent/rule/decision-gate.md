# Rule: Decision Gate

## Principle

The first solution that comes to mind is often not the best. Verification Gate checks that the code *works*. Decision Gate checks that the *right approach* was chosen.

## When It Triggers

Decision Gate is mandatory when the agent (orchestrator or sub-agent) makes a decision affecting architecture or code structure:

- Choosing an implementation approach (new service vs extending an existing one)
- Choosing a pattern (Observer vs Event, separate class vs method in an existing one)
- Code placement (which module, which directory, which layer)
- API/contract design (format, endpoints, parameters)
- Choosing between multiple existing patterns in the codebase

Decision Gate is **NOT needed** for:
- Variable naming, formatting
- Choices without alternatives (the only way to do X)
- Decisions already made in ADR/SDD (follow the plan)

## 3-Step Gate

### Step 1: Alternatives

Before choosing an approach, formulate **at least 2 options** (preferably 3). For each — one sentence.

Not acceptable:
- One option + "could also do it differently" (that's not an alternative)
- Straw-man options, obviously worse than the first (evaluate objectively)

How to find alternatives:
- How is this task solved in other places in the codebase? (grep for similar patterns)
- What approach would be simpler?
- What approach would require fewer changes to existing code?

### Step 2: Pre-mortem

For the chosen option — quick check: "Suppose this approach is implemented and a month later it became a problem. What went wrong?"

Check against the list:
- **Compatibility** — does it break existing API or module patterns?
- **Scale** — is it overkill for the task? Too simple for future requirements?
- **Integration** — how will this interact with neighboring code?
- **Pattern** — is there an established way to solve such tasks in the codebase?

If you found a real problem — go back to step 1 or choose a different option.

### Step 3: Rationale

Document the decision in one sentence: "Chose {option} because {reason}, rejected {alternative} because {reason}."

For the orchestrator — show the developer (at autonomy level 1-2).
For the sub-agent — include in the report (Self-Review section).

## Red Flags

- "Obviously we need to do X" → did you check alternatives?
- "Standard approach is X" → standard for whom? Check in THIS codebase
- "The only option" → almost never true. Name at least one alternative

## For Sub-agents

Sub-agents apply Decision Gate **only** for "how to implement the task" decisions. Architectural decisions (which approach, which module) are already made by the orchestrator in ADR/SDD — the sub-agent follows the plan.

If the sub-agent discovers that the SDD plan has a problem — it does NOT change the approach itself, but returns status `DONE_WITH_CONCERNS` with a description of the problem and an alternative.

## Integration with Other Rules

- **Verification Gate** checks the *result* (code works). Decision Gate checks the *approach* (code solves the task the right way).
- **Three-Fix Rule** — if 3 attempts didn't help, perhaps the wrong approach was chosen. Go back to Decision Gate step 1.
- **Scope Control** — Decision Gate helps prevent scope creep: alternatives often reveal a narrower solution.
