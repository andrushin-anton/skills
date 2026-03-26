# SDD Template

Use this template before the final output. The SDD is an implementation plan with detailed tasks, not a classic design document. All technical details (SQL, API, code) live inside tasks. Filling rules are in [sdd-filling-rules.md](sdd-filling-rules.md).

## Required structure

````md
# SDD: [Short Title]

- Status: Draft | Review | Approved
- Date: YYYY-MM-DD
- ADR: [link to ADR file]
- PRD: [link to PRD file]
- UX: [link, if available]

## 1. Overview

What we are building (1-2 paragraphs from ADR): architectural decision, key components, scope.

**Affected modules:** list of modules and what changes in each (1 line per module).

**Key decisions from ADR:**
- Decision 1 — brief summary
- Decision 2 — brief summary

**Existing flow:**
Brief description of the current end-to-end flow in the affected modules: entry point → controller → service → model → result. Describe only the relevant part of the flow.

**Integration points:**
- Point 1: `path/to/file.ext` — what is being extended / where integration happens
- Point 2: event `OnSomething` — subscription for new logic

## 2. Implementation Plan

### Summary Table

| Phase | Name | Estimate |
|-------|------|----------|
| 1 | [Name] | ~X files, ~Y lines |
| 2 | [Name] | ~X files, ~Y lines |
| N | [Name] | ~X files, ~Y lines |

> Progress and phase statuses are tracked in PROGRESS.md, not in the SDD.

---

### Phase 1. [Name]

**Goal:** what will work after this phase is completed (user-visible result or technical milestone).
**Dependencies:** which phases this depends on (or "none").

#### Task 1.1. [Name — specific action]

**Level:** 🟢 Trivial | 🟡 Standard | 🔴 Complex
**Files:** `path/to/file.ext` (create|modify), `path/to/another.ext` (modify)

**What to do:**

Task description in 2-5 sentences: what exactly to implement, which pattern to use, which existing code to follow.

**Implementation details:**

> Scope depends on the detail level. See rules in [sdd-filling-rules.md](sdd-filling-rules.md) → "Task detail levels".
> 🟢 Trivial: reference + differences. 🟡 Standard: signatures, DI, contracts, constraints. 🔴 Complex: everything from Standard + pseudocode, edge cases, decision rationale.

Example for a DB task:
```sql
CREATE TABLE IF NOT EXISTS app_entities (
    id int NOT NULL AUTO_INCREMENT,
    title varchar(255) NOT NULL,
    status varchar(50) NOT NULL DEFAULT 'active',
    created_at datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id),
    INDEX ix_entities_status (status) -- for filtering by status
);
```

Example for an API task:
```
POST /api/v1/entities

Request: {"title": "Example", "status": "active"}
Response: {"result": {"id": 1, "title": "Example"}}
Error: {"error": "ACCESS_DENIED", "error_description": "..."}
```

Example for a code task:
```python
# Use the language appropriate for your project
# This is a generic example

class EntityService:
    def __init__(self, repository: EntityRepository, event_dispatcher: EventDispatcher):
        self.repository = repository
        self.event_dispatcher = event_dispatcher

    def create(self, fields: dict) -> Result:
        # Validation following the pattern from ExistingService
        result = self.validate(fields)
        if not result.is_success():
            return result
        # ...
```

Example for a diagram task:
```mermaid
sequenceDiagram
    participant User
    participant Controller
    participant Service
    participant DB
    User->>Controller: POST /api/v1/entities
    Controller->>Service: create(fields)
    Service->>DB: INSERT
    DB-->>Service: Result
    Service-->>Controller: Result
    Controller-->>User: JSON
```

---

#### Task 1.2. [Name]

**Files:** ...

**What to do:** ...

**Implementation details:** ...

---

#### Phase testing strategy

> Fill in one or both blocks depending on automation feasibility.

**Automated tests** (if applicable):
- Unit: `{TestClass}` — what it tests, key cases
- Integration: `{endpoint}` — request/response scenarios

**QA notes** (if automated tests are infeasible or insufficient):
- **Verification scenarios:** what to check manually
- **Risks:** edge cases, race conditions, performance, regression
- **Affected functionality:** which existing scenarios could break

**Rollback:** how to roll back if the phase fails.

---

### Phase 2. [Name]

> Repeat the Phase 1 structure. If phases can run in parallel — explicitly mark this.

---

## 3. Open Questions

- ...
````
