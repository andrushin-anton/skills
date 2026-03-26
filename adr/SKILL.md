---
name: adr
description: Creates an Architecture Decision Record (ADR) from a PRD, topic, questions, and attachments after deep codebase research. Use when you need to prepare an architectural decision, data flow, C4 diagrams, high-level architecture, trade-offs, and impact analysis based on requirements and existing implementation.
---

# ADR

## Overview

Transform a PRD and supplementary materials into an ADR. First gather evidence from requirements, attachments, codebase, and project documentation, then produce a Markdown report with the architectural decision, diagrams, and references to specific files and sources.

**Optimization strategy:** this skill uses parallel sub-agents with cheap models (Haiku/Sonnet) for research and an expensive model (Opus) only for the interview and synthesis. This reduces cost and speeds up execution.

## Input Contract

- Treat the PRD as a required input. If a feature brief, RFC, or set of requirements is provided instead, use it as a PRD equivalent.
- Accept additional parameters: `topic`, clarifying questions, constraints, list of stakeholders.
- Accept attachments in `pdf`, `md`, `jpg`, `jpeg`, `png` formats and extract only confirmed context from them.
- Accept an optional `UX` field — mockups or interface description in Figma link or Markdown format. If UX is provided, the ADR **does not describe UI implementation** (layout, components, styles) — UI is implemented from the mockup. The ADR focuses on architecture, data flow, API contracts, and integrations that support that UI.
- If input data is incomplete, ask clarifying questions.

## Workflow

### 0. Load project references (parallel loading)

**Optimization: load ALL reference files in parallel with a single Read call.** Files are small (3-11KB), parallel reading saves round-trips. Use only relevant results downstream.

In one message make parallel Read calls for ALL files:
- [references/research-workflow.md](references/research-workflow.md)
- [references/mermaid-syntax-rules.md](references/mermaid-syntax-rules.md)
- [references/adr-template.md](references/adr-template.md)
- [references/adr-filling-rules.md](references/adr-filling-rules.md)
- Any additional files found in the `references/` directory

After loading, quickly classify the task: which aspects of the system are actually affected (module structure, controllers, data access, database, caching, events, background jobs, components, security, integrations). Remember which reference files are relevant — they will be needed when formulating prompts for research sub-agents.

Use project documentation as the source of framework contracts, and the project codebase as the source of actual patterns and constraints of the specific installation.

### 1. Conduct user interview

**MANDATORY STEP. Do not skip. Do not begin codebase research until the interview is complete.**

Goal: extract maximum context, intentions, constraints, and non-obvious requirements from the user before starting research.

#### Adaptive interview depth

**PRD completeness assessment:** Before starting the interview, assess how many of the question categories below are already covered by the input data (PRD, attachments, topic).

- **PRD covers >80% of relevant categories:** Conduct 1 confirmation round — briefly list your understanding and ask "Is this correct? Anything to add?". This saves 3-5 rounds.
- **PRD covers 40-80%:** Conduct 2-3 targeted rounds on uncovered categories only.
- **PRD covers <40%:** Full interview, 3-6 rounds.

#### How to conduct the interview

1. **Read all input data** (PRD, attachments, topic, questions) and formulate an initial understanding of the task.
2. **Ask questions via `AskUserQuestionTool`** — one or two at a time, grouped by topic. Do not dump 20 questions at once.
3. **Adapt questions** based on previous answers — each answer may open new directions for clarification.
4. **Continue the interview** until all relevant categories are covered (considering adaptive depth).
5. **Conclude the interview explicitly**: tell the user the interview is complete, and briefly list key takeaways before transitioning to research.

#### Question categories (cover all relevant ones)

**Product context and motivation:**
- What business problem are we solving? Who is the end user?
- What happens if we do nothing? What is the most acute pain point?
- Are there deadlines, external dependencies, stakeholders with special expectations?
- Is this new functionality, an extension of existing features, or a legacy replacement?

**Technical implementation:**
- Are there preferences for the architectural approach? Module, layer, namespace?
- Which existing systems/modules are affected? Are there known constraints?
- Are there requirements for API contracts (REST, AJAX, events)?
- Synchronous or asynchronous processing? Are background processes, workers, or queues needed?
- What data volumes are expected? Are there high-load scenarios?
- Which databases must be supported? Are there specifics regarding indexes or partitions?

