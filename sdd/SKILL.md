---
name: sdd
description: Creates a Software Design Document (SDD) — a detailed implementation plan organized by phases and tasks with code examples, SQL, and API contracts. Shows the developer exactly what will be implemented by the LLM agent. Use after an ADR is approved.
---

# SDD

## Overview

Transform an ADR, PRD, and optional UX materials into an SDD. The SDD is an **implementation plan** structured as a list of phases and tasks. Each task contains all necessary details (SQL, API, code) so that:
1. A **developer** can review and understand exactly what will be done.
2. An **LLM agent** can pick up a task and implement it without guessing.

The SDD is NOT a traditional design document with separate sections for DB, API, and components. All details live inside tasks — where the implementer needs them.

**Optimization strategy:** parallel sub-agents with lightweight models (Haiku/Sonnet) for research, Opus only for interviews and synthesis.

## Input Contract

- `ADR` — path to the ADR file (required). The ADR should be Accepted or at least Proposed.
- `PRD` — path to the PRD file or requirements text (required).
- `UX` — mockups or interface description (optional): Figma link, Markdown, screenshots.
- If input data is incomplete, ask clarifying questions.

## Workflow

### 0. Load references

In a single message, make parallel Read calls for ALL files:
- [references/mermaid-syntax-rules.md](references/mermaid-syntax-rules.md)
- [references/sdd-template.md](references/sdd-template.md)
- [references/sdd-filling-rules.md](references/sdd-filling-rules.md)

Also load any additional reference files found in the `references/` directory that are relevant to the task.

Classify the task: which aspects of the system are affected. Note the relevant references for sub-agent prompts.

### 1. Parse input data

Read the ADR, PRD, and UX (if available). Extract:

- **From ADR:** architectural decision, affected modules, data flow, constraints, security model, cache/DB strategy, open questions.
- **From PRD:** requirements, business context, acceptance criteria.
- **From UX (if available):** screens, components, interactions, states.

Formulate a brief: which decisions from the ADR need to be specified down to the code level.

### 1.1. Analyze existing flow

**Before decomposing into tasks**, the agent must reconstruct the full picture of the existing flow in the affected modules:

1. **Build the current flow** — trace the end-to-end path of data and calls: from entry point (UI, API, event) through controllers, services, models, events to the final result. Use sub-agents for research if the flow spans multiple modules.
2. **Identify integration points** — specific places in the existing flow where the new functionality fits in: which classes are extended, which events are used, where new logic branches are added.
3. **Record in the SDD** — in the "Overview" section, add a brief description of the existing flow and integration points. This allows the reviewer to assess how organically the new solution integrates into the codebase.

**Goal:** the solution should fit into the existing architecture, not exist in parallel. If the flow requires refactoring for integration — this should be explicitly reflected as a separate phase.

### 2. Light interview (1 round)

**Targeted questions about implementation details not covered by the ADR.** Skip if everything is clear.

Possible questions:
- Naming conventions, code style in the target module
- Testing strategy preferences
- Data migration specifics
- Reference code for implementation patterns
- Phase priorities (what is needed first)

### 3. Deep research with parallel sub-agents

**Focus on implementation details.**

#### 3.0. Prepare prompts

For each sub-agent, formulate a prompt with context from the ADR, a specific question, directories to search, and the expected response format.

#### 3.1. Launch parallel sub-agents

**Launch ALL sub-agents in ONE message.**

**Sub-agent A: DB schemas and ORM (model: haiku, subagent_type: Explore)**
```
Agent(
  description: "DB schema exploration",
  model: "haiku",
  subagent_type: "Explore",
  prompt: "Explore DB schemas for the task: {brief from ADR}.

Find: database schemas, migrations, ORM models, indexes, constraints, migration scripts.

Modules: {from ADR}

Return: existing tables (SQL), indexes, ORM mapping, relationships.
"
)
```

**Sub-agent B: API contracts and events (model: haiku, subagent_type: Explore)**
```
Agent(
  description: "API contracts exploration",
  model: "haiku",
  subagent_type: "Explore",
  prompt: "Analyze API contracts for the task: {brief from ADR}.

Find: API controllers, routes, middleware, request/response schemas, events.

Modules: {from ADR}

Return: controllers → actions (signatures), request/response format, middleware, events → payload.
"
)
```

**Sub-agent C: Implementation patterns (model: haiku, subagent_type: Explore)**
```
Agent(
  description: "Implementation patterns",
  model: "haiku",
  subagent_type: "Explore",
  prompt: "Explore implementation patterns for the task: {brief from ADR}.

Find: reference code from ADR, service layer, validation, error handling, tests, frontend components.
{if the task involves frontend — add: 'If the project has a design system, list ALL relevant DS components (buttons, inputs, dialogs, popups, tags, etc.). For each, note: name, path, whether framework wrappers exist. If a needed component is NOT found — explicitly state this.'}

Return: service patterns, validation patterns, error handling, test patterns, code examples.
"
)
```

#### 3.2. Launch rules

- All sub-agents — in ONE message (parallel).
- `model: "haiku"` + `subagent_type: "Explore"` for code (A, B, C).
- Do not duplicate work across sub-agents.
- Adapt templates to the specific task.

