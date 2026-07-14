# Use Case: RAG Grounding

## Overview

A RAG-grounded node answers based on context that is already injected into the prompt — retrieved documents, search results, chunks — in a single response, with no further searching. This is the single-shot counterpart to [deep-research.md](deep-research.md), which searches iteratively across multiple turns before answering. The defining risk here is the same one RAG systems fail on most often: the model answering from its own pretrained (parametric) knowledge instead of the provided context.

This axis is orthogonal to output *style* — see `../styles/`. Placement tables below show which container each sentence goes into per style. Note: how the *data itself* is placed relative to the query (data-first, instruction-last) is a style concern already covered in `../styles/anthropic-claude.md` and `../styles/google-gemini.md` — this document does not repeat that; it covers the grounding *policy*, not context placement mechanics.

---

## 1. Quote-First Sentence

Instruct the model to extract the relevant passages before composing an answer. This forces the model to locate its evidence explicitly rather than answering from a vague impression of the context, and it makes the citation in item 3 verifiable.

```
Before answering, extract the exact sentences from the provided documents that
are relevant to the question. Base your answer only on what you extracted.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | `<instructions>` step, referencing a `<quotes>` container for the extracted text |
| Google | `##` header, e.g. `## Grounding Rules`, or folded into the `<background_information>` / `<instruction>` structure |
| OpenAI | `## Reasoning Steps` (H1 section), as an ordered step, or a dedicated `## Grounding Rules` (H2) |

---

## 2. Insufficient-Context Sentence

**This is the single most important rule in this category.** State exactly what to say when the provided context doesn't contain the answer. Without this sentence, the model fills the gap with parametric knowledge — the most common RAG failure, because a plausible-sounding wrong answer is indistinguishable from a grounded one at a glance.

```
If the provided documents do not contain enough information to answer, say so
directly. Do not answer from general knowledge, even if you know the answer —
only what is in the provided context counts as a valid basis for a response.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | `<constraints>`, marked `CRITICAL:` — this failure mode breaks the task if violated |
| Google | New `##` header, e.g. `## When Information Is Missing` |
| OpenAI | `## Critical Rules` (H2), phrased as a NEVER invariant: "NEVER answer beyond the provided context" |

---

## 3. Citation Requirement Sentence

State that every claim must be traceable to a specific source. The exact *syntax* for how a citation is written (inline tag, footnote marker) follows the chosen style's data-container convention — see `../styles/` for that; this sentence states only that citation is required, not its format.

```
Every factual claim in your answer must be traceable to one of the provided
documents. If a schema field exists for source attribution, populate it for
every claim.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | `<instructions>` output-format block |
| Google | `responseSchema` field description states shape only ("source document id for this claim"); the *requirement* that every claim have one lives in a `##` header, not the schema |
| OpenAI | `# Output Format` (H1) contract checklist: "- [ ] Citation for every claim" |

---

## 4. Conflicting-Source Sentence

State how to resolve it when two retrieved chunks disagree, rather than letting the model silently pick one or blend them into an incoherent answer.

```
If retrieved sources conflict, say so explicitly and note both positions rather
than silently picking one. Prefer the more recent or more authoritative source
only when the input marks that ranking explicitly.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | Dedicated tag, e.g. `<source_conflict_handling>` |
| Google | `##` header, e.g. `## Conflicting Sources` |
| OpenAI | A bullet inside `## Reasoning Steps`, or its own `## Conflicting Sources` (H2) |

---

## 5. Context-Boundary Emphasis Sentence

Restate the core grounding constraint strongly, especially if the prompt is long — recency bias means the last instructions get the most attention weight.

```
Do not use knowledge from outside the provided documents, even to fill in a
detail that seems obvious. If it isn't in the documents, it isn't in your answer.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | `<constraints>`, `CRITICAL:` marker |
| Google | Guardrail bold block |
| OpenAI | `## Final Reminders` (H2) — restated at the bottom per OpenAI's "repeat critical constraints at the end" pattern in `../styles/openai-gpt.md` |

---

## Anti-Patterns

- **Answering from parametric knowledge** — the model knows the answer from pretraining and states it, even though the provided context doesn't support it. Item 2 exists specifically to prevent this.
- **Fabricated citations** — citing a document/section that doesn't actually contain the claim. The quote-first step (item 1) makes this checkable; skipping it makes it likely.
- **Treating a partial match as a full match** — a retrieved chunk that's topically related but doesn't actually answer the question gets used as if it did.
- **Silent conflict resolution** — picking one of two contradictory sources without surfacing the disagreement to the user.
- **Restating context-placement mechanics here** — that's a style concern (data-first ordering); don't duplicate it in this document's grounding-policy content.

## Checklist

- [ ] Quote-first extraction step present before the answer is composed
- [ ] Insufficient-context sentence explicitly forbids answering from outside the provided documents
- [ ] Citation requirement stated (format deferred to the style's data-container convention)
- [ ] Conflicting-source handling is explicit, not left to the model's default behavior
- [ ] Critical grounding constraint is restated at the end for long prompts (recency bias)
- [ ] Content is placed per the style's actual container (see tables above)
