# Scoring & Quadrants

Every candidate use case is scored on two axes, 1–5 each, per [`references/scoring-rubric.md`](https://github.com/laurenceshan/ai-transformation-workshop/blob/main/references/scoring-rubric.md). Each score is shown with a one-line justification — and **you may adjust it**.

## Axis 1 — Value (business impact if it works)

Value is scored **only after** the candidate's financial estimate is complete and user-confirmed. Anchors are **relative to your own confirmed P&L baseline** — not absolute thresholds, because the same dollar figure means different things to a solo business and a listed company.

| Score | Anchor (share of the confirmed business baseline) |
|---|---|
| **5** | Moves the needle on the whole P&L: expected annual benefit > 5% of revenue, or removes a constraint confirmed to cap company growth |
| **4** | Material: > 1–5% of revenue or of the relevant cost category; would show up in year-end numbers |
| **3** | Meaningful locally: clearly visible to one team or budget line, not company-level |
| **2** | Nice-to-have: real but small; hard to see in any report |
| **1** | Marginal or symbolic |

**Procedure:** compute expected annual benefit from user-confirmed inputs → express as a share of the baseline → the facilitator proposes a score *and* states the judgment in words ("this touches about 2% of your support cost — that feels like a 3 to me; do you agree?") → you confirm both.

**Strategic leverage** (data asset creation, capability building) can justify **+1** — at most once per candidate, capped at 5, and always stated explicitly.

## Axis 2 — Feasibility (can we actually ship it)

Feasibility is the **lowest of four sub-scores** — the weakest link decides:

| Sub-score | Question | 5 looks like | 1 looks like |
|---|---|---|---|
| **Data** | Does the needed data exist, accessible, usable quality? | Digital, structured, accessible today | Uncollected, on paper, or legally sealed |
| **Technology** | Solved problem for off-the-shelf AI? | Commodity capability (extraction, classification, drafting, summarization) | Requires research or near-perfect accuracy in a high-stakes domain |
| **Integration** | Effort to embed into the real workflow? | Standalone tool or single API call | Touches many core systems, needs process redesign |
| **Organization** | Will people actually use it? | Pain owner demands it; workflow barely changes | Cross-department behavior change, or threatens a powerful stakeholder |

**Conditional feasibility:** if feasibility hinges on a prerequisite ("build the knowledge base first"), both scores are recorded — current and post-prerequisite — and the prerequisite becomes the first step. Such a candidate enters the roadmap as a phase of a related Quick Win, not a standalone project.

## The 2×2 quadrants

```
            feasibility
              low        high
value  high | BIG BET  | QUICK WIN |
       low  | MONEY PIT| FILL-IN   |
```

| Quadrant | Rule | Action |
|---|---|---|
| **Quick Win** | value ≥ 3 AND feasibility ≥ 3.5 | **Start here** |
| **Big Bet** | value ≥ 4 AND feasibility < 3.5 | Dedicated feasibility study, not immediate build |
| **Fill-in** | value < 3 AND feasibility ≥ 3.5 | Do opportunistically, never prioritize |
| **Money Pit** | value < 3 AND feasibility < 3.5 | **Say no explicitly** |

*Boundary rule:* value exactly 3 with feasibility < 3.5 falls outside the four quadrants → default to Fill-in; if it's a prerequisite for a Quick Win, fold it into that Quick Win's plan. When in doubt, classify conservatively.

## Worked example

Candidate: *"AI drafts first-pass replies to customer service tickets; agents edit and send."*

1. **Money first:** 120 tickets/day × 8 min saved = 16 person-hours/day ≈ 4% of the confirmed support cost line → user agrees that's material → **Value 4**
2. **Data:** 2 years of ticket history in the helpdesk → 4
3. **Technology:** drafting replies is a commodity LLM capability → 5
4. **Integration:** helpdesk has an API; pilot needs no core-system change → 4
5. **Organization:** agents are overloaded and asked for help; they stay in the loop → 4
6. **Feasibility = min(4, 5, 4, 4) = 4**

**Result: Value 4 × Feasibility 4 → Quick Win.**

## Handling estimates

Any number not provided or confirmed by you is an estimate — tagged *pending confirmation* and listed in the report's Risks section. Before a use case enters pilot, validate its key baselines (volumes, unit costs); if actuals differ materially, **re-score the candidate before committing build resources**.
