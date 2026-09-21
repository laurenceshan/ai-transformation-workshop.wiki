# Workshop Stages

The workshop runs **Stage 0 first, then five stages in order** — one at a time. The facilitator never dumps all questions at once: each stage closes with a recap and your explicit confirmation before advancing.

```
Stage 0 ──► Stage 1 ──► Stage 2 ──► Stage 3 ──► Stage 4 ──► Stage 5
Baseline    Context     Pains       Use cases   Scoring     Roadmap
                                                              + Report
```

---

## Stage 0 — Financial Baseline (P&L first)

**Goal:** a confirmed one-screen P&L baseline and one verdict — is the business **revenue-constrained** or **cost-heavy**?

Starts with the three setup confirmations (role & scope, precision mode, attachments — see [[Getting Started]]). Then:

- **With attachments:** the skill extracts revenue lines (price × volume, trends) and cost categories (labor / external spend / capital / overhead), and presents the decomposition as a table **for your confirmation** — it never proceeds on unconfirmed extracted numbers. Gaps in incomplete documents are marked explicitly, not filled with assumptions.
- **Without attachments:** the same baseline is built through Stage 1 Q&A. Slower, equally valid.

The verdict shapes everything after: questioning adapts to your **dominant cost category**:

| If costs are mostly… | The interview drills into… |
|---|---|
| Labor | headcount, hours per task, loaded hourly rates, overtime, attrition |
| External spend | procurement prices, vendor contracts, ad-spend efficiency, renewals |
| Capital / investment | depreciation, asset utilization, payback expectations |
| Mixed | top 3 cost lines ranked first, then the largest |

Revenue model matters the same way: subscription → churn & conversion; project-based → win rate & margin; transaction-based → volume & take rate.

**Returning users:** upload your previous report and the skill runs *diff-first verification* — it re-asks only three classes of items: stale assumptions (prices, headcount, volumes that may have moved), gaps the last round left open, and anything you now say was wrong. Everything else is marked "confirmed as-is" and reused. All five stages are still walked in order — the old report accelerates each stage, never skips it.

## Stage 1 — Business Context

**Goal:** enough context to anchor every later recommendation.

Covers: industry and core business model (who pays you, for what), size (revenue band, headcount, largest teams), top 1–2 revenue drivers, data/IT maturity (ERP/CRM/POS? centralized or scattered across spreadsheets and chat threads?), and prior AI attempts — including *why they stalled or failed*.

Two economic baselines are fixed here: the **currency** (default USD, overridable) and **hourly rates of key people** — asked, never silently assumed. If your industry matches a scenario library in `references/` (e.g. retail), it's loaded now and shapes Stages 2–3.

## Stage 2 — Pain Point Collection

**Goal:** 5–10 raw pain points, each tied to a process and a rough cost.

The facilitator maps your value chain and hunts for: repetitive manual work, information bottlenecks, quality/consistency issues, slow decisions, knowledge locked in people's heads. Every pain point gets an owner and a rough cost (hours/week, error rate, or revenue at risk).

## Stage 3 — Use-Case Ideation

**Goal:** 6–12 candidate AI use cases.

Pain points are converted into candidates, using the industry scenario library as seeds — the facilitator proposes library candidates you haven't mentioned and you accept, reject, or adapt each one. Every candidate must pass the one-sentence test: ***who* does *what* with AI assistance to achieve *which outcome*.** "Use LLM somewhere" answers are rejected.

## Stage 4 — Value × Feasibility Scoring

**Goal:** every candidate scored on two 1–5 axes and placed on the 2×2 quadrant grid.

Key discipline: **value is scored only *after* the candidate's financial estimate is complete and user-confirmed** — the anchors are relative to *your* P&L baseline, not absolute dollars. Feasibility is the *lowest* of four sub-scores (data, technology, integration, organization) — the weakest link decides.

Result: **Quick Wins** (start here) / **Big Bets** (feasibility study first) / **Fill-ins** (opportunistic) / **Money Pits** (explicitly rejected). Full anchors and the worked example: [[Scoring and Quadrants]].

## Stage 5 — Roadmap & Report

**Goal:** a sequenced plan and the final deliverable.

The recommendation: **1–3 Quick Wins to start within 90 days**, 1–2 Big Bets to scope next, and an explicit **"not now" list**. Then the interactive HTML report is generated — see [[SCORER Report]] and [[ROI Methodology]].

---

## Facilitation rules (what the skill holds itself to)

- **One stage at a time**, 3–5 questions per message max, recap + confirmation at every gate.
- **Numbers come from you.** Critical figures (revenue, conversion, prices, headcount) must be user-stated; the facilitator may offer anchors to help you think but never fills them in.
- **Business first, technology second.** Every use case attaches to a named process, a pain owner, and a measurable outcome.
- **Language adaptive** — interview and deliverables follow your language.