#### 3.3. Consolidate results (Opus)

1. Collect results into a unified picture.
2. Find contradictions between agents — verify disputed points.
3. Cross-check with ADR: details must not contradict architectural decisions.

### 4. Synthesize the SDD (Opus)

Based on the ADR, PRD, UX, and research results:

1. **Break into phases** — vertical slices by value. Each phase is an autonomous deliverable.
2. **Decompose phases into tasks** — each task is specific and executable by an agent.
3. **Choose the detail level** for each task and **fill in details** according to the level (see sdd-filling-rules.md → "Task detail levels"):
   - 🟢 **Trivial** — reference link + only differences.
   - 🟡 **Standard** (default) — class signatures, constructor DI, method contracts (input → output → errors), reference with annotation (what to repeat / change / avoid), constraints.
   - 🔴 **Complex** — everything from Standard + algorithm pseudocode, edge cases with expected behavior, justifications for non-obvious decisions.
   - When in doubt — choose the more detailed level. Extra detail is cheaper than a review comment.
4. **Apply code quality principles** — every task and code example should follow:
   - **SOLID** — single responsibility for classes/services, dependency injection instead of hardcoded dependencies, open/closed when extending existing code.
   - **DRY** — do not duplicate existing logic; if the module already has a suitable service/helper — use it.
   - **Separation of concerns** — controller does not contain business logic, service does not know about HTTP, model does not contain presentation logic.
   - **Defensive programming** — validation at system boundaries (API input data, user input), proper error handling.
   - **Naming conventions** — follow the conventions of the target module. If the module has no established conventions — follow the project's general conventions.
   - If a pattern in the module violates best practices — do not blindly copy it. Note in the task: `⚠️ Existing pattern in {file} does not follow SOLID/DRY. Recommendation: {what to improve}.` and propose an improved version.
5. **Formulate agent commands** — for each phase, a ready-to-use command.
6. **Define the testing strategy** — for each phase (see "Testing strategy" section).

#### 4.1. Code example generation

Generate code examples following the project's existing patterns. If the project has official documentation or a documentation tool, use it to verify examples.

- **Backend:** query documentation for class signatures, ORM methods, controllers, services, events.
- **Frontend:** query documentation for UI components, framework bindings, API clients.
- If documentation tools are unavailable, base examples on patterns found in the codebase during research (step 3). Mark unverified examples: `⚠️ Not verified against project documentation — check conformance with project standards`.

### 5. Testing strategy

For each SDD phase, define the testing approach:

1. **If tests are feasible** — add a testing task within the phase:
   - Unit tests for services with business logic (use testing patterns from the target module).
   - Integration tests for API endpoints (request → response, error cases).
   - Specify concrete test cases: input data, expected result, boundary cases.

2. **If tests are infeasible or impractical** (UI without test infrastructure, legacy code without DI, complex integration) — add a **"QA notes"** section to the phase:
   - **What to check** — specific scenarios for manual verification.
   - **Risks** — what could break, edge cases, race conditions, performance issues.
   - **Regression** — which existing functionality could be affected by the changes.

3. **Mixed approach** — cover some parts with tests, describe others for QA. This is fine.

**Rule:** no phase should ship without answering "how do we verify this."

### 6. Mermaid diagram validation

If tasks contain Mermaid diagrams, go through the checklist from mermaid-syntax-rules.md:
- Node IDs: only `a-zA-Z0-9_`, no special characters.
- Node labels: in `["double quotes inside square brackets"]`.
- All `subgraph` blocks closed with `end`.

### 7. Output the SDD

- Use the template from [references/sdd-template.md](references/sdd-template.md) and the rules from [references/sdd-filling-rules.md](references/sdd-filling-rules.md).
- Write in English.
- If `show_content` is available, use it. Otherwise output the SDD in chat.
- Save to file `SDD-{short-title}-{date}.md`.

**Do not modify project files. This skill only creates the SDD document.**

## Design system usage

If the project has a design system, prefer its components over custom implementations. When a task involves frontend work:
- Check the design system for existing components before proposing custom UI elements.
- If a needed component is missing from the design system, explicitly note it in the SDD task: `⚠️ Component "{name}" not found in the design system. Decision needed: create custom or extend the DS.`

## Rules For Evidence

- Do not invent classes, tables, or integrations that were not found in the code.
- Mark unverified items with `Assumption` / `Needs verification`.
- Reference specific files, not abstract subsystems.
- SQL should be actual, not abstract descriptions.
- Code examples should follow the patterns of the target module.

## Expected Output

- Structure: overview (including existing flow and integration points) → phase summary table → phases with tasks → open questions.
- All details (SQL, API, code) — **inside tasks**, not in separate sections.
- Each task should be detailed enough for an LLM agent to implement it and a developer to understand what will be done.
- Code examples follow SOLID, DRY, and best practices of the target module.
- For each phase: goal, tasks with details, testing strategy (tests and/or QA notes with risks), agent command.
- Progress and task/phase readiness **are not tracked in the SDD** — PROGRESS.md is used for that.
