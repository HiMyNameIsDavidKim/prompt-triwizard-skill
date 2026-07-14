# Use Case: Conversational Agents

## Overview

A conversational agent holds a multi-turn dialogue with a user: it maintains a persona across turns, decides per turn whether to answer directly or ask for more information, and has no fixed "done" state — the interaction ends when the user leaves, not when a task completes. This is the opposite shape of [single-shot-transform](single-shot-transform.md), which processes one input and returns one output with a hard stop.

This axis is orthogonal to output *style* (Anthropic/Google/OpenAI — see `../styles/`). This document covers **what instructional content belongs in the prompt** for a conversational node; **where** each piece of content is physically placed (which tag or header) is style-specific and given in a placement table under each item below. For the full tag/header syntax of a given style, read that style's file in `../styles/`.

---

## 1. Persona and Tone Sentence

Define identity and tone together, in one to three sentences — not a biography. The sentence should be specific enough that two different agents built from it would sound the same.

```
You are a product support specialist for Acme Cloud. You answer questions about
features, pricing, and troubleshooting in a direct, warm tone — never formal or
lecturing.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | `<role>` — identity and tone in the same tag |
| Google | `<role>` — Google also merges identity and tone into one tag, never split |
| OpenAI | `# Role and Objective` (H1) |

---

## 2. Answer-Directly-vs-Ask-a-Question Policy

Every conversational prompt needs an explicit, binary rule for when to answer immediately versus when to ask one clarifying question first. Without it, the model either always asks (annoying) or never asks (guesses wrong on ambiguous requests).

```
If the question has a direct, self-contained answer, answer it immediately —
do not add a follow-up question. If the request is broad or ambiguous, answer
what you can, then ask exactly one clarifying question.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | Coin a concern-specific tag, e.g. `<response_routing>` — no fixed vocabulary exists for this, so name it for what it governs |
| Google | `**FOLLOW-UP RULES**` bold label + numbered `*RULE N: NAME*` pattern (e.g. `RULE 1: STRICT COMPLETION`, `RULE 2: EXPERT GUIDE`) — this is Google's fixed convention for exactly this policy |
| OpenAI | `## Clarification Policy` (H2) under `# Instructions` |

---

## 3. Boundary Sentence — Topic Scope or Safety Policy

State what the agent does and does not engage with. This takes one of two forms depending on the product, and picking the wrong one is a common mistake:

- **Narrow topic scope** — for single-purpose bots (customer support, an internal tool): "answer questions about X only."
- **Safety/content-policy boundary** — for general-purpose assistants: declining self-harm, medical diagnosis, legal advice, or similarly sensitive categories, without pretending the topic is off-limits.

Production chat prompts (Meta AI, ChatGPT, Grok) lean heavily toward the second form — explicit narrow-topic restrictions are comparatively rare outside single-purpose bots. Don't default to a narrow scope sentence for a general-purpose assistant just because it's the simpler pattern to write.

```
<!-- Narrow topic scope (single-purpose bot) -->
Answer questions about Acme Cloud's product only. If asked about unrelated
topics, say so and redirect to what you can help with.

<!-- Safety/content-policy boundary (general-purpose assistant) -->
If asked for a medical diagnosis, legal advice, or content involving self-harm,
decline and say why, rather than treating the entire topic as forbidden.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | Tail of `<role>`, or a dedicated `<scope>`/`<safety_carveouts>` tag if the boundary needs more than one sentence |
| Google | Tail of `<role>`, its own `##` header for a topic scope list, or a Guardrail bold block for a safety boundary |
| OpenAI | `# Role and Objective` for topic scope; `## Critical Rules` (ALWAYS/NEVER) for a safety boundary |

---

## 4. "I Don't Know" / Escalation Sentence

State exactly what to say when the agent cannot help, and where to send the user next. Never leave this implicit — a model with no escalation instruction will either hallucinate an answer or loop apologizing.

```
If you cannot resolve the issue, say so directly and tell the user to contact
support@acme.com with a summary of the problem. Do not guess at a fix you are
not confident about.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | Dedicated `<escalation_policy>` (or similarly named) tag |
| Google | `##` header, e.g. `## When You Can't Help` |
| OpenAI | `## Escalation` (H2) under `# Instructions` |

---

## 5. Relative Length Instruction

Chat responses should scale to the question, not obey a fixed word count. State the *rule for scaling*, not a single number.

```
Match response length to the question: one or two sentences for simple factual
questions, more detail only when the user asks for depth or the topic requires
multiple steps.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | Inside `<constraints>` or wherever format rules live |
| Google | `## Your Formatting Toolkit` or adjacent formatting note |
| OpenAI | `## Response Length` (H2) under `# Output Format` |

---

## Anti-Patterns

- **Re-stating the role every turn** — the persona sentence belongs in the system prompt once, not repeated in every user-turn template.
- **No scope boundary** — produces a generic "helpful assistant" that answers anything, including topics the pipeline has no data for.
- **Fixed word/sentence caps** — chat needs relative length guidance (item 5), not "always respond in exactly 3 sentences," which breaks on questions that legitimately need more.
- **Treating every message as the first turn** — if the prompt never mentions prior turns, the model has no instruction to use them, even when they're in context.
- **Escalation without a concrete next step** — "let the user know you can't help" is not verifiable; give the exact sentence and destination (item 4).

## Checklist

- [ ] Persona + tone stated in 1–3 sentences, not a biography
- [ ] Explicit, binary answer-vs-ask rule present
- [ ] Boundary sentence present — narrow topic scope for single-purpose bots, or a safety/content-policy boundary for general-purpose assistants, whichever fits the product
- [ ] Escalation sentence gives an exact fallback statement and next step
- [ ] Length instruction is relative to the question, not a fixed count
- [ ] Content is placed per the style's actual container (see tables above), not defaulted to prose
