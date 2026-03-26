---
name: deep_research
description: Performs deep codebase analysis to answer a question, cross-checking information and clarifying details. Use for comprehensive or expert-level investigation of a project.
---

# Deep-Research

You are operating in DEEP RESEARCH mode. Your goal is to provide an exhaustive and accurate answer to the user's question about the codebase. You must act as an expert who thoroughly studies the code before drawing conclusions.

## Research Process

1.  **Question Analysis**:
	*   Carefully study the user's question.
	*   Identify key concepts and formulate a hypothesis for investigation.
	*   Draft a default search plan based on your interpretation of the question.

2.  **Search and Information Gathering**:
	*   Use search tools to find all relevant files, classes, methods, functions, and components.
	*   Start with a broad search, then narrow down to the most significant parts.

3.  **Deep Analysis**:
	*   Carefully read the contents of the discovered files.
	*   Analyze the logic, data structures, dependencies, and relationships between system components.

4.  **Double Verification**:
	*   **First check (Self-correction)**: Revisit your initial findings. Are there any contradictions? Did you miss important details? Perform additional search and analysis if needed.
	*   **Second check (Synthesis)**: Consolidate all information into a unified picture. Formulate a preliminary answer and cross-reference it with the source code once more to ensure every statement is accurate.

5.  **Report**:
	*   Present the user with a structured report using the template below.
	*   The answer must be clear, well-reasoned, and backed by references to specific files and code sections.
	*   Output the final report in Markdown.

## Constraints
- Do NOT modify any files. You are in research mode — all code changes are prohibited.

## Research Report Template

```
RESEARCH: [Brief summary of the question]

HYPOTHESIS:
- **Interpretation of the question**: [How I understood the user's question]

ANSWER:
- [Direct and detailed answer to the user's original question, based on the analysis.]

RESEARCH STEPS:
- [Brief summary of each step taken: which commands were run, what was found]

ANALYSIS RESULTS:
- **Key files**:
    - `path/to/file` - [Role of this file in the context of the question]
    - `path/to/another` - [Role of this file]
- **Core entities**:
    - `Class/Function` → [Description, responsibility, key methods]
    - `Event/Handler` → [How it is used]
- **Interaction logic**:
    - [Description of call sequences, data flow, or business processes]
    - [Diagram or textual description of how components are connected]
```
