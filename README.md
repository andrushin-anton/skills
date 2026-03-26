# Agent Skills

A collection of reusable skills for Claude Code, Codex, Cursor, etc. that provide a structured workflow for software architecture, planning, implementation, and retrospective analysis.

These skills are **project-agnostic** — install them on any codebase and use as-is.

## Skills

### `/adr` — Architecture Decision Record

Transforms a PRD (or requirements brief) into a structured ADR through deep codebase research. Conducts a user interview, spawns parallel sub-agents to explore the codebase, then synthesizes an architectural decision with C4 diagrams, trade-off analysis, and evidence-backed recommendations.

**Triggers:** "Create an ADR for...", "Prepare an architecture decision record...", "Transform this PRD into an ADR..."

### `/sdd` — Software Design Document

Takes an approved ADR and PRD and produces a detailed implementation plan organized by phases and tasks. Each task includes code examples, SQL, API contracts, and test strategy — enough detail for an LLM agent to implement without guessing and for a developer to review before any code is written.

**Triggers:** Use after ADR approval. Invoked by `/develop-feature` or directly.

### `/develop-feature` — Feature Development Orchestrator

Guides you through the full implementation lifecycle: scenario classification → ADR → SDD → phase-by-phase implementation with checkpoints. Supports five scenarios:

| Scenario | When to use |
|----------|-------------|
| **A** | Feature with PRD + UX mockups |
| **B** | Feature with incomplete requirements |
| **C** | Technical task (refactoring, optimization) |
| **D** | Refinement of an already-implemented feature |
| **E** | Micro-task (≤3 files, no architecture needed) |

Features adaptive autonomy levels (Guided / Balanced / Autonomous), context recovery after compression, and progress tracking via `PROGRESS.md`.

**Triggers:** Direct invocation only — `/develop-feature PRD.md`

### `/deep-research` — Codebase Investigation

Performs deep, read-only analysis of the codebase to answer a specific question. Uses a two-stage verification process (self-correction + synthesis) to ensure accuracy. Outputs a structured research report with file references and evidence.

**Triggers:** "How does X work in the codebase?", "Investigate the authentication flow...", "What's the data model for..."

### `/reflect` — Task Retrospective

Analyzes completed work, extracts reusable lessons, and turns them into actionable artifacts (new skills, documentation updates, hypotheses). Filters lessons by evidence quality and confidence level — single occurrences go to hypotheses, repeated patterns become artifacts.

**Triggers:** "Reflect on what we did", "Retrospective", "Lessons learned", "What worked and what didn't?"

## Installation

Copy the skill directories into your project's `.claude/skills/` folder:

```bash
# From your project root
cp -r /path/to/skills/* .claude/skills/
```

Or symlink them for shared use across projects:

```bash
mkdir -p .claude/skills
ln -s /path/to/skills/adr .claude/skills/adr
ln -s /path/to/skills/sdd .claude/skills/sdd
ln -s /path/to/skills/develop-feature .claude/skills/develop-feature
ln -s /path/to/skills/deep-research .claude/skills/deep-research
ln -s /path/to/skills/reflect .claude/skills/reflect
```

## How They Work Together

```
deep-research ─── answers specific questions about the codebase
      │
      ▼
     adr ─────── produces architectural decision
      │
      ▼
     sdd ─────── produces detailed implementation plan
      │
      ▼
develop-feature ─ orchestrates implementation by phases
      │
      ▼
   reflect ────── extracts lessons and improves the process
```

`/develop-feature` orchestrates the full pipeline (calling `/adr` and `/sdd` internally), but each skill can also be used independently.

## Project Knowledge Layer

Skills automatically look for project-specific knowledge in:

- `.ai/knowledge/` — project-wide conventions (coding standards, architecture overview)
- `{module}/.ai/knowledge/` — module-specific knowledge

If these directories exist, skills will load `overview.md` and `architecture.md` to inform their decisions. If they don't exist, skills work fine without them.

## Key Design Decisions

- **Parallel sub-agents** — Research phases use cheap models (Haiku/Sonnet) in parallel for speed and cost efficiency; expensive models (Opus) only for synthesis
- **Evidence-based** — Every claim must reference specific files, code, or documentation. Unverified assumptions are explicitly marked
- **Human-in-the-loop** — Mandatory stop points after ADR and SDD for developer review before implementation begins
- **Context-aware** — Skills detect when context is compressed and trigger recovery procedures to reload artifacts
- **VCS-integrated** — Implementation phases include git status checks and progress tracking
