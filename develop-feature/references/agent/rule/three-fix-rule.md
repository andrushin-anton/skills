# Rule: Three-Fix Rule

## Principle

If 3 attempts to fix the same error didn't help — the problem isn't in the code, it's in the approach.

## Rule

1. First fix attempt — ok, errors happen
2. Second attempt — carefully re-read the error, possibly a different root cause
3. Third attempt — the last one
4. **After the third failure — STOP.** Don't try a fourth time.

## What to Do After STOP

1. Document all 3 attempts and their results
2. Formulate a hypothesis: why isn't it working?
3. Suggest an alternative approach (not a patch, but a different solution)
4. Show the developer the diagnostics

## Diagnostics Format

```
### 3-Fix Rule triggered

Error: {description}

Attempt 1: {what was done} → {result}
Attempt 2: {what was done} → {result}
Attempt 3: {what was done} → {result}

Hypothesis: {why it's not working}
Suggestion: {alternative approach}
```

## Application

- 3 failed attempts = signal to reconsider the approach
- Implementer sub-agent: 3 fixes for one task → status BLOCKED
