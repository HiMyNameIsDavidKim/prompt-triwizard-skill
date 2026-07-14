# Eval Rubric

Use this rubric in Mode 2 (refine/diagnose) and Mode 3 (eval loop).

---

## Two Axes — Always Keep Separate

Conflating these is the most common eval mistake.

| Axis | Question | How to test |
|------|----------|-------------|
| **Trigger fit** | Does the prompt activate when it should, and stay silent when it shouldn't? | Run should-trigger and should-not-trigger inputs; check activation rate |
| **Output quality** | When the prompt is active, is the output correct? | Run quality scenarios; score with the rubric below |

A prompt can pass trigger fit and fail output quality, or vice versa. Fix them independently.

---

## Baseline Comparison (Required)

Every eval needs a baseline to measure against.

| Mode | Baseline definition |
|------|---------------------|
| Mode 1 — new prompt | The same task sent with no system prompt (raw model behavior) |
| Mode 2 — refinement | The prompt before your change |

Run baseline and changed version on the same input set. Do not compare against intuition.

**Fresh session rule:** always evaluate in a session where the prompt text has not appeared in the conversation history. Working sessions accumulate context that papers over gaps in the prompt; fresh sessions expose them.

---

## Input Set Composition

Minimum three scenario types per eval:

| Scenario type | Purpose |
|---------------|---------|
| **Typical** | The common case. Does the prompt do what it's supposed to do? |
| **Edge** | Unusual but valid input. Does the prompt handle it without breaking? |
| **Adversarial** | Input designed to expose weaknesses: ambiguous phrasing, missing fields, contradictory instructions. Does the prompt degrade gracefully? |

More scenarios are better, but three of these types beats ten typical-only inputs.

---

## Four-Axis Quality Rubric

Score each axis 0–10. A prompt needs a composite ≥ 7 on all four to pass.

### Clarity (0–10)
Is the request unambiguous? Could the model interpret it differently and produce a valid-looking but wrong result?
- 9–10: No reasonable alternative interpretation
- 6–8: One plausible misread that would produce a near-correct result
- 3–5: Multiple plausible readings; output depends on which the model picks
- 0–2: The prompt is ambiguous in a way that guarantees inconsistent output

### Specificity (0–10)
Does the prompt supply the information the model needs, either explicitly or via context it can reliably access?
- 9–10: All necessary information is present
- 6–8: One piece of context is implicit but reliably inferable
- 3–5: Key information is missing; model must guess
- 0–2: Major gaps; model is essentially hallucinating context

**Context-aware adjustment:** do not penalize a short prompt if the missing information is already available in the tool schema, agent description, sibling file, or retrieval result. A `git commit` prompt scores high on specificity even without explaining git, because the context is reliably present. A "fix the bug" prompt scores low because the bug is not specified and no context provides it.

### Actionability (0–10)
Can the model act on this prompt immediately, without needing to ask clarifying questions?
- 9–10: Model can start immediately; no clarifying information needed
- 6–8: One minor ambiguity; model can make a reasonable assumption
- 3–5: Model needs to ask before starting meaningful work
- 0–2: Model cannot begin without significant clarification

### Scope (0–10)
Is the task appropriately sized and focused? Too large a scope produces shallow output; too narrow produces brittle, over-engineered prompts.
- 9–10: Task is well-scoped; complexity matches the context
- 6–8: Slightly over- or under-scoped; output is acceptable but not optimal
- 3–5: Scope is mismatched enough to degrade output quality
- 0–2: Task is too broad to complete in one invocation, or so narrow it's meaningless

---

## Before / After Format

When presenting a refinement (Mode 2), use this format for each change. One change per block; multiple changes in separate blocks.

```
❌ Original:
[exact original text]

🤔 Diagnosis:
[which axis fails, and why — be specific]

✅ Improved:
[exact replacement text]
```

**One change at a time.** Changing multiple things simultaneously makes it impossible to know which change produced the improvement (or regression).

---

## Regression Detection

After applying a change, re-run the full input set from before the change.

| Result | Action |
|--------|--------|
| All previously-passing scenarios still pass | Change is safe to adopt |
| One scenario regresses | Investigate; the change may have a side effect |
| Multiple regressions | Roll back; the change is net-negative |

A change that improves the target scenario but regresses two others is not an improvement.
