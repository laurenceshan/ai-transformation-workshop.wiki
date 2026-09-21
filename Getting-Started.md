# Getting Started

## Install

Copy the skill into your agent environment — it works with Claude Code, Kimi, or any skills-compatible runtime:

```
ai-transformation-workshop/
├── SKILL.md          # the skill definition — this is what the agent reads
└── references/       # loaded on demand by the skill at each stage
```

Place the folder where your runtime discovers skills (e.g. `~/.claude/skills/` for Claude Code, or the skills directory of your platform).

## Trigger it

Just ask in natural language — English or Chinese both work:

- *"Help me figure out where AI can create value in my company."*
- *"带我做一次AI转型的场景梳理。"*
- *"I need an AI roadmap for my department."*

The skill description is written in English; **the interview and all deliverables automatically adapt to your language**.

## What to prepare

Nothing is strictly required — but one upload makes everything faster and sharper:

| Bring this | Why it helps |
|---|---|
| Financial statements / management accounts / annual report / even a simple ledger | Stage 0 decomposes your P&L into a confirmed baseline instead of asking everything verbally |
| A previous workshop report (returning users) | The skill re-verifies only what changed instead of starting from zero |
| Hourly rates or loaded salaries of key roles | Needed for honest ROI math — the skill will ask if you don't volunteer them |

## Your first three choices (Stage 0)

The workshop always opens with three setup confirmations:

1. **Role & scope** — whole company (owner / C-suite) or a single department? This decides which P&L applies. The two scopes are never mixed in one analysis.
2. **Precision mode** — *rigorous* (every line quantified) or *rough* (order-of-magnitude)? Either way, **every key financial figure still comes from you** — rough mode relaxes depth, never the confirmation rule.
3. **Attachments** — upload financial material now, or build the baseline through Q&A.

## How long it takes

Plan for a focused conversation, not a form:

- Stage 0 + Stage 1 (context): the longest stretch — your business baseline
- Stages 2–4 (pains → use cases → scoring): fast if Stage 0 went well
- Stage 5: the roadmap, then the report is generated

You can pause anytime — each stage ends with a recap you confirm before moving on.

## What you get

A single self-contained **interactive HTML report** — six SCORER sections, fixed top navigation, a live ROI calculator where you can stress-test every assumption (hourly rate, hours saved, risk probabilities), and every figure tagged by source. See [[SCORER Report]] for the full anatomy, or the [[Demo Walkthrough]] for a real-looking example.
