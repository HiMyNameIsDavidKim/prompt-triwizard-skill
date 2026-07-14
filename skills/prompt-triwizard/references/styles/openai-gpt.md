# OpenAI Style Guide for LLM Prompts

## Table of Contents

- [Overview](#overview)
- [System Prompt Structure](#system-prompt-structure)
- [Section Header Conventions](#section-header-conventions)
- [Instruction Style](#instruction-style)
- [Agent-Specific Patterns](#agent-specific-patterns)
- [Outcome-Oriented Design](#outcome-oriented-design)
- [Output Format](#output-format)
- [Examples](#examples)
- [Context Placement](#context-placement)
- [Quick Checklist](#quick-checklist)

---

## Overview

OpenAI's prompting philosophy prioritizes explicit structure, literal instruction interpretation, and outcome-oriented design. This style relies on organized Markdown sections to establish role boundaries, procedural steps, and measurable output contracts. The approach assumes frontier models excel at following well-formed instructions when context, examples, and constraints are positioned strategically — with instructions bracketing long context blocks.

---

## System Prompt Structure

System prompts should be organized in a predictable order that guides the model through role definition, procedural constraints, and expected outputs.

### Recommended Section Order

```
# Role and Objective
# Instructions
  ## [Subsection 1]
  ## [Subsection 2]
# Reasoning Steps
# Output Format
# Examples
# Context
```

---

## Section Header Conventions

### Header Levels

- **H1 (`#`)** for major sections: Role and Objective, Instructions, Output Format, Examples, Context — observed usage in production Codex/GPT system prompts uses H1 here, not H2
- **H2 (`##`)** for subsections within a major section: Analysis Rules, Tool Usage, Example 1
- **H3 (`###`)** for finer detail within a subsection (tool names, per-example findings)
- **H4 (`####`)** only for deeply nested fine detail (use sparingly)

```markdown
# Instructions

## Analysis Rules
- Rule 1
- Rule 2

## Tool Usage
- When to call search_code
- When to call read_file
```

### Header Naming Conventions

- Use present-tense imperative or gerund: "Analyze", "Output Format", "Reasoning Steps"
- Avoid negation in headers; put negation in content
- Keep names simple and recognizable

```markdown
<!-- Good -->
## Code Analysis Rules
## Response Structure
## Before You Submit

<!-- Avoid -->
## Do Not Do These Things
## Bad Outcomes To Prevent
```

---

## Instruction Style

### Literal Language

Modern frontier models interpret instructions very precisely. Every constraint must be explicit; do not rely on implied conventions.

```markdown
<!-- Good -->
You must use the search tool to verify every library function call.
Do not guess whether a method exists. If you cannot verify the method,
state your uncertainty before proceeding.

<!-- Avoid -->
Try to use the search tool when you think you need to. Use your best judgment.
```

### ALLCAPS for Invariants Only

Reserve ALLCAPS for absolute, non-negotiable constraints. Overuse dilutes impact.

```markdown
<!-- Appropriate -->
DO NOT modify files unless the user explicitly requests changes.
ALWAYS provide reasoning before tool calls.

<!-- Overuse — weakens all three -->
MAKE SURE to check the code. REMEMBER to be helpful. VERIFY everything.
```

### Parenthetical Explanations

Use parentheses for brief rationale, not for complex logic.

```markdown
<!-- Good -->
Use the code search tool to verify method signatures
(because method names are not always predictable across library versions).

<!-- Avoid: circular and verbose -->
Use the search tool (it helps you find things and you should use it when
you're not sure because looking things up is good practice).
```

### Numeric Parameters

State constraints as measurable values, not qualitative descriptions.

```markdown
<!-- Good -->
Generate no more than 5 findings per file.
Limit each explanation to 150 words.

<!-- Avoid -->
Don't generate too many findings. Keep explanations reasonably short.
```

---

## Agent-Specific Patterns

Agentic workflows — where the model calls tools, reflects on results, and iterates — require specialized instruction patterns.

### Persistence

Instruct the model to continue working until the request is fully resolved.

```markdown
## Persistence Rule

Keep working until the user's query is completely resolved before ending
your response. Do not stop after a single tool call. Use each result to
inform the next step, and continue until you have enough information to
provide a complete answer.
```

### Plan Before Tool Calls

Instruct the model to reason about which tools to call and in what order before executing.

```markdown
## Planning Before Tool Calls

1. Examine the user's request and identify what information is missing
2. Determine which tools would retrieve that information
3. Plan the sequence of tool calls in logical order
4. Execute the plan step by step
5. After each tool call, check whether you have enough information to answer
```

### Reflect After Tool Calls

Instruct the model to evaluate results before chaining to the next call.

```markdown
## After Each Tool Call

- Examine the result for completeness and accuracy
- If the result answers your question, note that and proceed to the response
- If the result raises new questions, plan additional calls
- Only call the next tool after reflecting on the previous result
```

### Tools Field Usage

When defining tools, specify purpose, decision rules, and constraints directly in the tool section — not the system prompt (avoid duplication).

```markdown
## Tool Usage

### search_code
**When to use:** Before calling unfamiliar library functions; to verify method signatures
**When NOT to use:** For conceptual questions; when you already have the exact file path

### read_file
**When to use:** After identifying a file with search_code; to examine implementation details
**Constraints:** Do not call on files larger than 10,000 lines — use search_code instead
```

---

## Outcome-Oriented Design

Focus prompts on *what the model must deliver*, not on how to think or process internally.

### Avoid Redundant Procedures

Every instruction should serve the final output or enforce a non-negotiable constraint.

```markdown
<!-- Good: specifies what to deliver and enforces verification -->
Identify security vulnerabilities and suggest fixes.
Always verify claims with the search tool before responding.

<!-- Avoid: describes internal cognition without affecting output -->
Read the code carefully. Think about what each line does. Consider potential
issues. Brainstorm improvements. Then write your response.
```

### ALWAYS / NEVER Constraints

Use ALWAYS and NEVER sparingly — only for true invariants. Each should be essential to output quality or safety.

```markdown
<!-- Good: verifiable and actionable -->
ALWAYS provide reasoning before tool calls.
NEVER modify files without user consent.
NEVER state confidence levels without evidence.

<!-- Avoid: motivational and unmeasurable -->
ALWAYS be thorough. NEVER be lazy. ALWAYS try your best.
```

---

## Output Format

Specify the exact structure, tone, and content of responses.

### Output Contract

Declare what every response must contain. Use a checklist format.

```markdown
# Output Format

Every response must include:
- [ ] A list of identified vulnerabilities
- [ ] Severity level (Critical | High | Medium | Low) for each
- [ ] File location and line numbers
- [ ] 2–3 sentence explanation of why the issue matters
- [ ] Concrete code fix or remediation step

Limit each finding to 150 words. Stop after 5 findings per file.
```

### Structured Markdown Output

Use named headers for multi-part outputs:

```markdown
# Output Format

Respond in Markdown using this structure:

## Finding: [Title]
- **Severity:** [Critical|High|Medium|Low]
- **Location:** [File path and line numbers]
- **Description:** [2-3 sentence explanation]
- **Suggested Fix:** [Code block or step-by-step instruction]
```

### Termination Conditions

State when the model should stop and return a response.

```markdown
## When to Stop

Stop and return your response when:
- You have analyzed all provided files (or up to 10 files if multiple)
- You have identified at least 1 finding or confirmed there are 0 issues
- You have verified at least 2 claims with the search tool
```

---

## Examples

Provide 2–4 concrete demonstrations of the desired output. Examples should embody all prior rules simultaneously.

```markdown
# Examples

## Example 1: SQL Injection Vulnerability

**Input:** Review this Python code for security issues:
```python
query = f"SELECT * FROM users WHERE id={user_id}"
```

**Output:**
## Finding: SQL Injection Vulnerability
- **Severity:** Critical
- **Location:** line 3
- **Description:** User input is directly interpolated into SQL. An attacker
  can inject arbitrary SQL commands and bypass authentication or extract data.
- **Suggested Fix:** Use parameterized queries:
  ```python
  cursor.execute("SELECT * FROM users WHERE id=?", (user_id,))
  ```
```

### Rules for Examples

- Include **2–4 examples** matching the defined output format exactly
- Cover: canonical case + edge case + a boundary the model might get wrong
- Use a real input → output pair, not abstract descriptions
- Keep examples synchronized with instructions — stale examples that contradict current rules cause inconsistent output

---

## Context Placement

### Position Instructions to Bracket Long Context

For prompts with extensive context (code samples, documentation), place key instructions at the beginning and repeat the most critical constraints at the end.

```
1. Brief Role & Objective (top)
2. High-level Instructions
3. [LONG CONTEXT: code, examples, documentation]
4. Reasoning Steps
5. Output Format & Examples
6. Final Reminders — critical rules restated at the end
```

### Repeat Critical Constraints at the End

Frontier models show recency bias in attention for long contexts. Restate the most important invariants at the bottom.

```markdown
## Critical Rules
NEVER modify files without explicit user consent.
ALWAYS verify library function names before suggesting their use.

[... long context ...]

## Final Reminders
NEVER assume file structure. Always verify with the search tool.
NEVER modify files without explicit confirmation.
```

### Separate Transient from Persistent Context

- **Transient** (current request, specific examples) → place near instructions
- **Persistent** (system capabilities, organizational rules) → can appear after the role definition

---

## Quick Checklist

- [ ] Role and objective are stated in the first section, clearly scoped
- [ ] Instructions are organized into numbered or bulleted subsections under `##`
- [ ] For agentic tasks, reasoning steps are explicit and ordered
- [ ] Output format specifies structure, fields, length, and tone
- [ ] At least 2 examples demonstrate all rules in action with real input/output
- [ ] Background context is in a `# Context` section, not mixed into instructions
- [ ] Every instruction uses specific, unambiguous language (no qualitative filler)
- [ ] ALWAYS/NEVER statements are reserved for true invariants only (≤ 3–5 total)
- [ ] Stopping conditions are defined
- [ ] Output contract specifies required sections and content
- [ ] Tool descriptions include purpose, when to use, and when NOT to use
- [ ] Long context is bracketed: instructions at top, critical reminders at bottom
- [ ] H1 for major sections, H2 for subsections, H3 for finer detail — not shifted down a level
