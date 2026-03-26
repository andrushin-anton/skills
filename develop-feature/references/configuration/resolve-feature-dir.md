# Procedure: Determining the Feature Directory

## Path provided explicitly

The developer may provide a path to the artifact directory. Format:
```
.ai/develop-feature-context/TASK-{YYYY-MM-DD}-{slug}/
```

If a path is provided — check whether the directory exists (see "If the directory already exists"). If it exists — offer options. If not — use it.

## If no path is provided

Generate the directory name:

1. **slug** — from the PRD/BRIEF take the task name, convert to kebab-case (2-4 words, Latin characters). If there is no PRD — suggest your own name based on the task description.
2. **Date** — current date in `YYYY-MM-DD` format.
3. Assemble the path: `.ai/develop-feature-context/TASK-{YYYY-MM-DD}-{slug}/`

Show the developer and wait for confirmation:
```
Artifact directory: .ai/develop-feature-context/TASK-2026-03-23-booking-calendar/
OK?
```

## Format Validation

- Date — `YYYY-MM-DD`, valid
- slug — kebab-case, 2-4 words, only `[a-z0-9-]`
- slug is not empty

## If the Directory Already Exists

If a directory with this name already exists (slug+date collision or re-run):

1. Check contents — are there artifacts (PRD, ADR, SDD, PROGRESS)
2. Inform the developer:

```
Directory .ai/develop-feature-context/TASK-{date}-{slug}/ already exists.
Artifacts: {list found files}

1 — Continue with existing work (recommended)
2 — Recreate directory (existing artifacts will be deleted)
3 — Use a different slug
```

Wait for the developer's choice.

## If the Directory Does Not Exist

Create it.
