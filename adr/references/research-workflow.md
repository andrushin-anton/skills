# Research Workflow

Use this document as the internal research standard for the `adr` skill. It replaces external dependencies on a separate deep research skill.

## Contents

- Research process
- Constraints
- Research block template

## Research process

### 1. Question analysis

- Carefully study the PRD, `topic`, additional parameters, and attachments.
- Identify key concepts, change boundaries, and a hypothesis for research.
- Compose a default search plan based on your interpretation of the task.
- Classify which aspects are relevant: module structure, controllers, data access, database, caching, security, events, background jobs, components, integrations.

### 2. Search and information gathering

- Use search to find all relevant files, classes, methods, functions, tables, UI components, events, and integrations.
- Start with a broad search, then narrow down to the most significant areas.
- Search not only for the target implementation, but also for adjacent patterns already adopted in the codebase.
- Additionally check configuration files, data model definitions, access control mechanisms, event handlers, background job entrypoints, and cache invalidation points.

### 3. Deep analysis

- Carefully read the contents of found files.
- Analyze the logic, data structures, dependencies, and connections between components.
- Reconstruct the data flow and call sequence from the entry point to side effects and state persistence.
- If an architectural conclusion depends on a specific framework API, verify it against official documentation rather than relying solely on local examples.

### 4. Double verification

- First check: review initial conclusions, find contradictions and gaps, perform additional searches if necessary.
- Second check: assemble a unified picture and re-verify each important assertion against source code.
- Separately recheck: security model, cache invalidation, transaction ownership, database/index impact, and cross-database constraints.

### 5. Forming the research result

- Present intermediate conclusions in a structured form.
- Back assertions with references to specific files, classes, methods, database tables, frontend modules, or integrations.
- If `show_content` is available, use it for final Markdown output; otherwise output the result directly in chat.

## Constraints

- Do not modify files during research.
- Do not make architectural conclusions without backing from code, PRD, or explicitly marked assumptions.
- If data is insufficient, record this as `Assumption`, `Requires verification`, or `Open question`.

## Research block template

This block does not replace the final ADR but helps assemble the research portion before synthesizing the decision.

````md
RESEARCH: [Brief task summary]

HYPOTHESIS:
- **Task interpretation**: [How you understood the requirements and research goal]

BRIEF CONCLUSION:
- [What can already be asserted based on analysis results]

RESEARCH PROCESS:
- [What queries and file reads were performed, what was found]

ANALYSIS RESULTS:
- **Key files**:
    - `path/to/file` - [File role]
    - `path/to/another` - [File role]
- **Key entities**:
    - `Class/Function` -> [Responsibility, key methods]
    - `Event/Handler` -> [How it is used]
- **Interaction logic**:
    - [Call flow, data flow, or business process]
    - [How components relate to each other]
````
