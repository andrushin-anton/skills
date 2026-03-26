# Loading the Knowledge Layer

## General knowledge (project)

Read `.ai/knowledge/` at the repository root — it contains general code organization rules for the project (backend, frontend, mobile). These apply to all modules.

## Module knowledge

Check both possible locations:
- `{module}/.ai/knowledge/`
- `{module}/dev/.ai/knowledge/`

## What to read

**Required** (read immediately):
- `overview.md` — general module description
- `architecture.md` / `architecture/` — architecture

**As needed** (load during work when the need arises):
- `contracts.yaml` / `contracts.md` — contracts and API (if the task affects API)
- `scenarios.md` — user scenarios (if the task affects UX)
- `module.yaml` — module metadata
- Other `.md` and `.yaml` files — when questions arise during the process

## If the Knowledge Layer Is Missing

If none of the directories exist — continue without it. The ADR will rely on codebase research via `/adr`.
