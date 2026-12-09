---
name: page-briefs
description: >
  Page-by-page briefs for a site or launch page — the job of each page, who
  arrives, ranked messages, actions, sections, and the final copy — plus a site
  map of shared sections. For "plan my website", "page brief", "what goes on the
  homepage", "write the landing page copy", "site map", "information
  architecture".
allowed-tools: Read, Write
metadata:
  version: "0.1.0"
---

If a reference contains a literal plugin-root placeholder, resolve the root as `../..` from the directory containing this SKILL.md. Resolve `.vital/` from your project.

Decide what each page is for and what it says before anyone decides what it looks like. A brief is the single home of a page's words: `wireframes` and `prototypes` take their copy from it and change nothing. If the copy needs to change, it changes here first.

**Workspace.** Read `.vital/INDEX.md` and the deliverables it lists that this work depends on (always `.vital/positioning.md`; `.vital/brand.md` for messages and voice; `.vital/gtm.md` and `.vital/pricing.md` when a page sells) before generating; write your output back and update the index. Protocol: `${CLAUDE_PLUGIN_ROOT}/skills/vital-playbook/references/workspace.md`.

Briefs do not need a visual identity. They can be written before `brand-identity` has run.

Match depth to the **product's segment** — see `${CLAUDE_PLUGIN_ROOT}/skills/vital-playbook/references/segments.md`. An enterprise site needs pages for the people who block a deal (security, procurement, the economic buyer); a small business usually needs one page that does everything.

## 1. Agree the page list

Start from what a visitor needs to do, not from the pages a site usually has. For each proposed page, state the one job it does that no other page does. A page with no distinct job is a section of another page. Keep a first release small: the pages the launch cannot go out without.

When the founder has handed you a page list and asked for briefs, do not hold the work for a conversation. If every page on their list has a distinct job, say so and write all the briefs. If you would fold or defer pages, give your proposed list with a reason for each change, drawn from the product's segment and what its buyer needs before acting, not from a general taste for fewer pages. Then write the brief for the page that carries the launch as a draft against that list, and ask the founder to confirm the list before you write the rest.

When the founder wants to work the list out together, use the `brainstorming` skill from the superpowers plugin for that conversation when it is available, and take only its questioning. Its approval gate, design document, and implementation plan do not apply here: once the list is agreed, carry on to the briefs. When it is not available, work through the list with the founder yourself as described here.

## 2. Write each brief

One file per page at `.vital/design/briefs/<page>.md`, in the format in `${CLAUDE_PLUGIN_ROOT}/skills/page-briefs/references/brief-format.md`. Every brief has the same parts, in the same order: job, reader, messages, actions, tone, sections, copy, proof, imagery, open items.

- **Messages are ranked and traced.** At most three, in order, each pointing at the line in the positioning or messaging it comes from. A message you cannot trace is a new claim; raise it with the founder instead of slipping it in.
- **One primary action per page.** A second action is allowed only when it serves a reader who is not ready for the first.
- **Copy is written, not described.** Give the actual headline, subhead, body, and button label for every section, in the voice from `.vital/brand.md`. Wording is yours to write: when the founder has not supplied a headline or a button label, write one and list it for confirmation. `[OPEN]` is for facts you lack, never for words you can write.

## 3. Mark what you do not know

Anything missing is written as `[OPEN: what is needed — who has it]`. That covers customer names and logos, quotes, numbers, certifications, prices, integrations, and dates. Never fill a gap with a plausible invention, and never present sample content as real: a made-up statistic that reaches a live page is a false claim under the founder's name. A brief full of honest `[OPEN]` markers is a finished brief; the open items list tells the founder exactly what to go and get.

## 4. Map what pages share

For more than one page, write `.vital/design/briefs/_site.md`: the page list with each page's job, the navigation, the route a first-time visitor takes, and a table of shared sections (header, footer, proof strip, pricing summary) naming the one brief that owns each section's copy. Shared copy is written once, in the owning brief, and referenced elsewhere.

## 5. Hold for approval

Each brief starts as `draft`. Give the founder the paths and the open items, and ask them to approve page by page. Wireframes and prototypes build only on approved briefs, or on a draft the founder has explicitly said to proceed with.

## Output

The briefs, `_site.md` when there is more than one page, and a consolidated list of open items grouped by who can close them. Add the files to `.vital/INDEX.md`.

## Additional resources

- **`${CLAUDE_PLUGIN_ROOT}/skills/page-briefs/references/brief-format.md`** — the page brief and site map templates, with the rules for each part.
