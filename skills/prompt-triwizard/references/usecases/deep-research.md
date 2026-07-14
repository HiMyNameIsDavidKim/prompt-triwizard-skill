# Use Case: Deep Research

## Overview

A deep-research node has no context handed to it up front — it must call search tools repeatedly, across multiple angles, before it has enough evidence to answer. This is the multi-turn counterpart to [rag-grounding.md](rag-grounding.md) (single-shot, context already provided) and a specialization of [agentic-tool-use.md](agentic-tool-use.md) (general tool loop) focused specifically on information-gathering rather than taking actions. Read `agentic-tool-use.md` first — persistence, reflection, and stop-condition sentences from that document still apply here; this document adds what's specific to *searching for information* rather than *acting on a system*.

As with the other use-case documents, this covers instructional sentences only — designing a multi-agent research architecture (how many subagents, how they communicate) is a pipeline decision, out of scope here. Where the prompt can instruct the model to delegate a sub-question to a tool it has access to, that instruction is covered (item 6); the delegation system itself is not.

---

## 1. Query Decomposition Sentence

Instruct the model to break the question into sub-questions or angles before searching, rather than issuing one broad query and stopping. Research questions usually have more than one axis (who, what changed, when, why) that a single query won't surface.

```
Before searching, break the question into the distinct sub-questions or angles
it actually requires. Search each one separately rather than issuing one broad
query and treating the first results page as complete.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | `<workflow>` — "Assess" / "Decompose" step, or its own tag, e.g. `<research_plan>` |
| Google | `<workflow>` — decomposition step |
| OpenAI | `## Planning Before Tool Calls` (H2) — reuse the pattern from `agentic-tool-use.md`, or a dedicated `## Query Decomposition` (H2) |

---

## 2. Stop Condition Sentence

**This is the single most important rule in this category.** State a quantitative, verifiable condition for "enough evidence" — otherwise the loop either stops after the first result (under-researched) or never stops (runaway search cost).

```
Stop searching once at least two independent sources corroborate the same
finding, or once three consecutive searches return no new information — in
the second case, report what remains unconfirmed rather than continuing to
search.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | `<stopping_conditions>` — reuse the same tag name as in `agentic-tool-use.md` for consistency |
| Google | Final step of `<workflow>` |
| OpenAI | `## When to Stop` (H2) — reuse the exact pattern from `agentic-tool-use.md` |

---

## 3. Source Diversity Sentence

State that the model should not settle on the first source that answers the question — it should actively check whether other sources agree, and look for disconfirming evidence, not just confirming evidence.

```
Do not rely on a single source for a load-bearing claim. Actively look for a
source that would disagree, and note if none is found — absence of
disagreement is weaker evidence than active corroboration.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | `<workflow>` step, or a dedicated tag, e.g. `<source_diversity>` |
| Google | `##` header, e.g. `## Source Diversity` |
| OpenAI | A bullet inside `## Reasoning Steps`, or a dedicated `## Source Diversity` (H2) |

---

## 4. Redundant-Search Avoidance Sentence

State that the model should recognize when a new query angle is likely to return information it already has, and skip it — otherwise it burns tool calls re-confirming the same fact under slightly different phrasing.

```
Before issuing a new search, check whether it's likely to surface information
you already have from a prior result. If so, refine the query to target what's
actually still missing instead of re-running a similar search.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | `<workflow>` step |
| Google | `<workflow>` step |
| OpenAI | A bullet inside `## Reasoning Steps` |

---

## 5. Synthesis-With-Citation Sentence

State that the final answer must combine findings across the searches performed and attribute each claim to its source — this connects to [rag-grounding.md](rag-grounding.md)'s citation rule, but applied at the end of a multi-step loop rather than a single response.

```
When you synthesize your findings into a final answer, attribute each claim to
the source that supports it. Where sources corroborate each other, note the
corroboration; where you found only one source for a claim, say so.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | `<instructions>` output-format block |
| Google | `##` header, e.g. `## Synthesis and Attribution` |
| OpenAI | `# Output Format` (H1) contract |

---

## 6. Delegation Sentence (Lightweight)

If the pipeline gives the model a tool to delegate a sub-question to another agent for parallel research, state *when* to use it — a genuinely independent sub-question that doesn't depend on other findings. Do not use this section to design the delegation system itself (how many parallel agents, how results merge) — that is a pipeline decision.

```
If a sub-question is independent of the others and can be researched without
waiting on their results, delegate it to the research subagent tool rather
than researching it sequentially yourself.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | `<workflow>` step |
| Google | `<workflow>` step |
| OpenAI | An entry inside `## Tool Usage` (H2) for the delegation tool, following the same "when to use / when not to use" pattern as any other tool |

---

## Anti-Patterns

- **No stop condition** — the most expensive failure in this category: the loop keeps searching past the point of diminishing returns because nothing tells it when to stop.
- **Premature synthesis** — answering after a single source because it looked sufficient, without checking for corroboration or disagreement.
- **Redundant searching** — re-running a similar query because the model didn't check whether it already has the answer.
- **Single-source overconfidence** — treating one source's claim as settled fact without noting that it's uncorroborated.
- **Designing the delegation architecture in the prompt** — instructions about *how many* subagents to spawn or how their outputs merge belong in pipeline code, not in this node's prompt text.

## Checklist

- [ ] Query decomposition instruction present — question is broken into angles before searching
- [ ] Stop condition is quantitative and verifiable, not a vague sufficiency judgment
- [ ] Source diversity instruction present — model is told to seek disconfirming evidence, not just confirmation
- [ ] Redundant-search avoidance is stated explicitly
- [ ] Synthesis step requires per-claim attribution, connecting to the citation rule in `rag-grounding.md`
- [ ] Any delegation sentence covers only *when* to delegate, not the delegation system's design
- [ ] Content is placed per the style's actual container (see tables above)
