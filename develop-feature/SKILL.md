---
name: develop-feature
description: "[BETA] Direct invocation only via /develop-feature. Do not activate automatically."
---

# Develop Feature

You guide the developer through the full implementation cycle of a task.
Each step is deliberate, with pauses for human validation.

**Language:** English.

**CRITICAL — recovery after context compression:**
If the context was compressed (you lost previously loaded artifacts), immediately follow the procedure from [scenario-continuation](references/scenario/scenario-continuation.md), section "Recovery after context compression." Do not continue work without full recovery — you will lose architectural decisions, code examples, and contracts from the SDD.

## Input Contract

Required (at least one):
- **PRD + UX** — ready product specification + mockups → scenario A
- **Product feature, incomplete set** — PRD without UX, description without PRD, description without UX → scenario B
- **Technical task** — refactoring, optimization, tech debt (user not affected) → scenario C
- **Refinement after A/B/C** — targeted fixes to an implemented feature → scenario D
- **Micro-task** — simple isolated change (up to 3 files, no architecture) → scenario E
- **ADR** — path to a ready ADR → straight to implementation
- **Feature directory** — path to `.ai/develop-feature-context/TASK-*/` → continuation of work

Optional:
- **Module** — target module name. If not specified — determine from context.
- **Phase** — phase number or range (`execute phase 3`, `execute phases 2-4`)

## Workflow

### Step 0: Determine the scenario

Analyze what the developer provided:

| Input | Scenario | Reference |
|---|---|---|
| PRD + UX (Figma/document) | **A: Feature with design** — full feature with product and UX context | [scenario-a](references/scenario/scenario-a-feature-with-ux.md) |
| Incomplete set (PRD without UX, description without PRD/UX) | **B: Feature from requirements** — product feature, need to clarify what's missing | [scenario-b](references/scenario/scenario-b-feature-requirements.md) |
| Technical task (user not affected) | **C: Tech task** — refactoring, optimization, infrastructure | [scenario-c](references/scenario/scenario-c-tech-task.md) |
| Refinement after A/B/C | **D: Refinement** — targeted fixes: layout, imports, minor changes | [scenario-d](references/scenario/scenario-d-refinement.md) |
| Simple isolated task (up to 3 files, no architecture) | **E: Micro-task** — implementation without ADR/SDD/phases | [scenario-e](references/scenario/scenario-e-micro-task.md) |
| Ready ADR | **Continuation** | [scenario-continuation](references/scenario/scenario-continuation.md) (section "Continuation from directory") |
| Feature directory | **Continuation** | [scenario-continuation](references/scenario/scenario-continuation.md) |

**Read the reference for the chosen scenario** — it describes scenario-specific steps: which artifacts to save, which questions to ask, what to pass to `/adr`.

Inform the developer of the scenario and **ask for the autonomy level** per the [autonomy-level](references/configuration/autonomy-level.md) procedure.

If the scenario is ambiguous — ask the developer.

### Step 1: Context preparation

#### 1.1 Determine the feature directory

Follow the [resolve-feature-dir](references/configuration/resolve-feature-dir.md) procedure.

#### 1.2 Save input artifacts

Act per the scenario reference — it describes what exactly to save and in what format.

#### 1.3 Determine affected modules

Determine which modules are affected:
1. Read the PRD/BRIEF and find mentions of modules, components, paths
2. Features often affect multiple modules (e.g., `auth` + `users` + `notifications`) — identify all of them
3. If unable to determine — ask the developer

For each affected module, determine which knowledge from the knowledge layer will be needed.

#### 1.4 Load the knowledge layer

Follow the [load-knowledge](references/configuration/load-knowledge.md) procedure.

#### 1.5 Determine the platform

Follow the [detect-platform](references/configuration/detect-platform.md) procedure.

Inform the developer:
```
Affected modules: {list of modules}
Platform: {mobile/frontend/backend}
```

#### 1.6 Execute scenario-specific steps

Follow the instructions from the scenario reference (prototype discussion, interview, etc.).

**For scenario D (refinement):** after context preparation, go straight to implementing fixes per the reference — steps 2, 2.5, and 3 are skipped.

**For scenario E (micro-task):** follow the flow from the reference. Steps 1.1 (feature directory), 2, 2.5, and 3 are completely skipped — work directly without artifacts.

### Step 2: ADR generation (high-level architecture)

**Skip if an ADR was already provided as input, or for scenario D or E.**

The ADR is a **strategic decision**, not a detailed plan. Call `/adr` with the input data per the scenario reference.

The ADR answers questions:
- Which approach are we choosing? (new functionality vs refactoring, one tech stack vs another)
- What trade-offs are we accepting?
- What implementation phases (high-level, no code details)?
- What dependencies exist between phases?

The ADR does **NOT** contain: specific code examples, SQL migrations, file lists. That's the SDD's job.

The ADR is saved in the feature directory: `ADR-{slug}-{YYYY-MM-DD}.md`

#### STOP — ADR validation

**Mandatory pause.** Show the developer:
1. Brief summary (decision, trade-offs, number of phases)
2. List of phases with dependencies
3. Open questions and assumptions