**Technology stack and reference code (mandatory for new functionality):**
- **Frontend stack:** what approach to use — vanilla JS, Vue, React, or something else? If the project uses multiple approaches, clarify which is preferred for this task and why.
- **Type system:** does the project use TypeScript, Flow, or vanilla JS without types? Clarify what is adopted in the target module and preferred for new development.
- **State management (if there is stateful UI):** Vuex, Pinia, Redux, custom store, event bus, or no store? Is there a standard in the module/team?
- **Backend stack:** ORM, raw SQL, service layer, what level of abstraction? Are DI containers used?
- **CSS/UI:** design tokens, BEM, CSS Modules, Tailwind, inline styles — what is adopted in the module?
- **Build tooling:** how is the frontend built — webpack, Vite, Rollup, no build step? Is there a build config?
- **Is there reference code?** Ask the user to point to specific files, modules, or features in the codebase that can serve as a model for implementation. This is critical — different modules and even different features within one module may use different approaches. A reference eliminates ambiguity and provides a real pattern instead of a theoretical one.
- If the user does not know — suggest: "Is there a similar feature in the project, done recently and well, that we should follow? Or conversely — an example of how NOT to do it?"

**UI and UX (if applicable):**
- Are there mockups, prototypes, screenshots? If not — how does the user envision the interface?
- Which platforms: web, mobile, desktop? All or only some?
- Are there requirements for responsiveness, animations, accessibility?
- How will the user discover this feature? Through menu, notifications, search?
- What actions does the user perform most often? What should be as fast as possible?

**Security and permissions:**
- What roles and access levels are involved?
- Are there special requirements for data privacy?
- Is audit logging needed (who, when, what changed)?

**Integrations and dependencies:**
- Which external systems require integration?
- Are there dependencies on third-party modules or services?
- Is backward compatibility needed? With which versions?

**Legacy business logic (mandatory if the task rewrites or replaces existing functionality):**
- Is there a current implementation of this functionality? If yes — point to specific files/modules.
- The old implementation often has accumulated many small business rules on the frontend (validations, edge cases, conditional displays, field relationships). Should this logic be carried over to the new implementation? Fully, partially (which rules are critical), or from scratch?
- Is there a documented list of business rules from the old implementation? If not — should an audit of the old code be conducted to extract rules before starting development?
- Are there rules that are definitely outdated and should NOT be carried over?

**Concerns and tradeoffs:**
- What worries you most about this task?
- What compromises are acceptable? (speed vs quality, flexibility vs simplicity, completeness vs deadlines)
- Are there known risks or potential problems?
- Were there previous attempts to solve this task? Why did they fail?

**Migration and rollout:**
- How is the rollout planned: big bang or phased?
- Is data migration needed? What is the volume?
- Is a feature flag or A/B testing needed?
- What is the rollback plan if something goes wrong?

**Testing and quality:**
- What are the acceptance criteria?
- Are there requirements for test coverage?
- Which scenarios should be verified first?

#### Interview rules

- **Do not ask questions whose answers already exist** in the PRD or attachments.
- **Skip irrelevant categories** — if the task is purely backend, do not ask about UI/UX.
- **Dig deeper on vague answers** — if the user says "well, large volumes", clarify: "thousands, hundreds of thousands, millions of records?"
- **Flag contradictions** — if an answer contradicts the PRD or a previous answer, gently clarify.
- **Offer options** if the user is unsure — this speeds up the interview and helps reveal preferences.
- **Respect time** — if the user clearly wants to speed up, reduce the interview to key questions.

### 2. Assemble research brief

- Use interview results as a primary source of requirements alongside the PRD.
- Formulate 1 paragraph: what product problem the PRD solves, what system boundaries are affected, what counts as success.
- Extract functional and non-functional requirements.
- Transform `topic` and PRD into 3-7 research questions about architecture.
- Separate facts from inputs and interview from hypotheses that still need to be verified in code.
- **Prepare prompts for research sub-agents** (step 3) — each prompt should contain a specific question and context from the PRD/interview.

### 3. Conduct deep research with parallel sub-agents

**KEY OPTIMIZATION: instead of sequential research by a single agent, launch 3-5 parallel sub-agents with cheap models. This is 3-5x faster and 5-10x cheaper.**

#### 3.0. Prompt preparation

Based on the brief (step 2), formulate specific prompts for each sub-agent. Each prompt should:
- Contain task context (1-2 sentences from the PRD/interview)
- Specify the concrete research question
- List where to search (modules, directories, patterns)
- Describe the expected response format (structured Markdown with files and conclusions)

