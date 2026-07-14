# Use Case: Single-Shot Transform Tasks

## Overview

A single-shot transform node takes one input and returns one structured output in a single call: classification, extraction, summarization, translation, and similar tasks. There is no dialogue, no tool loop, and no follow-up — the task is either done correctly in this one response or it failed. This is the opposite shape of [conversational.md](conversational.md).

This axis is orthogonal to output *style* — see `../styles/`. This document covers **what instructional content belongs in the prompt**; **where** it's placed (which tag or header) is style-specific and given per item below.

---

## 1. Output Contract Sentence

State exactly what the output must contain. There are two real patterns, and which one applies depends on whether a schema exists downstream:

- **Schema exists** (Pydantic model, `responseSchema`, tool definition) — point at it rather than re-describing it in prose; restating field names and types duplicates the schema and risks drifting out of sync with it.
- **No schema** — give an inline bracket-style format template in prose instead. This is the more common pattern in production single-shot prompts (e.g. Notion AI's writing templates, Gmail Assistant's reply/action-item generation) — most narrow transform tasks are wired directly into a prompt template with no separate schema layer at all.

```
<!-- Schema exists downstream -->
Return only the fields defined in the output schema. Do not add commentary,
explanation, or fields not listed there.

<!-- No schema — inline template -->
Use this format exactly, replacing the bracketed placeholders and omitting the
brackets themselves:
Summary in [language]: [one-paragraph summary of the input]
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | `<instructions>` — describe expected output tag names/fields, per the "Output Format Control" pattern |
| Google | Belongs in `responseSchema`, not prose — if no schema is set, a `##` header, e.g. `## Output Format` |
| OpenAI | `# Output Format` (H1), as a checklist of required fields |

---

## 2. Null/Not-Applicable Case Sentence

**This is the single most important rule in this category.** Every transform task has an edge case where the expected output doesn't exist — no matching label, no value found, nothing worth summarizing beyond the original. Without an explicit instruction, models default inconsistently: sometimes `null`, sometimes an empty string, sometimes an invented value. Pick one behavior and state it.

```
If no label in the taxonomy applies, return "other" — do not invent a new
label. If a requested field is not present in the input, return null for that
field rather than omitting it or guessing.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | A `<step>` inside `<instructions>`, or its own tag (e.g. `<edge_cases>`) if there are several |
| Google | `## Edge Case Handling` — behavior goes in prose, never in the schema description (Google's no-duplication rule) |
| OpenAI | `## Edge Cases` (H2), or a checklist line inside `# Output Format` |

---

## 3. Subtype-Specific Instruction Shape

Classification, extraction, and summarization each need a slightly different instruction shape even though they're all single-shot transforms:

| Subtype | Instruction shape |
|---|---|
| Classification | State the fixed label set explicitly; the null-case rule (item 2) is mandatory since inputs will fall outside the set |
| Extraction | State which fields are required vs. optional; partial extraction (some fields found, some not) is the normal case, not a failure |
| Summarization | State a length bound *and* a compression trigger (e.g., "if the input is already shorter than the bound, compress to one sentence rather than leaving it unchanged") — see `test/summarize_paragraph_prompt.py` in this repo for a working example |

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | `<instructions>` steps, one per rule |
| Google | `##` header per rule group (e.g. `## Summary Principles`, `## Length Rules` — matches the pattern in `test/summarize_paragraph_prompt.py`) |
| OpenAI | `##` subsections under `# Instructions` |

---

## 4. Few-Shot Example Selection

Most production single-shot transform prompts skip few-shot entirely and rely on the format template (item 1) alone — don't add few-shot as a default. Add it only when the template leaves a real boundary case ambiguous (e.g., a label set with two easily-confused categories). Unlike conversational few-shot (which covers tone variety), transform few-shot should cover **label/field boundaries**: the case right at the edge of two categories, the case with no valid output (item 2), and the canonical case. Three examples that are all clearly-correct instances of the same label teach the model nothing about where the boundary is.

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | `<examples>` with `<example>` blocks |
| Google | `## Example N: [case name]` headers, one per example |
| OpenAI | `# Examples` (H1) with `## Example N` (H2) per example |

---

## 5. Determinism Parameter Note (Reference Only)

Not prompt text — a one-line note alongside the prompt. Classification/extraction tasks benefit from low temperature (deterministic, repeatable output); this belongs in the API call parameters, not the prompt body. Mention it once, don't duplicate it as prompt prose.

---

## Anti-Patterns

- **Explaining the reasoning behind the output** — unless the pipeline consumes the explanation, it's wasted tokens; state the output contract and stop.
- **No null-case rule** — the most common single-shot failure: the model invents a label or fabricates a field value rather than admitting nothing matched.
- **Reusing one instruction shape for classification and extraction** — a rule written for fixed labels ("pick one of the following") breaks extraction, which allows partial results.
- **Schema and prompt drift** — field names in prose that don't match the schema's actual field names.
- **Happy-path-only few-shot** — three examples of clean, unambiguous inputs teach nothing about the boundary case that will actually cause errors in production.

## Checklist

- [ ] Output contract either points at an existing schema or gives an inline bracket-style template — not both
- [ ] Null/not-applicable case has an explicit, single behavior defined
- [ ] Instruction shape matches the subtype (classification / extraction / summarization)
- [ ] Few-shot is added only if the format template leaves a real boundary case ambiguous, not by default
- [ ] Determinism parameter noted separately from prompt text, not duplicated in it
- [ ] Content is placed per the style's actual container (see tables above)
