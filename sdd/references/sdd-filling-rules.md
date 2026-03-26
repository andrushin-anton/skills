# SDD Filling Rules

These rules apply when generating an SDD using the [sdd-template.md](sdd-template.md) template.

## SDD Philosophy

The SDD is an **implementation plan with built-in specification**, not a classic design document. It has two readers:
1. **Developer** — reviews before implementation. Wants to see: what exactly will be done, what code will appear, how it fits into the existing codebase.
2. **LLM agent** — takes a phase and implements it. Wants to see: specific files, SQL, signatures, code examples, patterns to follow.

All technical details (SQL, API, code, diagrams) live **inside tasks**, not in separate sections. There should never be a situation where "the DB schema is in section 2, but the task references it from section 8" — everything in one place.

## Phase Structure

- Slice phases vertically by value and deliverables.
- Each phase is an autonomous deliverable: after it, something works or is ready for use.
- Limit phase scope to a single implementation-and-review cycle.
- If phases can be parallelized — mark this and describe the synchronization point.

## Task Structure

- Each task is a specific action: "create table", "implement service", "add endpoint".
- Avoid vague tasks like `improve backend`. Write so that it is clear which files and results are expected.
- **Files** — required field. List specific paths and actions (create/modify).
- **What to do** — 2-5 sentences: the essence, the pattern, which existing code to follow.
- **Detail level** — required field (see below).
- **Implementation details** — the most important block. Scope and depth depend on the detail level.

### Task Detail Levels

For each task, the agent **explicitly chooses** a detail level and indicates it in the task. The level is determined by complexity, not by task type.

#### 🟢 Trivial — "by analogy"

**When:** standard CRUD, repeating pattern that already exists in the module.

**What to include:**
- Reference to existing code: "by analogy with `ExistingService.create()`"
- Only differences from the reference: different fields, different validation, different permissions
- Do not duplicate what the agent will see in the reference

**Example:**
```
Level: 🟢 Trivial
Reference: `App\Services\TaskService::list()` — replicate the filtering pattern.
Differences: filter by entity_type_id instead of group_id, add CSRF middleware.
```

#### 🟡 Standard — "contract-based"

**When:** typical service, controller, model — not copy-paste, but not rocket science either. **This is the default level.**

**What to include:**
- **Class signature** — namespace, name, all public methods with parameter and return types
- **Constructor DI** — which dependencies are injected and why (1 line per dependency)
- **Method contracts** — for each public method: input → output → errors/exceptions
- **Reference with annotation** — link to existing code + explicitly: what to repeat, what to change, what to avoid
- **Constraints** — explicit restrictions: "DO NOT use X because Y", "must account for Z"

**Example:**
```
Level: 🟡 Standard

Reference: `App\Services\EntityService` — replicate the Operation pattern with permission checks.
Change: instead of global permissions, use module-level permissions via AccessController.
Avoid: do not use static permission calls — use DI only.

class EntityService
{
    __construct(
        private AccessController $accessController,  // operation permission checks
        private EntityRepository $repository,         // persistence
        private EventDispatcher $eventDispatcher,     // events after creation
    )

    create(array $fields): Result
        → input: ['title' => string, 'status' => ?string = 'active', 'responsible_id' => int]
        → output: Result with created entity ID
        → errors: ACCESS_DENIED, VALIDATION_ERROR (empty title, invalid status)
        → events: onAfterEntityCreate(Entity $entity)

    update(int $id, array $fields): Result
        → input: ID + partial field set (partial update)
        → output: Result
        → errors: ACCESS_DENIED, NOT_FOUND, VALIDATION_ERROR

    delete(int $id): Result
        → errors: ACCESS_DENIED, NOT_FOUND, HAS_DEPENDENCIES
}

Constraints:
- Validate BEFORE checking permissions (to not reveal entity existence)
- Soft delete: deleted_at field, not physical deletion
- No caching needed at this stage (small data volume)
```

#### 🔴 Complex — "algorithmic"

**When:** non-trivial business logic, a new pattern not present in the module, complex flow with branching, integration of multiple subsystems.

**What to include:**
- Everything from Standard
- **Algorithm pseudocode** — step-by-step logic in natural language or simplified code. Shows the flow: conditions, branches, loops, exit points. Not copy-paste production code — but logic that the agent will turn into code.
- **Edge cases** — explicit list of boundary cases with expected behavior
- **Decisions with rationale** — for each non-obvious decision: why this way and not another

