# Industry Libraries

Industry scenario libraries are seed catalogs of proven AI use cases for a specific industry. When the user's industry matches a library, it's loaded at Stage 1 and shapes Stages 2–3: the facilitator proposes library candidates the user hasn't mentioned, and the user accepts, rejects, or adapts each one.

**Libraries are seeds, not answers** — every candidate still goes through the full money-model estimation and scoring with the user's own numbers.

## Available libraries

| Library | File | Coverage |
|---|---|---|
| Retail & e-commerce | [`references/industry-retail.md`](https://github.com/laurenceshan/ai-transformation-workshop/blob/main/references/industry-retail.md) | The reference example — see it in action in the [[Demo Walkthrough]] |

## Contribute a library (the highest-value contribution)

The repo's most wanted contribution is a **new industry scenario library**:

1. Copy [`references/industry-template.md`](https://github.com/laurenceshan/ai-transformation-workshop/blob/main/references/industry-template.md)
2. Fill it in for your industry — scenario name, who does what with AI, which pain it kills, typical value drivers, typical feasibility blockers
3. Open a PR

Guidelines for a good library entry:

- **One-sentence definition**: *who* does *what* with AI assistance to achieve *which outcome*
- **Attach to a named process and pain** — no "use LLM somewhere" entries
- **Note the typical value driver** (which P&L line it moves) and the **typical feasibility blocker** (data? integration? organization?) so the facilitator knows what to probe
- Keep it industry-true: draw from real deployments, not vendor brochures

See the retail library for the expected shape and level of detail.
