# Procedure: Building the Sub-agent Prompt

## Why

The sub-agent does not have access to slash commands or interactive questions.
Everything it needs must be in the prompt or accessible as a file to read.

## What to Include

### 1. Task text (required)
Insert the FULL task text from the SDD. NOT a file reference.
The sub-agent should not spend context reading the entire ADR/SDD.

### 2. Module patterns (required)
Read the module's knowledge layer and extract:
- How to create files of this type, naming conventions
- Typical import patterns
- Directory structure of the module

Include exactly what is needed for the task — no more, no less.

### 3. Verification and tools (required)

The sub-agent cannot call skills via `/`, but can **read SKILL.md as a file** and execute the actions described in it manually (bash commands, MCP tools).

The orchestrator determines needed skills at step 3.1. In the sub-agent prompt, specify paths:

```
## How to verify

For verification use procedures from module skills:
- Tests: read {path_to_test_skill}/SKILL.md and execute the described procedure
- Run code: read {path_to_run_skill}/SKILL.md
- {other skills as needed}

Minimum (if no skills): syntax check / linter
```

### 4. Dependency context (if applicable)
If the phase depends on outputs from a previous phase:
- Which files/contracts are already created
- Which APIs are available
- What can be imported/required

### 5. Rules
Inject into the prompt the contents from [rule/](rule/):
- [decision-gate](rule/decision-gate.md) — required (section "For sub-agents")
- [verification-gate](rule/verification-gate.md) — required
- [escalation-protocol](rule/escalation-protocol.md) — required
- [three-fix-rule](rule/three-fix-rule.md) — required

### 6. Role template
Use the [implementer](role/implementer.md) template.
Fill all placeholders.

### 7. Sub-agent model

Choose the model based on the complexity of the phase tasks. The goal is not to spend an expensive model on simple tasks.

| Task complexity | Signs | Model |
|---|---|---|
| **Simple** | Repetitive changes, boilerplate, configs, translations, copying a pattern from SDD example | haiku |
| **Standard** | Implementation per SDD with code examples, new files following known patterns, CRUD, tests | sonnet |
| **Complex** | Non-trivial logic, optimization, working with complex dependencies, no examples in SDD | opus |

Default — **sonnet**. This covers most implementation tasks from a ready SDD.

If the sub-agent returned BLOCKED or NEEDS_CONTEXT and you suspect the cause is insufficient reasoning — restart on a model one level higher.

## What NOT to Include

- The entire ADR/SDD (too much — loss of focus)
- Discussion history with the developer
- Information about other phases (not relevant)

## Checklist Before Launch

- [ ] Tasks — full text, not references
- [ ] Patterns — specific examples relevant to the task
- [ ] Verification — paths to skills or inline commands
- [ ] Dependencies — if any, described
- [ ] Rules — verification gate, escalation, 3-fix rule included
- [ ] Model — chosen by task complexity (haiku / sonnet / opus)
- [ ] Report format — included (structured status)
