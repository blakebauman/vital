---
name: gtm-plan
description: >
  A go-to-market plan — motion, ranked channels, pricing and packaging, funnel,
  90-day actions. For "go-to-market plan", "GTM strategy", "how do I reach
  customers", "which channels", or turning positioning into a plan.
metadata:
  version: "0.1.0"
---

If a reference contains a literal plugin-root placeholder, resolve the root as `../..` from the directory containing this SKILL.md. Resolve `.vital/` from the client project.

Turn positioning into a concrete, sequenced plan to reach, convert, and retain customers. Require positioning and ICP first — if they are missing, run the `positioning` skill before proceeding. Work through the sections in order.

Anchor the whole plan to the **client's segment** (enterprise / mid-market / small business) — it drives motion, pricing, cycle length, and launch shape. See `${CLAUDE_PLUGIN_ROOT}/skills/vital-playbook/references/segments.md`. Broadly: enterprise → sales-led/ABM with pilots, procurement, security review, annual contracts; mid-market → hybrid self-serve + sales-assist, land-and-expand; small business → product-led, self-serve, transparent monthly pricing.

**Workspace.** Read `.vital/INDEX.md` and the deliverables it lists that this work depends on (always `.vital/positioning.md`) before generating; write your output back and update the index. Protocol: `${CLAUDE_PLUGIN_ROOT}/skills/vital-playbook/references/workspace.md`.

**Evidence.** Every number in the plan is one of three things, and the reader can tell which: a cited fact (a competitor's published price, a market figure, with its source), the client's own data (said so), or a target or assumption (labelled as one). Channel benchmarks such as conversion rates, CAC, and cycle length are the usual invention: cite one or label it a starting assumption to replace with the first test's result. Never present a guess as a benchmark.

## 1. Motion

Choose the dominant go-to-market motion and justify it from the price point, buyer, product complexity, **and the client's segment**:

- **Product-led** — user self-serves and activates; low price, low friction, fast time-to-value.
- **Sales-led** — a person sells; higher price, complex buyer, longer cycle.
- **Community-led** — audience and word-of-mouth drive acquisition.
- **Hybrid** — a deliberate combination, with the primary motion named.

The motion constrains channels, pricing, content, and team. Pick it first.

## 2. Channels

List candidate acquisition channels, then rank by fit to the ICP and speed to signal. Recommend testing one or two first — where the ICP already is, and where you can learn fastest. For each recommended channel: the hypothesis, the first test, and the signal that means it is working.

## 3. Pricing & packaging

Recommend the model (usage, seat, tier, flat), the value metric to price against (the unit the customer already thinks in), starting price points, the tier structure, and the free/trial strategy. Give a defensible starting point and a plan to iterate — not a permanent answer. Anchor to willingness-to-pay and competitor pricing from the teardown, not cost-plus.

## 4. Funnel

Map the path from first touch to activated, paying, retained customer. Name each stage, the key conversion point, and what must be true to move to the next. Identify the one or two stages most likely to leak.

## 5. Launch sequence

Sequence the rollout in phases (e.g., private beta → design partners → public launch → scale). For each phase: the goal, who is in it, what it must prove, and the go/no-go signal to advance.

## 6. First 90 days

Translate the plan into a concrete 90-day action list: what to do, in what order, and the metric each action moves.

## Output

Deliver: chosen motion with rationale, ranked channels with first tests, pricing and packaging, the funnel with leak points, the phased launch sequence, and a 90-day action list. Everything should be actionable this quarter. Include a Sources section for every cited figure. For the launch phase specifically, hand off to the `launch-plan` skill. Save the plan to `.vital/gtm.md`.
