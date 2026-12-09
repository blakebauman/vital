---
name: wireframes
description: >
  Grey, annotated, low-fidelity HTML wireframes built from page briefs, to
  settle section order and hierarchy before any visual design. For "wireframe
  the homepage", "check the page structure", "lay out the page", "low-fi
  mockup", "does this section order work".
allowed-tools: Read, Write
metadata:
  version: "0.1.0"
---

If a reference contains a literal plugin-root placeholder, resolve the root as `../..` from the directory containing this SKILL.md. Resolve `.vital/` from your project.

Show a page's structure with everything else taken away, so the founder can argue about order and emphasis without being distracted by colour or type. A wireframe answers one question: does this page put the right things in the right order, at the right size, for the reader in the brief?

This stage is optional. A single short page with an approved brief can go straight to `prototypes`. Wireframe when the page is long, when the section order is in dispute, or when several pages share sections.

**Workspace.** Read `.vital/INDEX.md` and the brief for each page (`.vital/design/briefs/<page>.md`, and `_site.md` when it exists) before generating; write your output back and update the index. Protocol: `${CLAUDE_PLUGIN_ROOT}/skills/vital-playbook/references/workspace.md`.

## 1. Start from the brief, or stop

A wireframe renders an approved brief. With no brief for the page, do not improvise a structure and call it a wireframe: say what is missing and run `page-briefs` first, or get the founder's explicit word to proceed from a draft and say so in the file. A brief the founder states in the message counts as a brief: save what they stated to `.vital/design/briefs/<page>.md`, noted as given in conversation with the status they gave it, and build from that. When the message settles only part of a page, wireframe what it settles, draw the rest as labelled `[OPEN]` boxes, and list what is missing; do not fill the gap with sections of your own.

The brief's Sections list is the starting order; you may propose a different order, but as a flagged proposal with the reason, not a silent change.

## 2. Keep it grey

Follow `${CLAUDE_PLUGIN_ROOT}/skills/wireframes/references/wireframe-guide.md`. In short:

- Greys only, one system typeface, no logo artwork, no photographs, no brand colour, no decorative styling. If the founder asks for brand colour or final polish here, that is a request for a prototype; say so and offer it.
- Real headlines and button labels from the brief, because structure depends on how long the words are. Body copy may be shortened to its first line. `[OPEN: …]` markers from the brief stay visible.
- Images are labelled boxes stating what the image must show and its proportions.
- One self-contained HTML file per page at `.vital/design/wireframes/<page>.html`: inline CSS, no scripts, no outside requests. It reflows to a single column on a narrow screen.

## 3. Annotate every section

Each section carries a numbered note beside it: the reader's question it answers (from the brief) and the reason it sits where it does. A section you cannot annotate does not belong on the page. Mark each section in the markup with its name, its job, and whether it is shared, using the attributes in the guide, so `prototypes` can keep the same structure.

## 4. Mark shared sections

When `_site.md` lists shared sections, render each one identically wherever it appears and tag it with its owning page. A difference between two pages' versions is either a variation the site map allows or a mistake.

## 5. Review, then hold for approval

Before showing it, check: the brief's first message is legible without scrolling; the primary action appears early and again at the end; no two adjacent sections do the same job; the page still makes sense read as headings alone. When the impeccable skill/plugin is installed and the project is already set up for it, make sure `PRODUCT.md` agrees with the positioning (`${CLAUDE_PLUGIN_ROOT}/skills/design-brief/references/product-md.md`), then run `/impeccable shape` on the structure first. When it is not installed, or it asks for setup or an interview the project has not done, use the checks above and tell the founder that is what you did; do not start impeccable's setup from here.

Give the founder the file path and two or three specific questions (for example, "proof sits above pricing: is that the order your buyers ask in?"). The wireframe stays `draft` until they approve it.

## Output

One HTML file per page, the list of structural decisions you want confirmed, and any proposed changes to the brief's section order. Add the files to `.vital/INDEX.md`.

## Additional resources

- **`${CLAUDE_PLUGIN_ROOT}/skills/wireframes/references/wireframe-guide.md`** — the grey values, annotation pattern, section attributes, and placeholder conventions.
