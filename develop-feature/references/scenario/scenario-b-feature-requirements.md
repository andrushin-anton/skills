# Scenario B: Feature from Requirements

## When to Apply

A product feature, but the input set is incomplete — missing PRD, UX, or both. The task affects the user, and the agent needs to clarify what's missing with the developer.

Input variants:
- PRD exists, UX missing
- Task description (ticket, informal format), no PRD, no UX
- Task description, UX exists (rare)

## Input Artifacts

- Requirements description (required) — PRD, ticket, task text in any format
- UX (optional) — Figma link or path to mockups

## Step 1: Determine what exists and what's missing

Analyze the input data:

| Has PRD? | Has UX? | Actions |
|-----------|----------|----------|
| Yes | No | Save PRD → discuss UX |
| No | No | Clarify requirements → BRIEF → discuss UX |
| No | Yes | Clarify requirements → BRIEF → use UX |

## Step 2: Requirements clarification (if no PRD)

If the description is in an informal format (ticket, old format, verbal description) — conduct a brief clarification (2-4 questions):

**Scope and goal:**
- What problem are we solving? For whom?
- What outcome is expected?

**Boundaries:**
- What is in scope, what is not?
- Are there constraints, dependencies?

**STOP** — show the developer a summary, wait for confirmation.

Document in `BRIEF-{slug}.md` in the feature directory.

If a ready PRD was provided — save as `PRD-{slug}.md` in the feature directory.

## Step 3: UX discussion (if no mockups)

Before ADR generation, discuss with the developer how they envision the UI/UX (2-4 questions):

- Which screens/components are affected?
- What should the result look like? Are there similar elements in the application?
- What states are needed (loading, error, empty, filled)?
- Are there constraints on navigation, animations, platform guidelines?

**STOP** — show the developer a summary of decisions, wait for confirmation.

Document decisions in `UX-notes-{slug}.md` in the feature directory.

If UX already exists — skip this step, document the path/link to mockups.

## ADR Generation

Call `/adr` with:
- PRD or BRIEF — path to the saved file
- UX — path to `UX-notes-{slug}.md` or to the provided mockups

## SDD Generation

After ADR approval, call `/sdd` with:
- ADR — path to the approved ADR
- PRD or BRIEF — path to the saved file
- UX — path to UX artifacts

After generation → SDD validation (step 2.5 in SKILL.md).

## Flow

```
Full:        Description → Clarification → BRIEF → UX discussion → UX-notes → /adr → STOP → /sdd → STOP → Implementation
With PRD:    PRD → UX discussion → UX-notes → /adr → STOP → /sdd → STOP → Implementation
With UX:     Description → Clarification → BRIEF → /adr → STOP → /sdd → STOP → Implementation
```
