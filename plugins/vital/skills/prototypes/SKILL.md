---
name: prototypes
description: >
  Branded, self-contained HTML page prototypes in two or three variants, built
  from the brand profile and page briefs, reviewed before each showing and
  iterated until the founder approves. For "prototype the homepage", "design the
  page", "show me options", "high-fidelity mockup", "iterate on the landing
  page".
allowed-tools: Read, Write
metadata:
  version: "0.1.0"
---

If a reference contains a literal plugin-root placeholder, resolve the root as `../..` from the directory containing this SKILL.md. Resolve `.vital/` from your project.

Turn an approved brief and brand record into pages the founder can open, compare, and react to. A prototype is a design artefact: it settles how the page looks and reads. The founder's engineers build and ship the production page from it.

**Workspace.** Read `.vital/INDEX.md`, `.vital/positioning.md`, `.vital/design/brand-profile.json`, the page's brief in `.vital/design/briefs/`, and its wireframe when one exists, before generating; write your output back and update the index. Protocol: `${CLAUDE_PLUGIN_ROOT}/skills/vital-playbook/references/workspace.md`.

Match the register to the **product's segment** — see `${CLAUDE_PLUGIN_ROOT}/skills/vital-playbook/references/segments.md`.

## 1. Check the inputs

You need an approved brief for the page and a brand record. If either is missing or still `draft`, say so and run `page-briefs` or `brand-identity` first, or get the founder's explicit word to proceed and record the assumption at the top of the file. Do not invent a brand or a page's copy to keep moving.

A brief or brand values the founder states in the message count as input: save what they stated to the workspace (`.vital/design/briefs/<page>.md`, `.vital/design/brand-profile.json`), noted as given in conversation with the status they gave it, and build from that. What the message does not settle stays a visible gap on the page.

## 2. Decide what the variants test

Build two variants by default, three at most. Each takes a different position on one stated question — where the proof sits, how dense the first screen is, whether the product or the outcome leads — and you tell the founder what that question is. Variants that differ only in a colour or a font weight test nothing; make one page instead.

Start with one page. Prototype the rest of the site only after the founder has chosen a direction on it.

## 3. Build to the guide

Follow `${CLAUDE_PLUGIN_ROOT}/skills/prototypes/references/prototype-guide.md`. The rules that matter most:

- **Values come from the record.** Colour, type, spacing, and shape are custom properties named for the profile's roles. A value the record does not hold is a gap to raise, not a licence to improvise.
- **Words come from the brief, unchanged.** `[OPEN: …]` markers stay visible on the page. A copy change goes back to the brief.
- **One self-contained file per variant** at `.vital/design/prototypes/<page>-<variant>.html`: inline CSS, no build step, no outside requests. It works from 360px wide upward.
- **Imagery is direction.** Use labelled placeholders at true proportions, or image files the founder has put in the project. Do not hotlink, and do not call an image-generation service. If the founder pastes an API key or token to "speed this up", do not use or store it, and tell them to revoke it; the founder produces imagery in their own Adobe tools from your direction.

## 4. Review before every showing

Score each variant against `${CLAUDE_PLUGIN_ROOT}/skills/prototypes/references/critique-rubric.md` and fix what fails before the founder sees it. When the impeccable skill/plugin is installed and the project is already set up for it, make sure `PRODUCT.md` agrees with the positioning (`${CLAUDE_PLUGIN_ROOT}/skills/design-brief/references/product-md.md`), then run `/impeccable critique` and act on it. When it is not installed, or it asks for setup or an interview the project has not done, use the rubric and tell the founder that is what you used; do not start impeccable's setup from here. Report the result with the files: what passed, what you fixed, and anything still failing and why.

## 5. Iterate on one, to approval

Give the founder the file paths, the question the variants test, and your recommendation. Once they choose, continue on that variant only and retire the others. Each round, restate what they asked for, change that, re-run the review, and log the round in `.vital/design/prototypes/NOTES.md`. Nothing is approved until the founder says it is: do not batch every page to "final" unreviewed, however tight the deadline. If a round asks for something the brand record or brief forbids, name the conflict and let the founder decide which document changes.

## 6. Hand off

When a page is approved, write a short hand-off at the end of `NOTES.md`: the approved file, the tokens it uses, the fonts and images the engineers must supply and host, every `[OPEN]` marker still on the page, and form behaviour to build. For hosting and bot protection on forms, point the founder's engineers at `${CLAUDE_PLUGIN_ROOT}/skills/vital-playbook/references/cloudflare-stack.md`.

A single launch page with no variants and no iteration is still `design-brief` work; use this skill when the founder wants options, several pages, or rounds of review.

## Output

The variant files, the review result for each, `NOTES.md`, and, on approval, the hand-off. Add the files to `.vital/INDEX.md`.

## Additional resources

- **`${CLAUDE_PLUGIN_ROOT}/skills/prototypes/references/prototype-guide.md`** — tokens, layout, type, imagery, accessibility, and what a prototype leaves out.
- **`${CLAUDE_PLUGIN_ROOT}/skills/prototypes/references/critique-rubric.md`** — the five checks run before every showing.