#### 3.1. Launch parallel sub-agents

**Launch ALL sub-agents in ONE message** via parallel `Agent` calls. This is critical — sequential launch destroys the benefit of parallelization.

**Sub-agent A: Documentation lookup (model: sonnet)**
```
Agent(
  description: "Project documentation lookup",
  model: "sonnet",
  prompt: "You are researching project documentation for an ADR. Task context: {brief}.

Search project docs, README files, wiki pages, and any documentation directories for:
- Architectural guidelines and standards
- API documentation and contracts
- Module/component documentation
- Configuration and deployment guides

Specific queries for this task:
{list of 3-5 specific queries based on the brief}

If no project documentation is found, report that.

Return results in this format:
### Documentation
- **Query**: what you searched for
- **Result**: what you found (APIs, patterns, constraints)
- **Relevance**: how this affects the architectural decision
"
)
```

**Sub-agent B: Codebase structure (model: haiku, subagent_type: Explore)**
```
Agent(
  description: "Codebase structure exploration",
  model: "haiku",
  subagent_type: "Explore",
  prompt: "Explore the codebase structure for the task: {brief}.

Find all relevant:
- Modules and their structure (config, setup, dependencies)
- Data models and entities (ORM, schemas, migrations)
- Controllers and services
- Configuration files
- UI components and frontend modules

Specific modules/directories to search: {list from the brief}

Return:
### Structure
- List of found files with a 1-line description of each file's role
- What patterns are adopted in the module (naming, layering, DI)
- What configuration and setup artifacts exist
"
)
```

**Sub-agent C: Data flow and integrations (model: haiku, subagent_type: Explore)**
```
Agent(
  description: "Data flow tracing",
  model: "haiku",
  subagent_type: "Explore",
  prompt: "Trace the end-to-end data flow for the task: {brief}.

Find and read:
- Entry points: controllers, API handlers, event handlers
- Processing: services, business logic, validation
- Persistence: data access layer, tables, indexes, SQL
- Async: background jobs, queues, workers
- Integrations: external APIs, events, webhooks

Specific entry points to analyze: {from the brief}

Return:
### Data Flow
- Call sequence from entry to persistence (files + methods)
- Where data is validated and how
- Where data is transformed and how
- Synchronous vs asynchronous segments
- Integrations with external systems
"
)
```

**Sub-agent D: Security, permissions, caching, performance (model: haiku, subagent_type: Explore)**
```
Agent(
  description: "Security and performance analysis",
  model: "haiku",
  subagent_type: "Explore",
  prompt: "Analyze security, permissions, caching, and performance for the task: {brief}.

Find and analyze:
- Authentication and authorization mechanisms
- Permission checks and role-based access model
- Caching: what caches are used, how they are invalidated
- DB: indexes, potential N+1 queries, JOINs, full scans
- Transaction boundaries
- Database compatibility considerations

Specific modules/files: {from the brief}

Return:
### Security and Performance
- Security model: what checks exist, what is missing
- Cache strategy: what is cached, how it is invalidated
- DB concerns: indexes, N+1, transactions
- Database constraints and compatibility
"
)
```

**Sub-agent E (optional, only if the task involves REST/API): API contracts (model: haiku, subagent_type: Explore)**
```
Agent(
  description: "REST API contracts analysis",
  model: "haiku",
  subagent_type: "Explore",
  prompt: "Analyze REST/API contracts for the task: {brief}.

Find and read:
- Controllers and their actions/endpoints
- Request and response formats
- Middleware, guards, request/response interceptors
- Existing REST methods that will be affected or extended

Return:
### API Contracts
- List of methods with signatures (request -> response)
- What middleware and guards are applied
- Response format (wrappers, pagination, errors)
- Mark: 'Requires verification on a real environment' for formats not confirmed by actual invocation
"
)
```

#### 3.2. Sub-agent launch rules

- **All sub-agents are launched in ONE message** (in parallel).
- Use `model: "haiku"` and `subagent_type: "Explore"` for codebase exploration (sub-agents B, C, D, E).
- Use `model: "sonnet"` for documentation (sub-agent A), as it needs slightly more reasoning capability.
- **Do not duplicate sub-agent work** — do not perform the same searches yourself.
- Wait for ALL sub-agents to complete before proceeding to step 3.3.
- The prompts above are templates. **Adapt them to the specific task**, substituting the actual brief, modules, questions, and directories.