```
ADR is ready. Review the architectural decision.
- All good → "proceed" (SDD generation)
- Need changes → describe what to change
- Have questions → ask them
```

**If the developer requests changes** — edit the existing ADR manually (Edit), don't regenerate via `/adr`. Regeneration loses context and approved decisions.

**Do not continue without explicit confirmation.**

### Step 2.5: SDD generation (detailed implementation plan)

**Skip if an SDD already exists in the feature directory.**

The SDD is the **main artifact** of the entire process. It is a detailed plan with code examples that:
- Allows reviewing the implementation **before writing code**
- Serves as the sole input for new sessions and parallel threads
- Contains references to PRD, ADR, UX — the agent loads them as needed

Call `/sdd` with:
- ADR — path to the approved ADR
- PRD/BRIEF — path to the requirements file
- UX — path to mockups (if available)

The SDD contains for each phase:
- Specific tasks with target files
- Code examples for key points (models, controllers, components, migrations)
- API contracts between phases
- Verification commands

The SDD is saved in the feature directory: `SDD-{slug}-{YYYY-MM-DD}.md`

#### STOP — SDD validation (code review before implementation)

At this stage the developer reviews **future code** — examples, contracts, approaches. This is cheaper than reviewing a finished implementation.

Show the developer:

```
SDD is ready. Review the implementation plan and code examples.

## Scope

### IN SCOPE
- {module}: {what changes}
- Key decisions: {code examples, contracts}

### NOT IN SCOPE
- {what is explicitly excluded}

Phases: {N}, tasks: {M}

- Need changes → describe what to change (especially code examples)
- All good → proceed to implementation (recommend a new dialog, see below)
```

More on scope control — [scope-control](references/agent/scope-control.md).

**If the developer requests changes** — edit the existing SDD manually (Edit), don't regenerate via `/sdd`. The SDD contains detailed code examples and contracts — regeneration will lose approved decisions from previous iterations.

**Do not continue implementation without SDD confirmation.**

#### Creating PROGRESS.md

After SDD approval, create `PROGRESS.md` in the feature directory per the format in [progress-file](references/artifact/progress-file.md). Extract all phases and tasks from the SDD, all in `pending` status.

#### Recommendation: new dialog for implementation

After SDD approval, the context is overloaded with `/adr` and `/sdd` research. A clean context is needed for implementation.

**By default** suggest a new dialog:

```
I recommend starting implementation in a new dialog — the current context
is overloaded with research.

In the new dialog:
/develop-feature .ai/develop-feature-context/TASK-YYYY-MM-DD-slug/

Or for a specific phase:
/develop-feature .ai/develop-feature-context/TASK-YYYY-MM-DD-slug/ execute phase 1

The SDD is a self-contained artifact. It has references to PRD, ADR, UX —
the agent will load them when needed.

Or say "continue" to stay here.
```

The developer may say "continue" — then continue in the current dialog.

### Step 3: Implementation by phases

#### 3.1 Preparation: phase graph

Read the SDD (primary source) and ADR (for dependencies), extract:
- List of phases with tasks
- Dependencies between phases (`depends_on` field or "Input artifacts")

Show the graph to the developer.

#### 3.2 Executing phases

For each phase:
1. Re-read the phase tasks from the SDD
2. Inform the developer what you will do
3. Execute tasks sequentially, using code examples and contracts from the SDD. When delegating a task to a sub-agent — build the prompt per the [build-prompt](references/agent/build-prompt.md) procedure. **Important:** the sub-agent cannot call skills via `/`, but can read SKILL.md as a file and execute the actions described in it manually (bash commands, MCP tools). Pass paths to needed SKILL.md files in the prompt
4. When choosing an implementation approach — [decision gate](references/agent/rule/decision-gate.md). After each task — [verification gate](references/agent/rule/verification-gate.md)
5. After all phase tasks — review per [reviewer](references/agent/role/reviewer.md) (if tasks were delegated to a sub-agent) or self-review per checklist (if you did it yourself):
   - Files exist and contain code → re-read each one
   - Code implements what's in the task (not something similar)
   - No extra code outside scope
   - Tests cover scenarios
   - Module patterns are followed
6. Update `PROGRESS.md`

If 3 attempts to fix the same error didn't help — [three-fix-rule](references/agent/rule/three-fix-rule.md).

#### 3.3 Checkpoint after phase

After completing a phase:

