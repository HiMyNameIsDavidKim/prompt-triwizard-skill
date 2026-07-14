# Anti-Patterns in LLM Prompt Engineering

Use this as a self-check after drafting a prompt. Work through every section; style-specific items apply only when you're working in that style.

---

## Common Anti-Patterns (All Styles)

### Structure and Cache

#### Dynamic content in the static prefix
- Putting volatile values in the static prefix breaks the prompt cache — every request becomes a cache miss.
- **Avoid:** Using dates, user names, session IDs, or run-varying values in the early part of the system prompt.
- **Instead:** Keep the static prefix truly static. Move volatile values to the end of the system prompt or into the user turn.

#### Unstructured prose blocks
- Long paragraphs blend multiple rules together, causing the model to lose track of individual constraints.
- **Avoid:** Writing rules as continuous prose without visual structure.
- **Instead:** Use headers, bullets, tables, and delimiters to make boundaries explicit.

---

### Content and Length

#### Backstory padding
- Generic role descriptions restate model defaults and waste tokens.
- **Avoid:** Openers like "As an AI assistant committed to being helpful, harmless, and honest…" — anything that would apply to any LLM prompt.
- **Instead:** One to three sentences that define the specific role and task.

#### Dumping all context upfront
- Loading every document, reference, and example into the system prompt increases cost and dilutes focus.
- **Avoid:** Adding documents or references to the system prompt "just in case" they're needed.
- **Instead:** Retrieve relevant context at decision time via tool calls or retrieval. Keep the system prompt lean.

#### Repeating tool descriptions
- Describing tool capabilities already defined in the tools field / function spec adds noise and can contradict the schema.
- **Avoid:** Restating what a tool does when it's already defined in the function spec.
- **Instead:** Only describe behavior not captured in the schema (e.g., *when* to call the tool, what to do with the result).

#### Anticipating unobserved failures
- Hypothetical rules add noise and may conflict with rules you actually need.
- **Avoid:** Adding rules to prevent failure modes you've never seen in practice.
- **Instead:** Respond to observed failures only.

---

### Rule Quality

#### Unverifiable constraints
- Rules with no binary pass/fail cannot be tested and are inconsistently followed.
- **Avoid:** Constraints like "Respond in a professional and friendly tone" — there is no test that confirms this was followed.
- **Instead:** Write rules that produce a binary pass/fail: "Keep responses under 150 words." "Do not use bullet points in the first response."

#### Constraint overload
- Beyond ~10 rules, constraints begin to conflict and the model satisfies some at the expense of others.
- **Avoid:** Including more than ~10 distinct rules in a single prompt.
- **Instead:** Prioritize. State must-have constraints; drop nice-to-haves. Fewer rules followed reliably beats many rules followed inconsistently.

#### Rules without rationale
- Arbitrary-seeming constraints get deprioritized by the model.
- **Avoid:** Non-obvious constraints with no explanation, e.g. "Do not use numbered lists" with no context.
- **Instead:** Include a brief reason when the constraint is non-obvious: "Do not use numbered lists — the output is injected into markdown that already numbers items."

#### One-directional constraints
- Telling the model what to use without saying what to avoid leaves the rule incomplete.
- **Avoid:** Constraints like "Only use the internal search tool" — this does not tell the model what to avoid.
- **Instead:** Make constraints bidirectional when needed: "Use the internal search tool for all factual claims. Do not answer from memory for questions about product specifications."

---

### Examples

#### Single-type few-shot examples
- The model overfits to the example pattern and fails on edge cases.
- **Avoid:** Providing only happy-path examples, e.g. three examples of the canonical case with no variation.
- **Instead:** Include 3–5 examples that cover: the canonical case, an edge case, and at least one that's close to a boundary the model might get wrong.

#### Stale examples
- Examples that contradict current instructions silently override them.
- **Avoid:** Leaving examples in place after updating instructions without reviewing them.
- **Instead:** Review examples whenever instructions change. Remove examples that no longer match the desired behavior.

---

### Agency and Flow

#### Procedural chains that kill autonomy
- Rigid step-by-step instructions make the prompt fragile when steps need to be skipped or reordered.
- **Avoid:** Instructions like "Step 1: Read the input. Step 2: Identify the topic. Step 3: Check the database…" that reduce the model to a script-follower.
- **Instead:** Give principles and outcomes. Let the model decide the sequence: "Identify the topic, check the database for relevant records, then draft a response. Prioritize accuracy over completeness."

#### No failure handling
- Without a failure policy, the model guesses or hallucinates when input is malformed, a tool call fails, or the task is impossible.
- **Avoid:** Prompts that only describe what to do when things go well.
- **Instead:** Include one explicit failure policy: "If you cannot complete the task with the available information, return a structured error object with reason and missing_fields instead of guessing."

#### Hallucination-prone techniques in production
- Tree-of-Thought and Graph-of-Thought have poorly defined failure modes and can amplify hallucination.
- **Avoid:** Using Tree-of-Thought or Graph-of-Thought in production pipelines.
- **Instead:** Use CoT + self-consistency for high-accuracy tasks. Stick to techniques with predictable failure modes.

