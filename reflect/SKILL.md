---
name: reflect
description: Retrospective after a completed task. Analyzes the process, extracts patterns, and generates actionable artifacts — skills, documentation, tool proposals. Use after finishing a task. Triggers — reflect, retrospective, lessons learned, what can we improve, what did we learn, what worked, takeaways, session summary, wrap up. NOT for code analysis (use deep-research). NOT for PR review (use review-pr).
---

# Reflect — Task Retrospective

Analyze the completed work, extract reusable lessons, and turn them into artifacts.

## Precondition: Reflection Scope

Reconstruct from the conversation context:
- The user's original request
- Key execution steps
- Final outcome (success / partial success / failure)
- Effort spent (iterations, dead ends)

If context is insufficient — ask clarifying questions.

## Step 1: Process Analysis

Answer each question, backing it up with **concrete evidence**:

1. **Outcome:** Was the task completed? Gap between expected and actual?
2. **Approach:** Was it optimal? What alternatives would have been better?
3. **Friction:** Where was the most time/tokens lost? (dead ends, retries, missing knowledge)
4. **Knowledge:** What project knowledge was used / gained?
5. **Tools:** Which skills / tools helped / were missing?

## Step 2: Lesson Extraction

For each lesson, fill in a card:

```
LESSON: [short name]
TYPE: fact | procedure | pattern | anti-pattern
EVIDENCE: [specific file:line / error / behavior]
CONFIDENCE: high | medium | low
RECURRENCE: first time | seen before | stable pattern (3+)
```

**Quality filters:**
- EVIDENCE is empty → lesson is discarded (hallucination guard)
- CONFIDENCE = low AND RECURRENCE = first time → lesson goes to **hypotheses**, not artifacts
- Lesson contradicts known project facts → re-verify before creating an artifact

## Step 3: Artifact Classification

For each lesson with confidence >= medium, determine the target artifact:

| Lesson type | Artifact | Action |
|-------------|----------|--------|
| Procedure (how to do X) | New skill | Create or update skill files directly |
| Procedure improvement | Existing skill | Propose changes to existing skill definitions |
| Architectural knowledge | Documentation | Create or update documentation files directly |
| Automatable step | Tool | Specification (name, parameters, behavior) |
| Hypothesis (first time) | Local file | `hypotheses.md` in the skill's directory |

## Step 4: Artifact Generation

### Skills and Documentation
To create or modify skills and documentation — create or update skill files directly. Before doing so:
1. Formulate what exactly to create/modify and why
2. Ask the user: "Create [artifact]?"
3. Upon confirmation — make the changes

### Tool
If the task required manual automation:
- Describe: name, input parameters, output data, behavior
- Estimate complexity (simple / medium / complex)

### Hypothesis
If a lesson is encountered for the first time and confidence is low — append it to `.claude/skills/reflect/hypotheses.md`. Store hypotheses in the skill's directory so they persist between sessions. After 3+ recurrences — promote the hypothesis to a full artifact.

## Step 5: Report

```markdown
# Retrospective: [task name]

## Outcome
[1-2 sentences]

## What Worked
- [item with evidence]

## What Can Be Improved
- [item with evidence]

## Extracted Lessons
| Lesson | Type | Artifact | Status |
|--------|------|----------|--------|
| ... | procedure | skill X → `.claude/skills/x/` | proposed |
| ... | improvement | skill Y | diff proposed |
| ... | hypothesis | hypotheses.md | saved |

## Created / Updated Artifacts
- [file paths]

## Hypotheses
- [lesson] — saved in hypotheses.md, awaiting recurrence
```

## Constraints

- Reflection creates only knowledge artifacts (skills, documentation, hypotheses) — project source code is not modified, because the goal is to extract lessons, not to continue implementation.
- Artifacts are created only after user confirmation — to avoid unnecessary noise.
- A single occurrence goes to hypotheses (hypotheses.md), not to artifacts — generalizing from one observation is unreliable.