1. Save results to `PROGRESS.md` in the feature directory (append, don't overwrite)
2. **VCS check** — run `git status` and verify:
   - Files deleted outside of `git rm` → run `git rm` for them
   - Files moved outside of `git mv` → fix via `git rm` of the old + `git add` of the new
   - All new files are added to VCS (`git add`)
3. **Scope check** — verify per [scope-control](references/agent/scope-control.md): has scope drifted?
4. Show the developer:

```
Phase {N} ({name}): {status} — {files}, tests {result}

VCS check: {ok / fixed: description}

Scope check:
- Files changed: {N}
- Scope drift: {none / description}
```

5. **Context check** — check used context. If > 200K tokens, suggest continuing in a new dialog:

```
Context is overloaded ({N}K tokens). I recommend continuing in a new dialog:

/develop-feature {path to feature directory} execute phase {next}

PROGRESS.md is updated — the new dialog will pick up from the right place.
Or say "continue" to stay here.
```

If context is fine — continue to the next phase without pausing.

**Important:** if the context was compressed by the system (not by your initiative), follow the procedure from [scenario-continuation](references/scenario/scenario-continuation.md) before continuing work. Compression removes artifact contents from memory — without recovery you will be working blind.

#### 3.4 Error handling

If a task is blocked — show the developer and suggest:
- Retry with a different approach
- Execute manually
- Roll back the phase (see "Phase rollback" in Rules)
- Skip (if it doesn't block dependent phases)

### Step 4: Finalization

1. Show the final list of all changed files
2. Run tests affecting changed files/directories. Full suite — if the developer asks or the module is small
3. Update `PROGRESS.md` — final status of all phases
4. If only some phases were executed — show the status of remaining ones
5. Suggest: `/reflect` (reflection) and `/task-result` (MR, report)

## Rules

### Adaptation by autonomy level

`{autonomy}` affects orchestrator behavior at all steps:

| Situation | 1 — Guided | 2 — Balanced | 3 — Autonomous |
|---|---|---|---|
| Step 1.3: non-obvious module | Ask | Determine yourself, show at checkpoint | Determine yourself |
| Step 1.5: platform | Ask for confirmation | Show and continue | Determine and continue |
| Step 1.6: fork in interview | Ask about each | Ask only non-obvious ones | Decide yourself, document |
| Step 3.2: intermediate progress | Show after each task | Show after phase | Show after group of phases |

**Mandatory STOP points do not depend on level** — they always trigger (see below).

### Pauses are mandatory
- After determining the scenario (step 0) — if ambiguous
- At scenario-specific STOP points (see reference)
- After ADR (step 2) — always
- After SDD (step 2.5) — always
- After phase (step 3.3) — only if context > 200K tokens

### PROGRESS file

Format, template, and update rules — [progress-file](references/artifact/progress-file.md).

### Phase rollback

If the developer asks to roll back phase N:
1. Read `PROGRESS.md` — find files from phase N
2. For new files — `git rm {file}`
3. For modified files — `git checkout {file}`
4. Update PROGRESS: phase status → "rolled back"
5. Inform the developer that rollback is complete

### Context recovery and work continuation

Full procedure — in [scenario-continuation](references/scenario/scenario-continuation.md).

Execute in two cases:
- **Context compression** — you lost artifact contents. Execute the full loading procedure (5 steps) before continuing work.
- **Continuation from directory** — the developer provided a path to a feature directory. Determine status by artifact presence, load context, show status map.

Key rule: load ALL artifacts from the "Artifacts" table in PROGRESS.md — PRD/BRIEF, UX, ADR, SDD. Without the SDD you will lose code examples and API contracts. Without the ADR — architectural decisions.

### General rules

- **One Question at a Time** — each question to the developer = one decision. Context → question → 2-3 options with recommendation.
- **Module-agnostic** — don't hardcode paths; always determine the module from context and use `{module}` as a variable.

## References

### Scenarios
- [scenario-a](references/scenario/scenario-a-feature-with-ux.md) — feature with design (PRD + UX)
- [scenario-b](references/scenario/scenario-b-feature-requirements.md) — feature from requirements (incomplete set of input artifacts)
- [scenario-c](references/scenario/scenario-c-tech-task.md) — technical task
- [scenario-d](references/scenario/scenario-d-refinement.md) — feature refinement
- [scenario-e](references/scenario/scenario-e-micro-task.md) — micro-task (up to 3 files, no architecture)
- [scenario-continuation](references/scenario/scenario-continuation.md) — work continuation and context recovery after compression

### Configuration
- [autonomy-level](references/configuration/autonomy-level.md) — autonomy levels
- [detect-platform](references/configuration/detect-platform.md) — platform detection
- [load-knowledge](references/configuration/load-knowledge.md) — knowledge layer loading
- [resolve-feature-dir](references/configuration/resolve-feature-dir.md) — feature directory

### Sub-agents
- [build-prompt](references/agent/build-prompt.md) — sub-agent prompt assembly
- [scope-control](references/agent/scope-control.md) — scope control
- [implementer](references/agent/role/implementer.md) — implementer role (sub-agent)
- [reviewer](references/agent/role/reviewer.md) — review by orchestrator

### Rules
- [decision-gate](references/agent/rule/decision-gate.md) — decision quality check (alternatives + pre-mortem)
- [verification-gate](references/agent/rule/verification-gate.md) — 5-step code verification
- [three-fix-rule](references/agent/rule/three-fix-rule.md) — fix attempt limit
- [escalation-protocol](references/agent/rule/escalation-protocol.md) — escalation to developer


### Artifacts
- [progress-file](references/artifact/progress-file.md) — PROGRESS.md format and rules
