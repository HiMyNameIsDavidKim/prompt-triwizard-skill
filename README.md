<div align="center">

# Prompt Triwizard

<p align="center">
  <img src="assets/banner.png" alt="Prompt Triwizard" width="100%">
</p>

### LLM prompt engineering for agent pipelines: write, refine, and evaluate in Anthropic, Google, or OpenAI style.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/HiMyNameIsDavidKim/prompt-triwizard-skill?style=flat-square)](https://github.com/HiMyNameIsDavidKim/prompt-triwizard-skill/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/HiMyNameIsDavidKim/prompt-triwizard-skill?style=flat-square)](https://github.com/HiMyNameIsDavidKim/prompt-triwizard-skill/network/members)

**Anthropic · Google · OpenAI — 3 styles prompt engineering skill**

[Installation](#installation) · [Skill Anatomy](#skill-anatomy) · [Usage Examples](#usage-examples) · [Style Comparison](#style-comparison)

</div>

---

> **Community project** — Not affiliated with Anthropic, Google, or OpenAI.

## The agent built the whole pipeline — but humans still write the prompts?

When coding agents (Claude Code, etc.) build LLM pipelines, they write the prompts for each node themselves. Those prompts tend to be vague, over-specified, or formatted incorrectly for the target model. The result: pipelines that work structurally but produce inconsistent or poor-quality outputs.

Prompt Triwizard applies validated prompt engineering principles to fix that — then formats the output in the lab-specific style of your choice.

- **Create** — write a new system + user prompt from scratch
- **Refine** — diagnose and improve an existing prompt with before/after diffs, or carry it into another style (re-expressing its intent in the target philosophy, not just swapping markers)
- **Eval** — measure whether a change actually improved things (4-axis rubric, regression check)

---

## Installation

### Claude Code (recommended)

```bash
/plugin marketplace add HiMyNameIsDavidKim/prompt-triwizard-skill
/plugin install prompt-triwizard@prompt-triwizard
```

### Codex, Cursor, Gemini CLI, and other Agent Skills hosts

```bash
npx skills add HiMyNameIsDavidKim/prompt-triwizard-skill
```

### Manual copy

Copy the `skills/prompt-triwizard/` directory into your project's `.claude/skills/` folder:

```bash
cp -r skills/prompt-triwizard/ /path/to/your/project/.claude/skills/
```

### Compatible platforms

Claude Code · Cursor · Codex CLI · Gemini CLI · Windsurf · Cline · Continue · Any [Agent Skills](https://agentskills.io)-compatible host

---

## Skill anatomy

```
skills/prompt-triwizard/
├── SKILL.md                    ← Skill definition
└── references/
    ├── common/                 ← Style-agnostic quality backbone
    │   ├── core-principles.md
    │   ├── anti-patterns.md
    │   └── eval-rubric.md
    ├── styles/                 ← Primary axis — style guide per lab
    │   ├── anthropic-claude.md
    │   ├── google-gemini.md
    │   └── openai-gpt.md
    └── usecases/                ← Secondary axis — additional content by agent/task purpose
        ├── conversational.md
        ├── single-shot-transform.md
        ├── agentic-tool-use.md
        ├── rag-grounding.md
        └── deep-research.md
```

---

## How it works

1. **The skill reads context first** — sibling files, schemas, existing prompts in your project
2. **Chooses a style and language** — Anthropic, Google, or OpenAI (defaults to Anthropic); detected language or English (defaults to detected language)
3. **Identifies the use case** — conversational, single-shot transform, agentic tool-use, RAG grounding, or deep research — which determines what additional instructional content the prompt needs
4. **Tell the skill what you need** — Create (new prompt), Refine (improve existing), or Eval (measure quality)
5. **Applies validated principles** — right altitude, minimal-but-sufficient, literalism, attention budget

---

## Usage Examples

### Example 1 — Create (Anthropic style)

**Before:** No prompt exists. You have a summarization agent node.

**Request:** "Write a system prompt for this summarization node."

**After (Anthropic style):**
```xml
<role>
You are a document summarizer. You condense long documents into clear,
accurate summaries that preserve the key facts and remove filler.
</role>

<instructions>
  <step>Read the full document before summarizing.</step>
  <step>Identify the 3–5 most important points.</step>
  <step>Write a summary of 150 words or fewer.</step>
  <step>Do not add information not present in the document.</step>
</instructions>
```

---

### Example 2 — Refine (Google style)

**Before:**
```
You are a helpful assistant. Answer user questions about our product.
```

**After:**
```
❌ Original:
"You are a helpful assistant. Answer user questions about our product."

🤔 Diagnosis:
Clarity 2/10 — "helpful assistant" restates model defaults. No RULE N routing,
no response structure, no thinking_level. Scope is unbounded.

✅ Improved:
`<system_instructions>`
`<role>`
You are a product support specialist. You answer questions about features,
pricing, and troubleshooting — accurately and concisely.
`</role>`

**FOLLOW-UP RULES**
*RULE 1: STRICT COMPLETION* — If the question has a direct answer (feature
explanation, steps, pricing), respond immediately without follow-up questions.

*RULE 2: EXPERT GUIDE* — If the question is ambiguous or broad, answer what
you can, then ask one clarifying question to guide the conversation forward.
`</system_instructions>`
```

---

### Example 3 — Eval (OpenAI style)

**Before:**
```
# Role and Objective
You are a customer support agent. Be helpful and answer questions.

# Instructions
- Be polite
- Answer questions
- Help users
```

**Eval:**
```
Clarity: 7/10 — Role is stated but "be helpful" has no measurable definition.
Specificity: 3/10 — No domain, no scope, no output format defined.
Actionability: 4/10 — Model cannot act without knowing what questions to answer or what "help" means.
Scope: 8/10 — Appropriately sized for a single agent node.

Verdict: Fails Specificity and Actionability. Refine before deploying.
Regression: Baseline = raw model (new prompt). Re-run after refinement.
```

**After:**
```
# Role and Objective
You are a customer support agent for [Product Name]. You resolve billing,
account access, and product usage questions.

# Instructions
- Identify the issue type (billing / access / usage) before responding.
- Limit responses to 3 sentences unless the user asks for more detail.
- If you cannot resolve the issue, escalate with a summary of the problem.
- Do not speculate about features not in the product documentation.
```

---

## Style Comparison

| | Anthropic | Google | OpenAI |
|--|-----------|--------|--------|
| **Structure** | Many independent backtick-XML tags, no single wrapper | Single `<system_instructions>` wrapper; backtick-XML tags + `##` headers as siblings inside | Bare Markdown headers (H1 top-level), no wrapper; plain XML tags only for supplementary blocks |
| **Priority marker** | `CRITICAL:` | `RULE N: ALLCAPS` | `ALWAYS` / `NEVER` |
| **Data placement** | Data first, instruction last | Data first, instruction last | Instructions bracket long context (top + bottom) |
| **Reasoning** | `<thinking>` in few-shot | `thinking_level` parameter | Explicit Reasoning Steps section |
| **Structured output** | Output tag names specified in the instructions | `responseSchema` + `propertyOrdering` | Output contract checklist |

---

## Sources & Acknowledgements

**Official prompting guides:**
- Anthropic: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- Anthropic: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/use-xml-tags
- Anthropic: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- Google: https://ai.google.dev/gemini-api/docs/prompting-strategies
- Google: https://www.kaggle.com/whitepaper-prompt-engineering
- OpenAI: https://cookbook.openai.com/examples/gpt4-1_prompting_guide
- OpenAI: https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf

**Format reference (structure and format patterns only):**
- https://github.com/asgeirtj/system_prompts_leaks (primary)
- https://github.com/jujumilk3/leaked-system-prompts (supplementary)
- https://github.com/elder-plinius/CL4R1T4S (supplementary)

> These repositories are unverified third-party collections. They were consulted for format and structure patterns only — no proprietary text was reproduced. Use at your own discretion.

**Agent/task-type taxonomy:**
- Anthropic: https://www.anthropic.com/research/building-effective-agents
- OpenAI: https://help.openai.com/en/articles/6654000-best-practices-for-prompt-engineering-with-the-openai-api
- OpenAI: https://developers.openai.com/api/docs/guides/prompt-guidance
- Google / Lee Boonstra: https://www.leeboonstra.dev/writing/write-prompting-whitepaper/
- Academic: https://github.com/ysymyth/ReAct (ReAct, Yao et al., ICLR 2023)
- Academic: https://arxiv.org/pdf/2409.12183 (task-dependence of Chain-of-Thought)
- Academic: arXiv:2503.21460, arXiv:2601.12560 (LLM agent taxonomy surveys)
- LangChain: https://docs.langchain.com/oss/python/langchain/multi-agent/router
- LlamaIndex: https://developers.llamaindex.ai/python/framework/use_cases/agents/

> No lab publishes a single authoritative taxonomy for agent/task purpose. The 5-category split in `usecases/` is a synthesis drawn from these sources, chosen for where prompt-writing practice actually diverges (persistence, null-case handling, grounding policy) rather than for architectural completeness.

---

## License

MIT — see [LICENSE](LICENSE).

---

<div align="center">

**If this project helps your agent pipeline, consider giving it a ⭐**

[⭐ Star](https://github.com/HiMyNameIsDavidKim/prompt-triwizard-skill/stargazers) · [🍴 Fork](https://github.com/HiMyNameIsDavidKim/prompt-triwizard-skill/fork) · [🐛 Issues](https://github.com/HiMyNameIsDavidKim/prompt-triwizard-skill/issues) · [💬 Discussions](https://github.com/HiMyNameIsDavidKim/prompt-triwizard-skill/discussions)

</div>
