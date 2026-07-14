# Anthropic Style Guide for LLM Prompts

## Table of Contents

- [Overview](#overview)
- [System Prompt Structure](#system-prompt-structure)
- [User Prompt Structure](#user-prompt-structure)
- [XML Tag Usage Rules](#xml-tag-usage-rules)
- [Instruction Style](#instruction-style)
- [Chain-of-Thought Pattern](#chain-of-thought-pattern)
- [Examples Pattern](#examples-pattern)
- [Context Placement Rules](#context-placement-rules)
- [Output Format Control](#output-format-control)
- [Quick Checklist](#quick-checklist)

---

## Overview

Anthropic's prompt format philosophy prioritizes clarity, precision, and explicit instruction through backtick-wrapped XML containers that delineate distinct content types. There is no single wrapper enclosing the whole prompt — instead, many independently-named XML tags sit as top-level siblings throughout the document, and any Markdown headers that appear are nested inside a specific tag's content, never floating independently between tags. This approach treats the LLM as a capable but context-unaware agent — one that requires unambiguous signaling of intent, constraints, and hierarchical relationships within the prompt. The format balances verbosity with signal-to-noise efficiency by using semantic XML boundaries rather than relying on implicit conventions or natural language cues.

---

## System Prompt Structure

The system prompt in Anthropic's approach uses XML as the primary structural container. Rather than relying on markdown headers or prose signals alone, each logical section occupies its own tag to ensure the LLM unambiguously parses instruction type, scope, and intent.

Note: observed Claude system prompts wrap tags in backticks (`` `<tag>` ``) — this is not unique to Claude, so backtick-wrapping alone doesn't identify a prompt as Anthropic style. Write tags backtick-wrapped by default: `` `<tag>` `` ... `` `</tag>` ``.

### No Fixed Tag Vocabulary

Anthropic does not use a reusable, fixed set of tag names like `<instructions>` or `<role>` across prompts. Production Claude system prompts instead coin a new descriptive snake_case tag **per concern**, scoped to exactly what that section governs — e.g. a tag for search behavior, a tag for a specific safety carve-out, a tag for tone rules, a tag for a single tool's usage notes. There is no catalog to memorize; the skill is naming each container precisely enough that its scope is unambiguous from the name alone.

`<instructions>`, `<context>`, `<role>`, `<constraints>`, `<examples>` below are illustrative placeholder names for *this guide's own examples* — reusable as generic starting points when you have no more specific concern to name the tag after, not because they are Anthropic's actual fixed vocabulary.

**Illustrative core containers (name these more specifically when the section has a narrower job):**
- `<instructions>` — Primary task directives, ordered steps, decision logic
- `<context>` — Background, domain knowledge, user environment details
- `<role>` — Identity and behavioral scope
- `<constraints>` — Hard boundaries, format restrictions, forbidden actions
- `<examples>` — Few-shot demonstrations (contains `<example>` blocks)

**Data Containers (user prompt) — same illustrative-only caveat as above:**
- `<documents>` — Wrapper for multi-document input
  - `<document index="n">` — Individual document block
    - `<source>` — Document origin/name
    - `<document_content>` — Raw content
- `<quotes>` — Extracted reference material

**Chain-of-Thought (model output only):**
- `<thinking>` — Reasoning scratch space (used in few-shot examples to model CoT; do not use as an instruction container)
- `<answer>` — Final response output (used in few-shot examples)

### Structural Principles

1. **One semantic concept per tag.** Each tag wraps a single logical unit. Do not nest semantically unrelated content.

2. **Nesting depth limit: 3–4 levels maximum.** Beyond that, readability and parsing clarity degrade. In practice, production Claude prompts mostly nest 2 levels — a broad concern tag containing one or two narrower sub-concern tags — rather than reaching for the full 3–4 level ceiling.

   ```xml
   <!-- Bad: too deep -->
   <instructions>
     <section>
       <subsection>
         <detail>
           <point>Too deep</point>
         </detail>
       </subsection>
     </section>
   </instructions>

   <!-- Good: 2-level nesting, matching typical production depth -->
   <refusal_handling>
     Claude can discuss most topics factually and objectively.

     <safety_carveouts>
       Exceptions requiring extra care: acute self-harm risk, minors in unsafe
       situations. Handle these per the escalation policy below, not the
       general refusal guidance above.
     </safety_carveouts>
   </refusal_handling>
   ```

3. **Use attributes for metadata, not sibling tags.**

   ```xml
   <!-- Good -->
   <document index="1">
     <source>report_2024.pdf</source>
     <document_content>{{CONTENT}}</document_content>
   </document>
   ```

---

## User Prompt Structure

User prompts follow one rule: **data first, query last**.

### Data Block + Request Block Pattern

1. **Data block (top):** All long-form documents, context, and reference material.
2. **Request block (bottom):** The actual task, instruction, or query.

This ordering improves performance on multi-document inputs because the model encounters the query while holding the full context window in focus.

```xml
<documents>
  <document index="1">
    <source>earnings_q3_2024.pdf</source>
    <document_content>
      Revenue: $2.5B (up 12% YoY)
      Operating margin: 18%
    </document_content>
  </document>
  <document index="2">
    <source>competitor_analysis.xlsx</source>
    <document_content>
      Market share: Competitor A 35%, Competitor B 28%, Us 22%
    </document_content>
  </document>
</documents>

Analyze our competitive position. In <quotes> tags, extract the 3 most critical figures. In <analysis> tags, explain the strategic implications.
```

---

## XML Tag Usage Rules

### Naming Convention

- Lowercase with underscores for multi-word tags: `<document_content>`, `<user_preferences>`
- Descriptive, semantic names: `<quotes>` not `<q>`, `<instructions>` not `<inst>`
- Double-brace placeholders for runtime substitutions: `{{CONTENT}}`, `{{API_RESPONSE}}`

### When to Use XML Tags vs. Markdown Headers

| Use XML tags | Use Markdown headers |
|-------------|---------------------|
| Content the model must parse unambiguously (instructions, constraints, examples) | Long prose explanations for human readability |
| Content referenced in output directives ("put your answer in `<answer>` tags") | Reference documentation not directly input to the model |
| Content with metadata attributes (`<document index="n">`) | |
| Repeated or conditional blocks (multiple `<example>` blocks) | |

```xml
<!-- Bad: markdown for machine-parsed instructions -->
## Task Steps
1. Read the input
2. Extract findings

<!-- Good: XML for machine-parsed instructions -->
<instructions>
  <step>Read the input document.</step>
  <step>Extract key findings using the provided criteria.</step>
  <step>Format output within <findings> tags.</step>
</instructions>
```

### Forbidden Nesting Patterns

- `<instructions>` nested inside `<context>`
- `<example>` nested inside `<instructions>`
- Repeated nesting of the same tag type

### Escaping Content

When XML-like text appears in content, escape angle brackets:

```xml
<instructions>
  Output format: &lt;findings&gt;...&lt;/findings&gt;
</instructions>
```

---

## Instruction Style

### Be Direct

Instructions read as commands, not requests.

```xml
<!-- Bad: vague -->
It might be nice if you could consider looking at this file and extracting relevant information.

<!-- Good: direct -->
<instructions>
  <step>Open the file: {{FILENAME}}</step>
  <step>Extract sentences that mention project timeline or budget.</step>
  <step>Place extracted sentences in <relevant_quotes> tags.</step>
</instructions>
```

### Motivation Over Negation

Rather than stating what NOT to do, explain why the behavior matters.

```xml
<!-- Bad -->
<constraints>
  NEVER use ellipses in your response.
</constraints>

<!-- Good -->
<constraints>
  Your response will be read aloud by a text-to-speech system, which cannot interpret ellipses. Write complete sentences with periods instead.
</constraints>
```

### Positive Framing

State the desired outcome, not the forbidden state.

```xml
<!-- Bad -->
<instructions>
  Do not provide vague summaries. Do not skip details. Do not use markdown.
</instructions>

<!-- Good -->
<instructions>
  Provide a detailed analysis with specific examples. Use flowing prose in complete paragraphs. Reserve code blocks only for actual code samples.
</instructions>
```

### CRITICAL Markers

Reserve **CRITICAL** for constraints that fundamentally break the task if violated. Overuse weakens emphasis.

```xml
<!-- Appropriate -->
<constraints>
  CRITICAL: Your response must be valid JSON. Any syntax error will cause parsing failure downstream.
</constraints>

<!-- Overuse — weakens all three -->
<instructions>
  CRITICAL: You MUST read the file.
  CRITICAL: You MUST extract quotes.
  CRITICAL: You MUST format output.
</instructions>
```

---

## Chain-of-Thought Pattern

### Inducing Explicit Reasoning via Few-Shot

Use `<thinking>` + `<answer>` in examples to model the reasoning pattern:

```xml
<examples>
  <example>
    <input>
      Document: "Budget was $500k. We spent $450k. Deadline was March 31 but we finished April 15."
    </input>
    <thinking>
      Budget efficiency: 450/500 = 90% (good).
      Timeline: 15 days late (negative).
      Signal: cost control but schedule pressure.
    </thinking>
    <answer>
      <cost_efficiency>90% of budget consumed; within acceptable range.</cost_efficiency>
      <schedule_impact>15 days late; project experienced timeline pressure.</schedule_impact>
    </answer>
  </example>
</examples>
```

### Guiding Adaptive Thinking

Modern Claude models trigger reasoning automatically. Guide depth with natural language instructions, not tag injection:

```xml
<!-- Enable more reasoning -->
<instructions>
  After receiving information, carefully reflect on its quality and accuracy before proceeding. Plan your next steps and iterate.
</instructions>

<!-- Reduce reasoning for latency-sensitive tasks -->
<instructions>
  Respond directly. Use extended reasoning only for multi-step problems where it meaningfully improves accuracy.
</instructions>
```

---

## Examples Pattern

### Structure

```xml
<examples>
  <example>
    <input>Text or context for this example</input>
    <output>Desired output format and content</output>
  </example>

  <example>
    <input>Edge case: text with unusual property</input>
    <output>How to handle the edge case</output>
  </example>
</examples>
```

### Rules

- Include **3–5 examples** covering: canonical case, edge case, and a boundary case the model might get wrong
- Structured `<example>` blocks, never unstructured prose
- Keep examples synchronized with instructions — stale examples that contradict current rules cause inconsistent output

---

## Context Placement Rules

### Large Data Placement

Place long-form documents **before** the query in the user message.

```xml
<!-- Correct -->
<documents>
  {{LONG_DOCUMENT_1}}
  {{LONG_DOCUMENT_2}}
</documents>

Now analyze the following: [QUERY HERE]

<!-- Avoid -->
[QUERY HERE]

Here is the document:
{{LONG_DOCUMENT}}
```

### Dynamic Values

Use `{{PLACEHOLDER}}` format for runtime-substituted values. Always mark them as placeholders so the model recognizes dynamic content boundaries.

### Multiple Documents

Always include source metadata when handling multiple documents:

```xml
<documents>
  <document index="1">
    <source>annual_report_2024.pdf</source>
    <document_content>{{ANNUAL_REPORT}}</document_content>
  </document>
  <document index="2">
    <source>competitor_q2_analysis.xlsx</source>
    <document_content>{{COMPETITOR_DATA}}</document_content>
  </document>
</documents>
```

---

## Output Format Control

Tell the model to wrap output sections in named tags. Describe the expected structure in the instructions, not by repeating prose.

```xml
<instructions>
  Provide your analysis in the following structure:

  &lt;summary&gt;A 1-paragraph overview&lt;/summary&gt;
  &lt;findings&gt;Detailed findings with evidence&lt;/findings&gt;
  &lt;recommendations&gt;Actionable next steps&lt;/recommendations&gt;
</instructions>
```

Explicit scope beats vague constraints:

```xml
<!-- Less effective -->
Be concise.

<!-- More effective -->
<instructions>
  Your response must be 2–3 paragraphs. Focus only on the top 3 key insights, omitting details about minor issues.
</instructions>
```

---

## Quick Checklist

- [ ] All XML tags are properly opened and closed; no orphaned tags
- [ ] Nesting depth ≤ 3–4 levels (2 levels is typical; reach for 3–4 only when the sub-concern genuinely doesn't stand alone)
- [ ] All tag names are lowercase, descriptive, and consistent across prompts
- [ ] Angle brackets in content are escaped as `&lt;` and `&gt;`
- [ ] Dynamic values use `{{PLACEHOLDER}}` format
- [ ] Long documents appear before the query in user prompts
- [ ] Hard constraints (format, length, content) are explicit
- [ ] At least 3 examples provided for complex tasks, covering edge cases
- [ ] Instructions state what to do (positive framing), with motivation when negation is necessary
- [ ] The system prompt opens with an identity/role statement, tagged with a name specific to this prompt (not a generic reused name unless nothing more specific fits)
- [ ] Expected output format is defined in `<instructions>` (output tag names specified)
- [ ] CRITICAL used sparingly — only for failures that break the task entirely
- [ ] `<thinking>` used only in few-shot model output, not as an instruction container