**Example:**
```
Level: 🔴 Complex

Permission sync pseudocode:
1. Get current entity permissions (PermissionRepository.getByEntityId)
2. Get new permissions from the request
3. Compute diff: added[], removed[], unchanged[]
4. For each removed:
   4.1. Check if there are inherited permissions from parent
   4.2. If yes — skip (cannot remove inherited)
   4.3. If no — delete
5. For each added:
   5.1. Check if such permission already exists (duplicate)
   5.2. Add with source = 'direct'
6. Invalidate permission cache for all affected users
7. Dispatch onPermissionsChanged event

Edge cases:
- Empty permission list → remove all direct, keep inherited
- User removes themselves from permissions → allow (admin can restore)
- Concurrent editing by two users → last one wins (no optimistic locking at this stage)
- >1000 users in permissions → batch update, not one by one

Why diff instead of replace-all:
- Replace would lose inherited permissions
- Diff allows sending the exact list of changes in the event
```

### Level Selection Rules

- **Default is Standard.** Trivial and Complex are conscious deviations.
- The agent states the level explicitly: `Level: 🟢 Trivial / 🟡 Standard / 🔴 Complex`.
- If in doubt between two levels — choose the more detailed one. Extra detail is cheaper than a review comment.
- One class/service = one level. Do not mix levels within a task.

### When to Provide SQL
- New tables: full CREATE TABLE with comments and index justification.
- Table changes: ALTER TABLE + data migration if needed.
- SQL should be actual, not abstract descriptions.
- Migrations should be idempotent (IF NOT EXISTS, IF EXISTS).
- For cross-database compatibility (e.g., MySQL/PostgreSQL), note differences if any.

### When to Provide API Contracts
- New endpoints: method, URL, request JSON, response JSON, error codes.
- Changes to existing endpoints: what changes in the contract.
- Middleware and request filters.
- New events: name, when triggered, payload.

### When to Provide Diagrams
- Sequence diagram — for complex user flows with multiple participants.
- ER diagram — if the task creates/modifies multiple related tables.
- Not for every task — only when visualization genuinely aids understanding.

### Code Verification
- If the project has documentation tools, verify code examples against them. If documentation tools are unavailable, base examples on patterns found in the codebase and mark them: `⚠️ Not verified against project documentation — check conformance with project standards`.

## Progress

Progress and task/phase readiness **are not tracked in the SDD**. PROGRESS.md is used for that. The SDD is a static plan document — it should not contain `- [ ] Done` checkboxes or phase statuses.

## Existing Flow and Integration Points

The "Overview" section of the SDD must include:
- **Existing flow** — brief description of the current end-to-end data path in the affected modules. This gives the reviewer context: how the system works now.
- **Integration points** — specific places in the code where the new functionality fits in. Helps assess the organicity of the integration.

## Code Quality Principles

Code examples and architectural decisions in SDD tasks should follow:
- **SOLID** — single responsibility, dependency injection, open/closed principle.
- **DRY** — do not duplicate existing module logic; reference existing services/helpers.
- **Separation of concerns** — controller ≠ business logic, service ≠ HTTP, model ≠ presentation.
- **Module patterns** — follow the established conventions of the target module. If a module pattern violates best practices — note it and propose an improvement.

## Testing Strategy

Each SDD phase contains a testing strategy section:
- **Automated tests** — if the module has test infrastructure: unit tests for services, integration tests for API. Specify concrete test cases.
- **QA notes** — if automated tests are infeasible: manual verification scenarios, risks (edge cases, race conditions, performance), affected existing functionality.
- A mixed approach is acceptable: some parts covered by tests, some described for QA.
- **No phase should ship without answering "how do we verify this."**

## Overview (Section 1)

- Brief (no longer than half a page). The developer has already read the ADR.
- List affected modules and key decisions from the ADR — so there is no need to switch to the ADR.
- Do not repeat context and rationale from the ADR — only the essence of decisions.

## What Should NOT Be in the SDD

- Separate sections for "DB Schema", "API Design", "Component Design" — all of this belongs inside tasks.
- ADR repetition: context, rationale, alternatives, C4 diagrams — that is in the ADR.
- Vague descriptions without specifics: "implement module", "add integration".
- Readiness checkboxes, phase statuses, progress — that is in PROGRESS.md.
