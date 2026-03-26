# Mermaid Syntax Rules for ADR

These rules are **mandatory** when generating any Mermaid diagrams in an ADR. Violating these rules causes diagrams to fail to render.

## 1. General rules

- **Always mentally verify syntax** before output: every node must have a valid ID, every edge must have valid arrows.
- **Do not mix diagram types** in one `mermaid` block. One block — one type (`flowchart`, `sequenceDiagram`, `classDiagram`, etc.).
- **Use only `flowchart TB`/`flowchart LR`** for C4 diagrams. Do not use the deprecated `graph`.

## 2. Node IDs

- A node ID is an identifier WITHOUT spaces, special characters, or non-ASCII characters.
- **Allowed characters in IDs:** `a-z`, `A-Z`, `0-9`, `_`.
- **Forbidden in IDs:** spaces, hyphens `-`, dots `.`, parentheses, non-ASCII characters, any special characters.
- **Forbidden IDs** (Mermaid reserved words): `end`, `class`, `click`, `style`, `subgraph`, `direction`.

Correct:
```
UserBrowser["User Browser"]
MobileApp["Mobile App"]
DB_Main["Main DB (MySQL)"]
```

Incorrect:
```
User-Browser["Browser"]     <- hyphen in ID
mobile.app["Mobile"]        <- dot in ID
my app["App"]               <- space in ID
end["End"]                  <- reserved word
```

## 3. Node Labels

- **Always wrap labels in double quotes** inside square brackets: `NodeId["Label text"]`.
- This is mandatory even if the label contains only plain ASCII without special characters.
- **Forbidden characters inside labels** (break the parser even in quotes):
  - Double quotes `"` — replace with single quotes `'` or remove.
  - Hash `#` — replace with `Nr` or remove.
  - Backticks `` ` `` — remove.
- **Allowed characters inside quoted labels:** letters, digits, spaces, parentheses `()`, dots, commas, colons, slashes `/`, hyphens.

Correct:
```
Api["Controller / API"]
Cache["Tagged Cache"]
DB["MySQL / PostgreSQL"]
```

Incorrect:
```
Api[Controller / API]         <- no quotes — breaks on /
Cache[Tagged Cache (Redis)]   <- no quotes — breaks on parentheses
DB["MySQL "primary""]         <- quotes inside quotes
```

## 4. Edge Labels

- Use `-->|"text"|` for edge labels.
- Wrap edge label text in double quotes: `-->|"sync call"|`.
- Omit quotes only if the label is a single word without special characters: `-->|sync|` is acceptable.
- **Do not use parentheses, slashes, or colons** in edge labels without quotes.

Correct:
```
A -->|"sync"| B
A -->|"REST API call"| B
A -->|"async (queue)"| B
```

Incorrect:
```
A -->|sync call| B            <- space without quotes
A -->|REST/API| B             <- slash without quotes
A -- "label" --> B            <- invalid flowchart syntax
```

## 5. Subgraph

- Subgraph ID follows the same rules as node IDs (no spaces, non-ASCII, or special characters).
- Subgraph label goes in square brackets with quotes: `subgraph BackendLayer["Backend Layer"]`.
- **Always close `subgraph` with `end`** on a separate line.
- Do not nest subgraphs deeper than 2 levels — this often breaks rendering.

Correct:
```
subgraph BackendLayer["Backend"]
    Svc["Service"]
    Repo["Repository"]
end
```

Incorrect:
```
subgraph Backend Layer       <- space without quotes
    Svc["Service"]
end
```

## 6. Sequence Diagrams

- Participant names must have no spaces: `participant MobileApp as "Mobile App"`.
- Message text has no quotes, but **no `:` at the start and no `#`, `"`, `` ` `` anywhere**.
- For notes use `Note over A,B: text` or `Note right of A: text`.

Correct:
```
sequenceDiagram
    participant User as "User"
    participant Api as "REST API"
    participant DB as "Database"

    User->>Api: List request
    Api->>DB: SELECT query
    DB-->>Api: Result
    Api-->>User: JSON response
```

## 7. Pre-output checklist

Before outputting a ```mermaid``` block, go through this checklist:

1. [ ] All node IDs contain only `a-zA-Z0-9_`?
2. [ ] No ID matches a reserved word (`end`, `class`, `click`, `style`, `subgraph`)?
3. [ ] All node labels are wrapped in `["..."]`?
4. [ ] No `"`, `#`, or `` ` `` inside labels?
5. [ ] Edge labels with spaces/special characters are wrapped in `|"..."|`?
6. [ ] All `subgraph` blocks are closed with `end`?
7. [ ] Diagram type is specified on the first line (`flowchart TB`, `sequenceDiagram`, etc.)?
8. [ ] Only one diagram type per block?

## 8. ADR Examples

### C4 Context — correct example
```mermaid
flowchart TB
    User["End User"]
    System["Application"]
    ExtCRM["External CRM"]
    Push["Push Server"]

    User -->|"web / mobile"| System
    System -->|"REST API"| ExtCRM
    System -->|"push notifications"| Push
```

### C4 Container & Data Flow — correct example
```mermaid
flowchart TB
    subgraph Frontend["Frontend"]
        WebUI["Web UI"]
        MobApp["Mobile App"]
    end

    subgraph Backend["Backend"]
        Ctrl["Controller"]
        Svc["Domain Service"]
        Repo["Repository / ORM"]
    end

    subgraph Infra["Infrastructure"]
        DB["Database"]
        Cache["Cache"]
        Queue["Job Queue"]
    end

    WebUI -->|"ajax"| Ctrl
    MobApp -->|"REST"| Ctrl
    Ctrl -->|"sync"| Svc
    Svc -->|"read/write"| Repo
    Repo -->|"query"| DB
    Svc -->|"invalidate"| Cache
    Svc -->|"async task"| Queue
```
