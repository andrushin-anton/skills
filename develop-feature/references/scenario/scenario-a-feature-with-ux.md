# Scenario A: Feature with Design (PRD + UX)

## When to Apply

The developer provided a ready PRD and UX mockups (Figma link or other format).

## Input Artifacts

- PRD (required) — path to file or text
- UX (required) — Figma link or path to mockups

## Saving Artifacts

1. Save the PRD as `PRD-{slug}.md` in the feature directory
2. Extract and save UX context (see below)

## Extracting UX Context

### Figma Link

If a Figma link is provided:

1. **Extract parameters from the URL:**
   - Format: `figma.com/design/:fileKey/:fileName?node-id=:nodeId`
   - Convert `-` to `:` in nodeId (e.g., `257-58413` → `257:58413`)
   - For branch links: `figma.com/design/:fileKey/branch/:branchKey/:fileName` → use `branchKey` as `fileKey`

2. **Call Figma MCP `get_design_context`** with the extracted `nodeId` and `fileKey`

3. **You will receive:**
   - Screenshot of the mockup
   - React/Tailwind reference code (adapt to the project's stack)
   - Component descriptions and their properties
   - Text styles, colors, tokens
   - Code Connect snippets (if configured) — use the mapping to codebase components

4. **Save** the result as `UX-figma-{slug}.md` in the feature directory:
   - Screenshot — as a Figma link (don't save the binary file)
   - Component descriptions, styles, tokens — in markdown
   - Reference code — as a code block marked "adapt to the project's stack"

### Other Mockup Formats

If mockups are provided in another format (images, PDF, HTML prototype):

1. Save the path to the mockups in the feature directory
2. **Check consistency with PRD** — components and screens in the mockups should match what is described in the PRD. If there are discrepancies — document them and show the developer at the STOP point

## ADR Generation

Call `/adr` with:
- PRD — path to the saved file
- UX — path to `UX-figma-{slug}.md` or mockup files

After generation → ADR validation (step 2 in SKILL.md).

## SDD Generation

After ADR approval, call `/sdd` with:
- ADR — path to the approved ADR
- PRD — path to `PRD-{slug}.md`
- UX — path to UX artifacts

After generation → SDD validation (step 2.5 in SKILL.md).

## Flow

```
PRD + UX → UX context extraction → Context → /adr → STOP (ADR validation) → /sdd → STOP (code review) → [new dialog] → Implementation → Completion
```
