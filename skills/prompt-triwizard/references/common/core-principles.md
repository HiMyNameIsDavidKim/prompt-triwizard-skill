# Core Principles of High-Quality LLM Prompts

These principles apply regardless of which style format (Anthropic / Google / OpenAI) you use.
Quality is orthogonal to format: a prompt can be beautifully structured and still be vague, overloaded, or brittle.

---

## 1. Right Altitude

A prompt fails in two opposite directions:

| Too low | Too high |
|---------|----------|
| Overspecifies steps → brittle when context varies | Too vague → wildly inconsistent outputs |
| Locks the model into a rigid sequence | Forces the model to guess what you want |

**The target**: effective specificity — strong heuristics that guide without handcuffing.

Rules for calibrating altitude:
- State the *outcome* first, then constraints. Constraints prune the space; they don't define the goal.
- If you find yourself writing more than three sequential steps, check whether you're describing procedure instead of principle.
- If the prompt relies on the model "figuring out" context you haven't provided, lower the altitude.

---

## 2. Minimal-but-Sufficient

> The smallest set of high-signal tokens that maximizes the probability of the desired output.

"Minimal" does not mean "short." A three-sentence prompt is minimal if those sentences do load-bearing work. A 500-token prompt is bloated if half of it restates the obvious or hedges against impossible edge cases.

**Load-bearing token test**: remove the sentence. Does the output degrade? If not, remove it.

Common sources of dead weight:
- Background stories ("As a helpful AI assistant that cares about users…")
- Hedge stacks ("Please try to, if possible, attempt to…")
- Rules that restate model defaults ("Be accurate and do not make things up")
- Duplicate coverage already in the tool schema, agent description, or system context

**Corollary — don't add rules for unobserved failures.** If you haven't seen the failure mode, the rule costs tokens and attention with no payoff.

---

## 3. Literalism

Modern frontier models follow explicit instructions very precisely. This is an asset, not a quirk.

Implications:
- Write what you *mean*, not what *sounds polite*. "Summarize in three bullet points" beats "Please try to condense the key ideas."
- Avoid instructions that depend on shared intuition ("be professional," "respond naturally"). Define the observable behavior instead.
- Every rule you write will be applied in situations you didn't imagine. Make sure the rule is correct at its extremes, not just in the center case.
- Provide an explicit escape hatch for edge cases that shouldn't follow the rule: "Unless the user explicitly asks for more, limit responses to 200 words."

**What literalism means for revision**: a single precise sentence often fixes what pages of vague guidance cannot. Identify the *exact* behavior that's wrong and write a rule that directly constrains it.

---

## 4. Attention Budget and Progressive Disclosure

Context windows are not free. As context grows, recall fidelity drops — models begin to "forget" instructions buried in the middle of long prompts. This is called context rot.

**Attention budget rules:**
- Instructions in the first and last positions are recalled most reliably. Put hard constraints at the top; put reminders at the bottom.
- Do not front-load every possible context the model might need. Load context on demand (tool calls, retrieval) rather than pre-stuffing the system prompt.
- When a rule or section is no longer active (e.g., a task-specific block for a completed subtask), remove it rather than letting it accumulate.

**Progressive disclosure** — structure information so only what's needed for the current step is salient:
- Use retrieval or tool calls to surface relevant documents at decision time.
- Keep the system prompt to policy and persona; keep data in the user turn or tool results.
- Prefer structured output schemas over lengthy prose instructions — schemas constrain output format without consuming instruction budget.

---

## 5. Technique Selection Matrix

Choose techniques based on the task, not by default. Combining techniques multiplies cost; apply only what the task requires.

| Task type | Recommended technique | Avoid |
|-----------|----------------------|-------|
| Simple classification / extraction | Zero-shot + explicit output schema | Unnecessary CoT |
| Precise structure / format | Few-shot (3–5 diverse examples) + schema | Single example (brittle) |
| Multi-step reasoning / math | Chain-of-Thought (reasoning before answer, temp=0) | Putting the answer first |
| High-stakes single answer | Self-consistency (multiple runs at higher temp, majority vote) | Real-time / low-cost contexts |
| Background knowledge activation | Step-back prompting (general principle → specific case) | Simple factual queries |
| Tone / persona control | Role definition + style examples | Leaving tone unspecified |
| External data / tool use | ReAct (reason + act loop) + bounded output length | Open-ended token budgets |
| Structured output | Output schema / JSON mode | Describing format in prose alone |

**On reasoning models (o-series, thinking-enabled models):** do not add explicit CoT instructions — these models have built-in reasoning. Adding "think step by step" may conflict with or duplicate internal behavior.

**Exclude from production prompts:** Tree-of-Thought and Graph-of-Thought. These techniques introduce non-determinism and unclear boundaries; their production failure modes are poorly understood. Use CoT + self-consistency instead.

---

## Self-Check Before Finalizing

- [ ] Every instruction is verifiable (yes/no or measurable), not subjective.
- [ ] No rule exists for a failure mode I haven't observed.
- [ ] The most important constraints are first (and repeated at the end if the prompt is long).
- [ ] Dynamic / volatile values are at the end of the system prompt or in the user turn (not in the static prefix).
- [ ] Few-shot examples are diverse and cover edge cases, not just the happy path.
- [ ] The technique matches the task (see matrix above).
- [ ] I could remove at least one sentence and the prompt would still work.
