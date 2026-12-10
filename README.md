# Vital

The go-to-market toolkit for your AI coding agent. It runs in Codex, Claude Code, Cowork, and claude.ai: a lead orchestrator and 12 specialist agents (strategy, GTM, sales, partnerships, brand, design, marketing, community, PR, analytics, engineering advisory, capital) with 29 skills from company formation through launch. You design and build it; Vital takes it to market.

**Documentation: [vital.rocks](https://vital.rocks).** The plugin itself lives in [`plugins/vital/`](plugins/vital/README.md).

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

On claude.ai or in Cowork: **Customize → Plugins → Add → Add marketplace** → `blakebauman/vital`. Other agents (Cursor, Gemini CLI) and manual installs: [vital.rocks/start/install](https://vital.rocks/start/install/).

## Repository layout

```
.claude-plugin/marketplace.json   # the marketplace — lists plugins/vital
plugins/vital/                    # the plugin: everything users install
  .claude-plugin/plugin.json      #   manifest
  agents/  skills/                #   components
  README.md  CONNECTORS.md        #   user-facing docs (README is the directory listing)
evals/                            # each skill's eval cases — not shipped
scripts/validate.py               # repo validator (runs in CI)
docs/                             # install and eval guides
CONTRIBUTING.md  AGENTS.md        # contributor rules — not shipped
```

Contributing: [CONTRIBUTING.md](CONTRIBUTING.md). License: [MIT](LICENSE).