---

## Anthropic-Style Specific Anti-Patterns

#### Implicit structure without XML tags
- Without container tags, the model relies on its reading of prose structure to find section boundaries — this is fragile.
- **Avoid:** Writing a system prompt with multiple logical sections but no tags to delimit them: "First, your role is X. Then, your constraints are Y. When given examples, Z."
- **Instead:** Always use container tags to make section boundaries explicit (`<role>`, `<instructions>`, etc.). The model's attention is guided by tags, not by paragraph breaks.

#### Excessive tag nesting
- Deep nesting creates parsing ambiguity and attention overhead.
- **Avoid:** Tag structures like `<outer><mid><inner><detail>` that stack more than a couple of levels deep.
- **Instead:** Keep nesting to 2 levels in typical cases — container tag + one layer of sub-structure (headers, bullets, or one narrower sub-concern tag). 3–4 levels is the outer limit before parsing clarity degrades.

#### Using `<thinking>` as decoration
- `<thinking>` in prompt instructions is misused — it is a model output container, not an instruction tag.
- **Avoid:** Adding `<thinking>` tags to prompt instructions.
- **Instead:** Use named container tags for instructions (`<instructions>`, `<guidelines>`, etc.). Reserve `<thinking>` for model output (CoT scratch space).

---

## Google-Style Specific Anti-Patterns

#### Blanket negation without specification
- Overly broad prohibitions are not actionable and produce unpredictable behavior at edge cases.
- **Avoid:** Constraints like "Do not produce harmful content" or "Never be inappropriate" with no concrete definition.
- **Instead:** Specify what is prohibited and what the model should do instead: "Do not generate medical diagnoses. If a user asks for a diagnosis, explain that you cannot provide one and suggest consulting a licensed physician."

#### Overriding temperature for reasoning control (legacy pattern)
- Changing temperature or top_k / top_p on Gemini 3+ degrades output quality — these are no longer the right levers for reasoning depth.
- **Avoid:** Using `temperature=0` or `top_k` / `top_p` tweaks to control reasoning depth on Gemini 3+.
- **Instead:** Use `thinking_level` to control reasoning depth. Temperature 1.0 is the calibrated default for Gemini 3 models.

#### Duplicating the response schema in prose
- Describing the output structure in both prompt text and `responseSchema` creates redundancy and can cause conflicts.
- **Avoid:** Writing a prose description of the output format when `responseSchema` is already set.
- **Instead:** Use one or the other. If `responseSchema` is set, the model enforces it automatically.

#### Instruction placement before large data blocks
- Placing the instruction at the top with a large document below increases the distance between the instruction and relevant context.
- **Avoid:** Putting the task instruction first, then a large document below it.
- **Instead:** Place the document first, then the instruction at the end: "Based on the entire document above, extract…"

---

## OpenAI-Style Specific Anti-Patterns

#### ALWAYS / NEVER overuse
- When everything is emphasized, nothing is — the model cannot distinguish hard invariants from preferences.
- **Avoid:** Using `ALWAYS` or `NEVER` for preferences rather than hard invariants.
- **Instead:** Reserve `ALWAYS` / `NEVER` for absolute invariants: safety boundaries, format contracts, legal constraints. Use plain language for preferences.

#### Procedural chains masquerading as instructions
- An ordered step list that covers every sub-task prevents the model from adapting when the situation changes.
- **Avoid:** Writing agent instructions as a comprehensive ordered step list.
- **Instead:** State the objective and key constraints. Let the model plan. Only enumerate steps when the sequence is a hard requirement (e.g., authentication before action).

#### Verbosity miscalibration
- A universally high verbosity setting produces unnecessarily long responses; not exposing it prevents callers from adjusting.
- **Avoid:** Setting `verbosity: high` universally, or hardcoding verbosity with no way for callers to override.
- **Instead:** Expose verbosity as a dial the caller can control. Default to the right level for the typical case; let the caller override.

#### Missing output contract
- Without a defined output format, the caller must parse free-form text — brittle and error-prone.
- **Avoid:** Instructions that describe what to do but not what the output must contain.
- **Instead:** Define the output format explicitly: JSON schema, required fields, or a checklist of must-have items. Make it a contract.

---

## Quick Self-Check

Before marking a prompt complete, confirm:

- [ ] No rules added for failure modes I haven't observed
- [ ] All rules are verifiable (binary or measurable)
- [ ] Volatile values are not in the static system prompt prefix
- [ ] Few-shot examples cover edge cases, not just the happy path
- [ ] No implicit section structure without tags (Anthropic style)
- [ ] No blanket negation without a concrete alternative (Google style)
- [ ] No ALWAYS / NEVER used for preferences (OpenAI style)
- [ ] Tool descriptions not duplicated in the prompt
- [ ] Failure policy is explicitly stated
