# Use Case: Agentic Tool-Use (ReAct-Style)

## Overview

An agentic node calls tools, reflects on results, and loops — reasoning and acting repeatedly until the task is resolved or a stop condition is hit. This document covers the instructional sentences that belong in such a prompt. It does **not** cover how to architect the surrounding system: subagent orchestration code, retry/backoff logic, or state-file formats are pipeline-engineering decisions, out of scope for a prompt-writing skill. Where a pipeline concern also has a corresponding prompt sentence (e.g., instructing the model to record its own progress), that sentence is covered — the system design around it is not.

This axis is orthogonal to output *style* — see `../styles/`. Placement tables below show which container each sentence goes into per style.

---

## 1. Persistence Sentence

State explicitly that the model should keep working until the request is resolved, not stop after one tool call or when uncertain. Without this sentence, models under-call tools and return partial answers prematurely.

```
Continue working until the user's request is completely resolved before ending
your turn. Do not stop after a single tool call — use each result to inform the
next step.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | Coin a tag for this concern, e.g. `<task_completion>` — no fixed vocabulary exists, name it for what it governs |
| Google | A step inside the `<workflow>` extension block |
| OpenAI | `## Persistence Rule` (H2) — this exact pattern is documented in `../styles/openai-gpt.md` |

---

## 2. Plan-Before-Acting Sentence

State what must be judged before the first tool call: what information is missing, which tool would retrieve it. This is a judgment instruction, not a fixed step sequence — don't turn it into a rigid numbered procedure (see anti-patterns).

```
Before calling a tool, identify what information you're missing and which tool
would retrieve it. Don't call a tool "just in case" — call it because a specific
gap in your current knowledge requires it.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | `<workflow>` — "Assess" step |
| Google | `<workflow>` — "Assess" step |
| OpenAI | `## Planning Before Tool Calls` (H2) |

---

## 3. Tool Selection Sentence

State *when* to use a tool and when not to — this is behavioral guidance, not a restatement of what the tool does (that's already in the tool schema/function spec; repeating it here creates duplication that can drift out of sync).

```
Use search_code before calling unfamiliar library functions to verify method
signatures. Do not use it for conceptual questions, and do not call it if you
already have the exact file path.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | A concern-specific tag per tool, e.g. `<search_code_usage>` |
| Google | `## Tool Usage` (Markdown header, not a backtick tag — Google reserves tags for role/context/workflow containers) |
| OpenAI | `## Tool Usage` (H2) with `### tool_name` (H3) per tool |

---

## 4. Reflect-After-Result Sentence

State that the model must evaluate whether a tool result answers the question before deciding the next action — otherwise it chains calls blindly.

```
After each tool call, check whether the result answers the open question. If
it does, proceed to respond. If it raises a new question, plan the next call;
don't call another tool just to double-check a result you already trust.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | `<workflow>` — a reflection step, or its own `<reflection>` tag if the rule is detailed |
| Google | `<workflow>` — reflection step |
| OpenAI | `## After Each Tool Call` (H2) |

---

## 5. Stop Condition Sentence

State a verifiable, binary condition for when the task is done. This is the rule that prevents infinite tool-call loops — vague conditions ("stop when you're confident") are the most common cause of runaway agents.

```
Stop and return your response when: you have the information needed to answer
completely, or you have made 3 attempts at the same sub-question without new
information — in the second case, report what's missing rather than looping.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | Dedicated `<stopping_conditions>` tag |
| Google | Final step of `<workflow>`, or its own `##` header, e.g. `## Completion Criteria` |
| OpenAI | `## When to Stop` (H2) |

---

## 6. Confirmation-Before-Risky-Action Sentence

State which categories of action require explicit user confirmation before executing (irreversible, destructive, externally visible) — and that everything else proceeds autonomously. Bidirectional: say what needs confirmation *and* what doesn't, or the model over-asks for everything.

```
Ask for explicit confirmation before any action that is destructive or hard to
reverse (deleting data, force-pushing, sending messages to others). Proceed
autonomously on local, reversible actions without asking.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | A safety-carveout-style tag, e.g. `<confirmation_policy>` |
| Google | Guardrail bold block, or a dedicated `##` header, e.g. `## Safety & Confirmation` |
| OpenAI | `## Critical Rules` (H2), phrased with ALWAYS/NEVER (reserved for true invariants) |

---

## 7. Progress-Recording Sentence (Lightweight)

If the pipeline gives the model a way to record progress (a scratch file, a todo tool), the prompt can instruct it to use that mechanism. This is a sentence about *when to call the tool*, not a specification of the state file's format or a design for how the surrounding system persists it — that's a pipeline decision outside this skill's scope.

```
For tasks with more than a few steps, record progress using the todo tool as
you go, updating status immediately after finishing each step.
```

**Placement by style**

| Style | Container |
|---|---|
| Anthropic | `<workflow>` step, or its own tag if it needs elaboration |
| Google | `<workflow>` step |
| OpenAI | `## State Tracking` (H2) — not yet documented as a fixed OpenAI convention; follow the existing H2-per-concern pattern |

---

## Anti-Patterns

- **Turning "plan before acting" into a rigid numbered procedure** — "Step 1: examine request. Step 2: identify tools. Step 3: execute." reduces the model to a script-follower and breaks when steps need to be skipped or reordered. State the judgment, not the sequence.
- **Vague stop conditions** — "stop when you're confident" is not verifiable and is the direct cause of infinite tool-call loops.
- **Over-confirmation** — requiring confirmation for every action (including reversible, local ones) kills autonomy and defeats the point of an agentic node.
- **Duplicating tool descriptions in the prompt** — if the tool schema already states what a tool does, the prompt sentence should cover only *when* to use it, not restate its function.
- **No persistence sentence** — the model stops after the first tool call and returns a partial answer, treating a single result as sufficient.

## Checklist

- [ ] Persistence sentence present — explicit "don't stop early" instruction
- [ ] Plan-before-acting is a judgment rule, not a fixed step sequence
- [ ] Tool selection sentences state *when*, not *what* (no duplication of tool schema)
- [ ] Reflection instruction present — result is evaluated before the next action
- [ ] Stop condition is binary and verifiable, not a vague confidence threshold
- [ ] Confirmation requirement is bidirectional (what needs it, what doesn't)
- [ ] Any progress-recording instruction is a "when to use this tool" sentence, not a state-system design
- [ ] Content is placed per the style's actual container (see tables above)
