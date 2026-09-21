# ROI Methodology (the Money Model)

The workshop's signature feature: **every recommendation is translated into money.** This page is the methodology — defined in [`references/money-model.md`](https://github.com/laurenceshan/ai-transformation-workshop/blob/main/references/money-model.md).

## The non-negotiable: tiered number confirmation

ROI hallucination is this skill's most damaging failure mode, so every figure is classified and handled by tier:

| Tier | Examples | Rule |
|---|---|---|
| **Critical numbers** | revenue baselines, conversion rates, average order value, prices, headcount, salaries, process volumes | **Must be stated by the user.** The facilitator may offer anchors to help thinking (market salary bands, your own billing rate) but never fills in the number. A critical number the user can't provide stalls that line of the model — the formula is shown with a blank, not papered over. |
| **Secondary parameters** | revenue-conversion factor of freed hours, risk probabilities, adoption rates | Facilitator **may propose** a defensible value with reasoning, but the user must explicitly confirm or adjust. Until then: tagged *pending confirmation*. |

Every figure in the final report carries a source tag: **user-confirmed** or **pending confirmation** — and pending items are listed in the Risks section. Precision mode (rigorous vs rough) changes *how many* lines are quantified, never these confirmation rules.

## Three dimensions — never mixed

Benefits and costs are computed in three dimensions, each with a **different** method:

### 1. Revenue (upside)
- **Direct revenue lift** — e.g. conversion improvement on an existing funnel:
  `traffic × conversion delta × average order value`
  The conversion delta is a *critical number* — the user states what lift they believe is defensible.
- **Capacity redirected to revenue work** — freed hours count here only if the user commits to redirecting them:
  `freed hours × hourly rate × revenue-conversion factor (0–100%, user-confirmed)`

### 2. Cost (savings)
- **Time savings**: `hours saved per year × hourly rate`, per use case
- **Avoided hires**: roles that would otherwise be hired within 12 months, at fully-loaded annual cost (salary + benefits + management overhead + ramp time)
- **Avoided rework / external spend**: e.g. reduced contractor revision cycles

### 3. Risk (expected loss — NOT a cost)
```
expected annual loss = probability (0–1) × impact per occurrence
```
A 10% chance of losing 50,000 is a **5,000 expected loss**, not a 50,000 cost. Common categories: compliance fines, platform penalties, brand damage from hallucinated customer-facing output, data leakage. Probabilities and impacts are *secondary parameters*. Risk reduces net benefit; it never inflates cost.

## The denominator and output formulas

```
Annual investment  = one-time setup (hours × rate) + tool/API fees per year
                     + ongoing maintenance (hours/month × 12 × rate)

Annual gross benefit = revenue + cost savings
Annual net benefit   = gross benefit − expected risk loss
ROI                  = (annual net benefit − annual investment) / annual investment
Payback (months)     = 12 × annual investment / annual net benefit
```

**A number without its derivation is not allowed in the report** — every result shows the formula, the inputs, and each input's source tag.

## Three-tier presentation

A single point estimate of ROI flatters the case and collapses on first challenge. Every ROI result is computed from three coherent input scenarios:

| Tier | Inputs | Role |
|---|---|---|
| **Conservative** | lowest defensible benefit, highest defensible cost | **The default headline** — in Returns and in the executive summary |
| **Expected** | the user's own confirmed central estimates | The working case |
| **Optimistic** | highest defensible benefit, lowest defensible cost | Clearly labeled; never leads |

Interpretation rule: if even the conservative tier clears your hurdle, the case is strong; **if only the optimistic tier clears it, the report says so explicitly.**

## Worked example (USD)

Quick Win: supplier delivery spec pack. All inputs user-confirmed unless tagged.

| Line | Calculation | Result |
|---|---|---|
| Cost savings | 175 h/yr × $200/h | $35,000 |
| Revenue redirect | 175 h × $200/h × 50% (proposed, user-confirmed) | $17,500 |
| Risk | 10% × $5,000 brand-risk event (probability pending confirmation) | $500 |
| Investment | setup 8 h × $200 + tools $100/yr | $1,700 |

| Tier | Net benefit | ROI |
|---|---|---|
| **Conservative** (headline): cost savings only, risk at pessimistic 20% | $34,000 | **≈ 19×** |
| Expected | $52,000 | ≈ 29.6× |
| Optimistic: redirect factor 70%, risk 5% | $59,250 | ≈ 33.9× |

## Required baselines

Collected in Stage 0/1, confirmed before Stage 5:

- **Currency** — default USD, always confirmed, user may override
- **Hourly rate of key people** — user-provided or user-confirmed from offered anchors, never silently assumed
- **Fully-loaded hiring cost** and **per-capita output of a hire** — for avoided-hire math
