# ADR Template

Use this template before final output. Adapt wording to the task, but do not skip mandatory sections without reason. Filling rules are in [adr-filling-rules.md](adr-filling-rules.md).

## Mandatory structure

````md
# ADR: [Short decision title]

- Status: Proposed | Accepted | Superseded
- Date: YYYY-MM-DD
- Topic: [topic or brief direction]
- PRD: [link to PRD file]
- UX: [link, if available]

## 1. Context

- What problem the PRD solves.
- What constraints and dependencies already exist in the codebase.
- What subsystems, modules, and integrations are affected.
- What project-specific constraints are relevant: module structure, API layers, database compatibility, configuration.

## 2. Current State

- What is already implemented in code and how it works today.
- What patterns, contracts, and constraints must be preserved.
- Where the main extension points or bottlenecks are located.

## 3. Solution

- Concisely formulated architectural decision.
- Changes by layer: UI, API, backend, persistence, integrations, background jobs.
- Boundaries of responsibility between components.
- Explicitly specify: module placement, controller/service/data-access split, cache strategy, transaction scope, security checks.

## 4. Considered Alternatives

### Option A

- Summary of the option.
- Pros.
- Cons.

### Option B

- Summary of the option.
- Pros.
- Cons.

## 5. Rationale

- Why the final option was chosen.
- What trade-offs were consciously accepted.
- What decisions were dictated by constraints of the current codebase.

## 6. Consequences

### Positive

- ...

### Negative / Risks

- ...

## 7. C4: Context

<!-- Before generating the diagram read references/mermaid-syntax-rules.md and go through the checklist -->
```mermaid
flowchart TB
    Actor["User / role"]
    System["Target system or module"]
    Ext1["External system 1"]
    Ext2["External system 2"]

    Actor -->|"web / mobile"| System
    System -->|"REST API"| Ext1
    System -->|"events"| Ext2
```

## 8. C4: Container & Data Flow

> This section combines the Container diagram and data flow description. The diagram shows containers and connections, the text below it explains key steps, validation, transformation, and data storage.

<!-- Before generating the diagram read references/mermaid-syntax-rules.md and go through the checklist -->
```mermaid
flowchart TB
    UI["UI / Web"]
    Api["Controller / API"]
    App["Application / Domain services"]
    DB["DB / ORM / tables"]
    Queue["Background jobs / Queue"]
    ExtInteg["External integrations"]
    Cache["Cache layer"]

    UI -->|"sync"| Api
    Api -->|"sync"| App
    App -->|"sync"| DB
    App -->|"async"| Queue
    App -->|"sync or async"| ExtInteg
    App -->|"read/write"| Cache
```

- Explain key data flow steps in text.
- Note where data is validated, transformed, and stored.
- Indicate synchronous/asynchronous interactions.

## 9. High-Level Architecture

- Architectural style.
- Key quality attributes: security, performance, reliability, scalability, maintainability.
- Integration patterns.
- Deployment / infrastructure expectations, if they follow from code and PRD.
- Monitoring / logging / observability, if relevant.
- Specify which framework APIs the decision relies on and how caching, permissions, and database design are handled.

## 10. Assumptions

- ...

## 11. Open Questions

- ...
````
