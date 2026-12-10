# Vital

**The go-to-market toolkit for your AI coding agent.**

Documentation: **[vital.rocks](https://vital.rocks)**

You design and build the product. Vital owns everything else about the launch — strategy, brand, design, go-to-market, marketing, and PR — with an engineering advisor as a technical feedback voice. It's a team of specialist agents coordinated by a lead, plus skills for each core workflow from positioning through press.

**Who Vital serves:** primarily **enterprise and mid-market** companies, while still **driving small-business success** with a leaner version of the same rigor. Your segment reshapes the whole launch — enterprise means buying committees, procurement, security/compliance, analyst relations, and phased sales-led launches; mid-market is a hybrid land-and-expand motion; small business stays product-led, self-serve, and fast. The per-discipline playbook lives in `skills/vital-playbook/references/segments.md`, and every relevant skill adapts to it.

## Install

In Claude Code:

```
/plugin marketplace add blakebauman/vital
/plugin install vital@vital
```

In Codex CLI, install from the same marketplace and start a new session in your project.

```sh
codex plugin marketplace add blakebauman/vital
codex plugin add vital@vital
```

Use `$vital:launch` to start a launch, `$vital:status` to inspect it, or `$vital:readiness` for an advisory engineering review.

On claude.ai, in the desktop app, or in Cowork: **Customize → Plugins → Add → Add marketplace**, enter `blakebauman/vital`, then add **Vital**. Cowork and Claude Code load everything; claude.ai chat loads the skills and entry points.

Prefer to vendor the files, or using a different agent? The 29 skills are the portable `SKILL.md` format and work in Cursor, Gemini CLI and others — copy `skills/*` into that tool's skills directory. Full per-tool instructions, team-wide pinning, and what does and doesn't travel: **[vital.rocks/start/install](https://vital.rocks/start/install/)**.

## The team

| Agent | Role |
| --- | --- |
| `vital-lead` | The lead orchestrator. Scopes the launch, sequences the specialists, and synthesizes everything into one launch plan. Start here when in doubt. |
| `strategy` | Positioning, ICP, competitive analysis, product-market-fit framing, the core narrative. |
| `gtm` | Go-to-market motion, channels, pricing and packaging, funnel, launch sequencing. |
| `sales` | Sales playbook, discovery, battlecards, objection handling, pipeline stages, ABM, RFPs and security questionnaires. |
| `partnerships` | Integrations, marketplaces, resellers, agencies/SIs, co-marketing, referral — starting with whether to partner at all. |
| `brand` | Naming, messaging architecture, voice and tone. |
| `design` | Art direction and launch creative, built for Adobe Express and the Adobe suite, plus site design from identity to approved prototype. |
| `marketing` | Content engine, campaigns, SEO, email, social, growth loops. |
| `community` | Communities, open source and DevRel, and customer proof — case studies, references, reviews, expansion. |
| `pr-comms` | Press strategy, releases, media lists, pitches, launch-platform comms, analyst relations. |
| `analytics` | North star, metric definitions, tracking plan, attribution, experiments, dashboard — the truth layer under every discipline. |
| `engineering` | Advisory only — launch-readiness feedback and a credibility check on technical claims. Does not build or ship. |
| `capital` | Incorporation (Stripe Atlas), raise-vs-bootstrap, running a fundraise, and the pitch deck. Advisory only — not legal/financial advice. |

## The skills

| Skill | What it does |
| --- | --- |
| `vital-playbook` | Runs a full launch end to end; explains how Vital works. |
| `positioning` | Positioning statement, ICP, PMF framing, narrative. |
| `competitive-teardown` | Structured competitive analysis and the wedge to own. |
| `gtm-plan` | Full go-to-market plan: motion, channels, pricing, funnel, 90-day actions. |
| `launch-plan` | Launch timeline, asset checklist, channel plan, contingencies. |
| `brand-messaging` | Value proposition, messaging hierarchy, voice, naming. |
| `design-brief` | Art direction and build-ready creative specs for Adobe Express. |
| `brand-identity` | The visual identity as one sourced record, a palette choice, and a brand board. |
| `page-briefs` | Each page's job, messages, and final copy, plus a site map of shared sections. |
| `wireframes` | Grey, annotated page structure to settle order before visual design. |
| `prototypes` | Branded HTML page variants, reviewed and iterated until you approve. |
| `content-engine` | Content strategy, calendar, campaigns, SEO, email, growth loops. |
| `press-kit` | Angle, media list, press release, pitches, launch-platform copy, Show HN. |
| `abm-playbook` | *(Enterprise)* Named-account targeting, buying-committee maps, orchestrated plays. |
| `analyst-relations` | *(Enterprise)* Gartner/Forrester/IDC briefings, narrative, ranked-report prep. |
| `rfp-response` | *(Enterprise)* RFPs, security questionnaires (SOC 2/SSO), procurement enablement. |
| `pricing-strategy` | Value metric, model, tiers/packaging, willingness-to-pay, price points, and a test plan. |
| `customer-marketing` | Case studies, testimonials, references, reviews (G2/Capterra), advocacy, and expansion. |
| `community-building` | Discord/Slack + open-source (GitHub) communities, DevRel, events, moderation, health metrics. |
| `partnerships` | Integrations, marketplaces, resellers, agencies/SIs, co-marketing; partner selection, economics, activation, pruning. |
| `sales-enablement` | Qualification and discovery, demo narrative, sales deck, battlecards, objection handling, pipeline stages. |
| `measurement` | North star and metric tree, metric definitions, event tracking plan, tooling, attribution, experiment power, dashboard. |
| `incorporation` | *(Capital)* Entity choice, Delaware C-corp via Stripe Atlas, founder equity/vesting, 83(b), cap table. |
| `fundraising` | *(Capital)* Raise-vs-bootstrap, stage/amount, SAFEs, valuation/dilution, investor list, data room. |
| `bootstrapping` | *(Capital)* Default-alive, unit economics, customer-funded growth, non-dilutive funding. |
| `pitch-deck` | *(Capital)* Fundraising narrative and slide sequence; produced via design. |

## Entry points

Three user-invoked skills (`disable-model-invocation: true`, so Claude never fires them on its own):

| Invoke | What it does |
| --- | --- |
| `/vital:launch [what you're launching]` | Scopes the launch, sequences the specialists, and runs it end to end. |
| `/vital:status` | Read-only. Reports what Vital has produced, what has gone stale, and what is next. |
| `/vital:readiness` | Runs the pre-launch engineering pass: launch readiness plus a technical-claim review. |

## How to use it

Just describe what you need. Broad requests ("take my product to market", "help me launch") route to the lead, which scopes and runs the whole launch. Narrow requests ("write my press release", "build a content calendar") go straight to the right skill.

Positioning is the source of truth — set once by strategy, everything else ladders up to it. Vital saves every major deliverable into a `.vital/` directory in your project and indexes it in `.vital/INDEX.md`, recording which version of the positioning each one assumed. Specialists read that index before generating, so each session builds on the last — and when positioning changes, Vital tells you which downstream deliverables it just invalidated instead of letting them quietly contradict each other. Before you see the positioning or the launch plan, Vital hands it to a fresh reader who has only the document and fixes what that reader would have had to guess.

**Keep `.vital/` private.** It holds candid material: competitor weaknesses, pricing floors, fundraising plans. We recommend adding `.vital/` to your `.gitignore` and leaving it out of deployed sites, published packages, and Docker images. Vital asks before committing it.

### Example prompts

- `/vital:launch Tallyho — a $29/month Shopify app that auto-tags orders by fulfilment risk; solo founder, launching in 6 weeks` — runs intake, names a self-serve launch sequence, and leaves out the sales and partner work a $29 app doesn't need.
- "Who is this for and how do I position it against Debezium?" — `positioning` and `competitive-teardown` produce the ICP, the wedge, and the narrative, saved to `.vital/positioning.md`.
- "A bank sent us a 300-question security questionnaire" — the `sales` agent runs `rfp-response` and sends every security claim to the engineering advisor before it ships.
- "We launch in three weeks — what should we track?" — the `analytics` agent writes a north star, metric definitions, and a tracking plan your engineers implement before launch.
- `/vital:status` — a read-only report of what's in `.vital/`, what has gone stale since positioning changed, and the next step.

## Built to Claude Code spec

Agents and skills use the documented [subagent](https://code.claude.com/docs/en/sub-agents) and [skill](https://code.claude.com/docs/en/skills) frontmatter. Each agent declares a valid `color` (blue, cyan, green, purple, pink, orange, yellow, red — colors repeat across the 13 agents), a `model` (`inherit`, so the team runs at your session's model tier), `skills` (each specialist preloads the skills it owns, so it starts with its playbook already in context), and `tools` where access should be restricted (the engineering advisor has no Edit or Bash: it reads, researches, and writes only its review file and the workspace index). The research skills (`competitive-teardown`, `analyst-relations`, `press-kit`) pre-approve `WebSearch`/`WebFetch` via `allowed-tools`, and the production skills (`design-brief`, `page-briefs`, `wireframes`, `prototypes`) pre-approve `Read`/`Write` (`brand-identity` adds `WebFetch` to read your site), so those turns don't stop for permission prompts.

## Setup

Installation lives at [vital.rocks/start/install](https://vital.rocks/start/install/). Once Vital is installed:

- **Connectors** (optional but recommended): Google Workspace (Gmail, Calendar, Drive) via your Claude connector settings; Slack or Teams via your own MCP config. Vital ships no MCP servers of its own. See `CONNECTORS.md`.
- **Adobe**: The design work is built for Adobe Express and the Adobe suite — Vital hands you build-ready specs you execute there. No connection required.
- **Impeccable** (optional): Vital's design uses the [impeccable](https://github.com/pbakaus/impeccable) design-quality system (Apache-2.0) as its craft layer — direction dimensions and an anti-slop checklist applied to every asset. If you install the impeccable skill/plugin, Vital's design agent defers to its commands (`/impeccable init | shape | critique | audit | polish`) and detector; if not, it applies the principles by hand. Impeccable has telemetry on by default and, when you are signed in, saves critiques to your impeccable account; it does not send your files, code, or PRODUCT.md. When impeccable is in use, the design agent writes its `PRODUCT.md` from Vital's positioning and brand files, so impeccable doesn't ask you the same questions again; an existing `PRODUCT.md` is never overwritten, and any disagreement is put to you. Before an embargoed launch, turn telemetry off with `"telemetry": false` in `.impeccable/config.json` or `DO_NOT_TRACK=1`. The site-design skills use it too: `wireframes` defers to `/impeccable shape` and `prototypes` to `/impeccable critique`, each with a written check of its own for when impeccable is absent. For a full existing-site redesign, hand off to impeccable directly. See `skills/design-brief/references/impeccable.md`.
- **Superpowers** (optional): when the [superpowers](https://github.com/obra/superpowers) plugin is installed, `positioning`, `brand-identity`, and `page-briefs` use its `brainstorming` skill when you ask to talk a decision through. They still draft first: given enough to work from, each delivers on stated assumptions for you to correct, and none of them adopts that plugin's design document or implementation plan. Without it they ask the same questions themselves. Nothing in Vital requires it.

## Extending Vital

Adding a new agent (e.g., paid acquisition) is a new file in `agents/`; a new workflow is a new folder in `skills/`. Contributor rules live in the repo's [CONTRIBUTING.md](https://github.com/blakebauman/vital/blob/main/CONTRIBUTING.md). The lead and playbook are designed to absorb new specialists as Vital grows.

## Support

Report bugs and ask questions in [GitHub Issues](https://github.com/blakebauman/vital/issues). Releases and changelog: [GitHub Releases](https://github.com/blakebauman/vital/releases).

## What Vital runs on your machine

Vital is instructions, not software: agents and skills are Markdown that Claude reads. The only thing it executes is one `SessionStart` hook (`hooks/vital-index.sh`), a plain shell script that checks for a `.vital/` folder in your project and, if one exists, prints `.vital/INDEX.md` (or a list of `.vital/*.md` files) into the session so Claude reuses earlier deliverables. It reads only that folder, writes nothing, reads no environment variables, and makes no network calls. Vital bundles no MCP servers; any connector is one you add yourself (see `CONNECTORS.md`). Research skills use Claude's own web search and fetch tools when you run them. Vital collects no data: nothing is logged, stored outside your project's `.vital/` folder, or sent anywhere.

## What Vital does not do

Build, ship, or deliver the product. That's yours — Vital takes it from finished to launched.

The `capital` discipline (incorporation, fundraising, bootstrapping) is advisory only: Vital provides information, frameworks, benchmarks, and drafts — **not legal, tax, financial, or investment advice.** Binding decisions (entity, equity, securities, taxes) belong with a qualified startup attorney and CPA, and fundraising is subject to securities law. Vital never files, signs, transacts, or sends anything on your behalf: every capital deliverable is a draft for you and your advisers to review, and the same holds for partner agreements and the privacy side of tracking plans.
