# Work Continuation and Context Recovery

## When to Apply

Two cases:
- **Continuation** — the developer provides a path to a feature directory (new dialog or explicit request to continue)
- **Recovery** — the context was compressed by the system mid-implementation (you lost previously loaded artifacts)

In both cases the goal is the same: load the full context and determine the continuation point.

## Determining the Feature Directory

The path to the directory may come:
- Explicitly from the developer: `/develop-feature .ai/develop-feature-context/TASK-YYYY-MM-DD-slug/`
- From previous context (if there was compression) — you should remember the directory path from earlier messages

If the path was lost after compression — find the directory:
1. `ls .ai/develop-feature-context/` — list of all features
2. Select by date/name or ask the developer

## Context Loading Procedure

All steps are mandatory. Do not skip any — each artifact contains information without which the implementation will diverge from the approved plan.

### Step 1: Read PROGRESS.md

`PROGRESS.md` is the entry point. From it you will learn:
- `Modules:` — affected modules (needed for knowledge layer)
- `Scenario:` — original scenario (A/B/C/D)
- "Artifacts" table — paths to all documents
- Phase statuses and tasks (checkboxes) — where you stopped

### Step 2: Load ALL artifacts from the table

For each row in the "Artifacts" table (PRD/BRIEF, UX, ADR, SDD), read the file at the specified path. Skip only rows with `---` instead of a path.

Read in parallel — artifacts do not depend on each other.

Why each artifact matters:
- **PRD/BRIEF** — product context: what we're building and why. Without it you cannot assess whether the implementation matches requirements
- **ADR** — architectural decisions and trade-offs. Without it you may choose an approach that contradicts the approved architecture
- **SDD** — detailed plan with code examples, API contracts, target files. This is the main working document. Without it you will be writing code blindly
- **UX** — mockups and UX specification. Without them the layout and interface behavior will diverge from the design

### Step 3: Re-read current phase tasks from the SDD

Find the phase with `in_progress` status in PROGRESS.md. If there's no `in_progress` — take the first `pending`.

Open the SDD and re-read the section for this phase in full. It contains:
- List of tasks with target files
- Code examples for key points
- API contracts between phases
- Verification commands

Without this information you cannot correctly continue implementation.

### Step 4: Load the knowledge layer

For modules from the `Modules:` line in PROGRESS.md — follow the [load-knowledge](../configuration/load-knowledge.md) procedure.

### Step 5: Determine the continuation point

By phase statuses and task checkboxes (`[x]`/`[ ]`), determine where you stopped.

Inform the developer:
```
Context recovered.

Phase 1: {name} — done
Phase 2: {name} — in_progress ({X}/{Y} tasks)
Phase 3: {name} — pending

Next task: {name} (phase {N})
```

## Continuation from Directory (entry without PROGRESS)

If the directory has no PROGRESS.md — determine status by artifact presence:

| Present | Missing | Action |
|---------|---------|--------|
| SDD | PROGRESS | Start of implementation — create PROGRESS per the template from [progress-file](../artifact/progress-file.md), proceed to step 3 of the main workflow |
| ADR | SDD | SDD generation needed (step 2.5 of the main workflow) |
| PRD/BRIEF | ADR | ADR generation needed (step 2 of the main workflow) |

In each case — first load all available artifacts (step 2 of the procedure above), then continue from the needed step.

## Recovery After Context Compression

Context compression is an automatic process that removes the contents of previously read files from working memory. After compression you remember the conversation structure, but not the artifact contents.

Signs of compression:
- You cannot quote specific code examples from the SDD
- You don't remember details of API contracts between phases
- You're unsure about specific decisions from the ADR

Upon detecting compression:
1. Execute the full context loading procedure (steps 1-5 above)
2. Do not continue implementation until recovery is complete
3. After recovery — inform the developer and continue from the stopping point

## Phase Selection

If the developer specified a particular phase (`execute phase 3`):
1. Load the full context (steps 1-4)
2. Check that the phase dependencies are met (`depends_on` field in SDD or "Input artifacts" section)
3. If dependencies are not met — inform the developer, suggest executing dependent phases first
4. Re-read the specified phase section from the SDD
5. Proceed to step 3.2 of the main workflow

If no phase is specified — show the status map and ask what to do.
