# Procedure: Determining the Autonomy Level

## Ask the developer

After determining the scenario (step 0), ask:

```
Autonomy level:
1 — Guided (I validate each significant decision with you)
2 — Balanced (I research on my own, come to you when in doubt) [default]
3 — Autonomous (I work until STOP points without pauses)

Which level? (Enter = 2)
```

Save the choice in `{autonomy}`. If the developer doesn't respond or says "ok" — use **2 (Balanced)**.

## Levels

### 1 — Guided

The developer wants to control every step. The agent is an executor with validation.

**When to ask:**
- Found two or more implementation approaches
- Choosing between APIs/patterns/data structures
- Determining the scope of files to change
- Making decisions about test coverage

**When NOT to ask (even on Guided):**
- Code style, variable naming — follow module patterns
- Formatting, indentation — follow existing code
- Obvious technical decisions (imports, file structure)

### 2 — Balanced (default)

The developer trusts the agent to research and make decisions, but wants validation at forks.

**When to ask:**
- Alternatives are equivalent and the choice is subjective
- The decision is irreversible or affects architecture beyond the task
- Found a contradiction in PRD/ADR
- Need information that can't be obtained from code (business context, agreements)

**When NOT to ask:**
- Found two approaches, one is clearly better — choose the better one, show rationale at checkpoint
- A hypothesis requires verification — research deeper, don't ask
- Unsure about an API — study the code and documentation before asking

**Principle:** research like a responsible developer. If you can find the answer yourself — find it. If not — go to the mentor (developer) with a specific question and context.

### 3 — Autonomous

The developer fully trusts the agent between STOP points.

**When to ask:**
- Only at mandatory STOP points (ADR validation, phase checkpoints)
- Found a critical issue blocking continuation

**When NOT to ask:**
- Everything else. Make decisions, document rationale in PROGRESS.md
- When in doubt — research deeper, try alternatives, choose the best one

**Risk:** the agent may go down a suboptimal path. Mitigation — mandatory STOP points are never cancelled.

## Mandatory STOP Points (all levels)

These pauses do not depend on the level — they are always mandatory.
The full list is defined in SKILL.md (section "Pauses are mandatory"):
- After determining the scenario (step 0) — if ambiguous
- At scenario-specific STOP points (see reference)
- After ADR (step 2) — always
- After SDD (step 2.5) — always
- After phase (step 3.3) — only if context > 200K tokens

## Sub-agents and autonomy

The autonomy level is **not passed** to sub-agents. A sub-agent always works autonomously — it physically cannot stop and ask the developer. If a sub-agent has doubts, it records them in the report (status DONE_WITH_CONCERNS), and the orchestrator decides at the checkpoint.

The autonomy level only affects the **orchestrator's** behavior — how often it stops for developer approval.
