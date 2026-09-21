# AI Transformation Workshop — Wiki

An open-source [agent skill](https://github.com/anthropics/skills) that turns a general-purpose AI assistant into a facilitator for **enterprise AI use-case discovery workshops** — and, unlike generic advice, **puts a price tag on every recommendation**.

> Five interview stages in, you get a scored portfolio of AI use cases, a three-tier ROI analysis, and a 90-day roadmap — delivered as a single interactive HTML report structured with the **SCORER** framework.

![Demo workshop report — Summary panel](https://raw.githubusercontent.com/laurenceshan/ai-transformation-workshop/main/docs/screenshot-summary.svg)

## Try it in 5 minutes

Pair the skill with a company's financial report and get a structured insight & diagnosis of that business in one sitting. Just say:

> "I want to find out where AI can create value in this company. Here is its latest financial report — run the AI Transformation Workshop with me."

Any financial material works: management accounts, an annual report, a business ledger. From it you'll learn whether the company is revenue-constrained or cost-heavy, get an urgency-ranked pain map, and see AI opportunities with three-tier ROI attached — every figure confirmed by you along the way.

**If this skill helps you, please share it with an enterprise manager or an AI-transformation consultant you know** — that's the best way to support the project.

## Quick navigation

| Page | What you'll find |
|---|---|
| [[Getting Started]] | Install the skill, trigger it, what to prepare |
| [[Workshop Stages]] | Stage 0 + five stages, gate by gate |
| [[SCORER Report]] | Anatomy of the HTML deliverable |
| [[ROI Methodology]] | The money model: three dimensions, three tiers, confirmation rules |
| [[Scoring and Quadrants]] | Value × feasibility anchors and the 2×2 grid |
| [[Demo Walkthrough]] | A full simulated run (FreshLane Market) |
| [[Industry Libraries]] | Scenario libraries and how to contribute one |
| [[FAQ]] | Common questions |

## The idea in one paragraph

Most "where can AI help my business?" conversations produce a list of buzzwords. This skill runs a **structured interview** — one stage at a time, with a recap and confirmation at each gate — and enforces two guardrails that keep the output honest:

1. **Numbers come from the customer.** Revenue, conversion, pricing, and headcount figures are stated by the user, never invented by the AI. Every figure in the report carries a source tag: *user-confirmed* or *pending confirmation*.
2. **Three-tier ROI.** Every result is shown as conservative / expected / optimistic, with the **conservative tier as the headline** — a single optimistic point estimate is a known failure mode.

## The SCORER framework

Every workshop report is six sections whose initials spell **SCORER** — because scoring opportunities is what the workshop does:

| | Section | Content |
|---|---|---|
| **S** | Summary | Verdict + top 3 recommendations with headline ROI |
| **C** | Context & Pains | Business baseline and the urgency-ranked pain map |
| **O** | Opportunities | Value × feasibility scorecard and quadrant grid |
| **R** | Returns | The ROI analysis with live-adjustable assumptions |
| **E** | Execution | The 90-day action plan |
| **R** | Risks | Risks and open questions, honestly labeled |

## Repository

- [Main repo](https://github.com/laurenceshan/ai-transformation-workshop) — MIT licensed, © Laurence SHAN
- [SKILL.md](https://github.com/laurenceshan/ai-transformation-workshop/blob/main/SKILL.md) — the core workflow
- [references/](https://github.com/laurenceshan/ai-transformation-workshop/tree/main/references) — facilitation playbook, scoring rubric, money model, industry libraries
