# Scenario D: Feature Refinement

## When to Apply

Targeted refinement after completing scenario A, B, or C. The feature is already implemented, but minor fixes are needed — implementation bug, broken layout, incorrect import, feedback from QA/review.

## Input Artifacts

- Feature directory with ADR and implementation (preferred)
- Description of what's wrong (text from developer) — always required

## If There Is No Feature Directory

The feature may have been implemented without develop-feature (manually, in another tool). In that case:

1. **Ask the developer** what exactly needs to be fixed — fix context is required regardless of directory presence
2. **Recover context from the current branch:** `git log --oneline -20` + `git status` — determine which files were changed and as part of which task
3. Determine affected modules from changed files
4. Load the knowledge layer for those modules
5. Continue per the flow below (from step 3)

## Saving Artifacts

The fix description is not saved to a separate file — it is documented in `PROGRESS.md` upon completion.

## Flow

1. Load context: ADR + knowledge + `PROGRESS.md` (if available). If no directory — see "If There Is No Feature Directory" above
2. Listen to the developer — what exactly needs to be fixed
3. Determine the scope of fixes: which phases/files are affected
4. **Scale check:** if fixes affect >3 new files or require a new API/contract — suggest the developer switch to scenario A/B/C with an updated ADR
5. **STOP** — show the fix plan, wait for confirmation
6. Implement the fixes (usually targeted, no parallelism)
7. Write/update tests
8. Verify the result (use module skills)
9. Update `PROGRESS.md` — add a "Refinement" section
10. Show the result to the developer

ADR, SDD, and step 3 (implementation by phases) are skipped — go straight to implementing fixes (flow above), then to finalization (step 4 in SKILL.md).

## After Completion

Reflection is suggested at step 5 (completion) in SKILL.md — no need to push it separately. Refinement is a normal part of the process.
