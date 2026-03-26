# Scenario C: Technical Task (refactoring, optimization, tech debt)

## When to Apply

The developer describes a technical task — refactoring, optimization, tech debt elimination, infrastructure improvements. No PRD, user scenarios are not affected.

## Input Artifacts

- Task description — text, ticket, a few sentences

## Interview to Clarify Scope

Conduct a short interview (2-4 questions, adapt as needed):

**Scope and goal:**
- What exactly needs to be done and why? What problem are we solving?
- What outcome do you expect? How will we know the task is complete?

**Boundaries:**
- Which files/modules/components are affected?
- Are there constraints — backward compatibility, dependencies, deadlines?
- What is definitely NOT in scope?

**Context:**
- Are there related tasks or previous attempts at solving this?
- Who else works with this code?

**STOP** — show the developer a summary, wait for confirmation.

## Saving Artifacts

Document the interview results in `BRIEF-{slug}.md` in the feature directory. Format:

```markdown
# BRIEF: {task name}

## Goal
{what and why}

## Scope
{which modules/files/components are affected}

## Constraints
{backward compatibility, dependencies, exclusions}

## Completion Criteria
{how we'll know the task is done}
```

## ADR Generation

Call `/adr` with:
- BRIEF — path to `BRIEF-{slug}.md`

After generation → ADR validation (step 2 in SKILL.md).

## SDD Generation

After ADR approval, call `/sdd` with:
- ADR — path to the approved ADR
- BRIEF — path to `BRIEF-{slug}.md`

After generation → SDD validation (step 2.5 in SKILL.md).

## Flow

```
Description → Context → Interview → BRIEF → /adr → STOP → /sdd → STOP (code review) → [new dialog] → Implementation → Completion
```
