---
name: brand-identity
description: >
  The founder's visual identity as one sourced record — colour, type, logo,
  shape, motifs, imagery — read from their site, guidelines, or an interview,
  plus a one-page brand board. For "extract our brand", "brand board", "pick a
  palette", "document our visual identity", "what fonts and colours do we use".
allowed-tools: Read, Write, WebFetch
metadata:
  version: "0.1.0"
---

If a reference contains a literal plugin-root placeholder, resolve the root as `../..` from the directory containing this SKILL.md. Resolve `.vital/` from your project.

Capture the founder's visual identity once, as a structured record every page and asset draws from. The record says where each value came from, so nobody downstream mistakes a suggestion for the founder's established brand. Voice and messaging are not yours: they live in `.vital/brand.md`, owned by `brand-messaging`. Read them; do not restate or revise them here.

**Workspace.** Read `.vital/INDEX.md` and the deliverables it lists that this work depends on (always `.vital/positioning.md`, and `.vital/brand.md` when it exists) before generating; write your output back and update the index. Protocol: `${CLAUDE_PLUGIN_ROOT}/skills/vital-playbook/references/workspace.md`.

Match the register to the **product's segment** — see `${CLAUDE_PLUGIN_ROOT}/skills/vital-playbook/references/segments.md`.

## 1. Choose the source

Use the strongest source available, and say which one you used.

- **Guidelines the founder hands you** (PDF, deck, a `DESIGN.md`). Read them. These are stated values and outrank anything inferred from a page.
- **The founder's live site.** Fetch the page and its stylesheets with `WebFetch`. Markup and CSS show declared colours, custom properties, font stacks, radii, and the logo's address. They do not show rendered sizes, what a visitor actually sees above the fold, or how imagery feels. Mark those `unverified` unless the host gives you a browser to look with, and tell the founder what you could not confirm.
- **An interview**, when no identity exists yet. If the founder has asked you to choose, or the positioning already supports a colour brief, skip the interview: go straight to proposing, label every value `proposed`, and list what you assumed so the founder can correct it. Otherwise ask at most five questions, one at a time: what the product must feel like next to its nearest competitor, what it must never look like, any fixed asset (logo, a colour already on the product), where the identity will be seen most, and who signs it off. Use the `brainstorming` skill from the superpowers plugin for this conversation when it is available, and take only its questioning. Its approval gate, design document, and implementation plan do not apply here: once the questions are answered, carry on to the palette and the brand record. When it is not available, ask the questions yourself as described here.

Only the founder's own properties are a source. A competitor's site is a reference for contrast — what to stand apart from — and never a source of values, and no one else's logo or wordmark enters the record. Ask the founder for their logo files; do not pull vector artwork off a web page into the project.

## 2. Record every value with its origin

Write `.vital/design/brand-profile.json` to the schema in `${CLAUDE_PLUGIN_ROOT}/skills/brand-identity/references/profile-schema.md`. Each value carries an origin:

- `observed` — read from the founder's own site or product, with the address.
- `stated` — given by the founder in a document or in conversation.
- `proposed` — yours. A proposal fills a gap; it never overwrites an observed or stated value, and it stays labelled until the founder accepts it.

Leave a field empty and list it under `open_questions` before you guess.

## 3. Settle the palette

When colours are missing, partial, or fail contrast, run the method in `${CLAUDE_PLUGIN_ROOT}/skills/brand-identity/references/palette-selection.md`: write a one-sentence colour brief from the positioning, build three candidates from a single anchor, screen them for contrast and category sameness, and let the founder choose. Until they do, the record holds all three candidates and marks the selection pending; after, it holds the choice and the two rejected candidates with the reason.

## 4. Build the brand board

Write `.vital/design/brand-board.html`: one self-contained file (inline CSS, no scripts, no outside requests) that shows the record at a glance — colour roles with hex and contrast pairs, type specimens at real sizes, logo usage, shape and spacing, motifs, imagery direction, and a short sample of the voice quoted from `.vital/brand.md`. The board displays the record and adds nothing to it. While the palette selection is pending, the board shows every candidate side by side with the recommended one marked. Anything `proposed` or `unverified` is visibly tagged on the board.

## 5. Hold for approval

The record starts at `"status": "draft"`. Give the founder the two file paths and the list of open questions, and ask for a decision. Set `approved` only when they say so, and never while the palette selection is pending. `prototypes` builds on an approved record.

## Working with impeccable and art direction

When the impeccable skill/plugin is installed and the project has a `DESIGN.md`, treat that file as a stated source and keep the two in agreement; say so if they conflict. When it is not installed, nothing here changes. Direction for a single launch asset (deck, social set) is `design-brief` work; this record is what that direction draws on.

## Output

`.vital/design/brand-profile.json`, `.vital/design/brand-board.html`, a short summary of what was observed, stated, and proposed, and the open questions. Add both files to `.vital/INDEX.md`.

## Additional resources

- **`${CLAUDE_PLUGIN_ROOT}/skills/brand-identity/references/profile-schema.md`** — the record's fields, the origin rule, and role naming.
- **`${CLAUDE_PLUGIN_ROOT}/skills/brand-identity/references/palette-selection.md`** — colour brief, candidate construction, screening, and how to present the choice.
