# The SCORER Report

The workshop's deliverable is **one self-contained interactive HTML file** — no server, no dependencies, works offline, in the user's language. Its six sections form the **SCORER** framework.

![Demo report — Summary panel](https://raw.githubusercontent.com/laurenceshan/ai-transformation-workshop/main/docs/screenshot-summary.svg)

## Layout

- **Fixed top navigation** listing the six sections; clicking switches the content panel below.
- **No page scrollbar** — the page itself never scrolls; only a panel may scroll internally if content overflows. This rule holds at every viewport.
- **Responsive**: desktop-first, with tablet and phone breakpoints — nav may scroll horizontally, tables scroll inside their own container, multi-column blocks stack.
- **Footer** credits the [source repository](https://github.com/laurenceshan/ai-transformation-workshop), its MIT license, and the line *"Built with the SCORER framework"*.

## The six sections

### S — Summary
One-paragraph verdict + top 3 recommendations. Quotes the **headline ROI figures** (annual net benefit, ROI, payback period — always the conservative tier) with a one-line interpretation, a visible disclaimer that all figures derive from workshop-agreed estimates and are not guarantees, and a jump link to Returns. **If the ROI calculator recalculates, the Summary figures update in sync.**

### C — Context & Pains
A compact business-context recap (industry, model, size, data maturity, prior AI attempts), then the **pain map**: every pain point carries an urgency level (Critical / High / Medium / Low — criteria: rate of time-or-money bleed × proximity to revenue), color-coded red→green (red = most urgent) and sorted by urgency.

### O — Opportunities
The scorecard table: use case, value (1–5), feasibility (1–5), quadrant, expected impact **in money**, first step — sorted by priority. Includes the 1–5 anchor definitions for both axes, the quadrant definitions, and a rendered **2×2 grid** showing where each candidate lands.

### R — Returns (the signature feature)
The money analysis, following the [[ROI Methodology]]:

- Revenue, cost, and risk shown as **separate blocks with their formulas**
- Currency, hourly rate, hours saved, and risk probability are **live-adjustable inputs** with instant recalculation
- ROI always presented as **three tiers** (conservative / expected / optimistic), conservative as the headline
- ROI and payback per Quick Win **and** for the recommended portfolio
- Every input figure carries a source tag: *user-confirmed* or *pending confirmation*
- A sensitivity note: which single assumption moves the result most

### E — Execution
The 90-day action plan: 1–3 Quick Wins to start now, 1–2 Big Bets to scope next, and an explicit "not now" list.

### R — Risks
Risks and open questions, honestly labeled — including every input still tagged *pending confirmation*, which must be validated before a use case enters pilot.

## Fallback

If the environment cannot render files, the skill falls back to inline markdown with the same section structure — **but the money quantification is not optional**.
