# Rule: Verification Gate

## Principle

No code is considered ready without fresh proof of correctness.
"Should work" = not verified = not ready.

## 5-Step Gate

1. **DETERMINE** — which command to run for verification
2. **EXECUTE** — run the command
3. **READ** — read the ENTIRE output (not just the first 3 lines)
4. **CONFIRM** — the output confirms correctness
5. **REPORT** — only now can you say "done"

## Red Flags (prohibited phrases)

- "Should work" → NOT verified
- "Probably ok" → NOT verified
- "Logically it should be correct" → NOT verified
- "Tests should pass" → NOT run

## When There Are No Tests

If a test runner is not configured for the module:
1. Syntax check — minimum
2. Write a minimal test — one happy path
3. If impossible — document in the report: "Verification: syntax check only, test runner not configured"

## Backward Compatibility

If a public API was changed (REST endpoint, database model, exported module interface):
- Check backward compatibility
- Find dependent modules via grep for usage of the changed API
- Ensure existing calls are not broken

## Application

- Verify after each task
- Re-verify after completing a phase