#### 3.3. Consolidation and verification

After all sub-agents complete, perform consolidation **yourself (Opus)**:

1. **Collect all results** from sub-agents into a unified picture.
2. **Find contradictions** between results from different agents. If sub-agent B found a pattern, and sub-agent A says documentation recommends a different one — record it as a legacy constraint.
3. **Spot-verify** — if a sub-agent returned an incomplete or suspicious result, read 2-3 key files yourself for verification. Do not re-read everything — only disputed points.
4. **Cross-reference codebase with documentation:**
   - If the codebase uses a pattern different from official documentation, record the discrepancy as a legacy constraint.
   - For new components, prefer patterns from official documentation (up to date) over copying legacy from existing code.
5. **REST/API response verification** (if the ADR involves APIs):
   - Do not rely solely on reading controller code — the actual response may differ.
   - Ask the user to execute a test call and provide the actual response.
   - If a call is impossible — mark as `Requires verification on a real environment`.
6. **Form the final research block** using the template from [references/research-workflow.md](references/research-workflow.md).

**Do not modify files. This skill only researches and synthesizes a decision.**

### 4. Synthesize architectural decision (Opus)

**This step is performed by the main agent (Opus) based on consolidated research results.**

#### 4.1. Form the decision

- Compare the current system state with requirements from the PRD.
- Propose a target solution based only on found facts and explicitly marked assumptions.
- For non-trivial decisions, compare the main option with at least one alternative.
- For each important conclusion, provide backing: requirement from PRD, attachment, or code reference.
- Explicitly record:
  - where the code will live: module, layer, namespace, configuration;
  - which framework APIs are used: controllers, services, data access, event handlers, background jobs;
  - how permissions, input validation, and security checks are structured;
  - how caching, invalidation, indexes, and transaction boundaries are structured;
  - what constraints follow from database support and current project patterns.

### 5. Prepare the ADR

- Use the template from [references/adr-template.md](references/adr-template.md) and rules from [references/adr-filling-rules.md](references/adr-filling-rules.md) (both already loaded at step 0).
- Write in English.
- The final output must be in Markdown.
- If the `show_content` tool is available, use it to display the final document. Otherwise, output the ADR directly in chat.

#### 5.1. Mermaid diagram validation (post-step)

**After generating all diagrams**, go through the checklist from mermaid-syntax-rules.md (already loaded at step 0):
- Node IDs: only `a-zA-Z0-9_`, no spaces, hyphens, dots.
- Node labels: always in `["double quotes inside square brackets"]`.
- Edge labels: with spaces/special characters wrap in `|"quotes"|`.
- Do not use `"`, `#`, `` ` `` inside labels.
- Close all `subgraph` with `end`. Subgraph ID — no spaces.
- If any item fails — fix before output.

## Rules For Evidence

- Do not invent classes, tables, integrations, or queues that were not found in code or input data.
- If implementation details are not confirmed, use wording like `Assumption`, `Requires verification`, or `Open question`.
- Reference specific files and entities, not abstract subsystems without evidence.
- Separate four types of backing: `Codebase`, `Actual API response`, `Official documentation`, `Internal performance/research recommendations of the skill`. For REST/API methods prefer `Actual API response` over conclusions from reading code.
- If an attachment conflicts with current code, record the discrepancy explicitly and explain the impact on the decision.
- If the project uses a legacy API, do not propose a modern API without analyzing compatibility, rollback cost, and migration path.

## Diagram Rules

- Prefer Mermaid diagrams inside Markdown.
- Mermaid syntax rules are loaded at step 0 from [references/mermaid-syntax-rules.md](references/mermaid-syntax-rules.md). Validation is performed at step 5.1.
- The `C4: Container & Data Flow` section combines a Container diagram and data flow description. Show containers, connections, data sources, transformations, stores, external integrations, and synchronous/asynchronous interactions.
- For `C4` always provide `Context` and `Container & Data Flow` levels.
- Name each diagram block so the name can be mapped to code, a module, or an external system.

## Expected Output

- Follow the structure from [references/adr-template.md](references/adr-template.md).
- Include: title, metadata, context, decision, rationale, consequences, C4 (Context, Container & Data Flow), high-level architecture, evidence (code + documentation), assumptions, open questions.
- Separately highlight trade-offs, implementation risks, and points for subsequent verification.
- If the PRD implies phased rollout, add a recommended rollout or migration path.
- Save the report to a file named `ADR-{short-title}-{date}.md`
