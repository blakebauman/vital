---
name: design-brief
description: >
  Visual direction and launch creative — art direction, creative briefs, landing
  pages, decks, social and ad graphics, asset kits for Adobe Express. For
  "design brief", "landing page", "launch graphics", "make my deck look good",
  "art direction".
allowed-tools: Read, Write
metadata:
  version: "0.1.0"
---

If a reference contains a literal plugin-root placeholder, resolve the root as `../..` from the directory containing this SKILL.md. Resolve `.vital/` from your project.

Set a visual direction, then produce concrete, buildable creative for the launch. Pull the message and voice from brand's work. The founder has Adobe Express and the wider Adobe suite, so every deliverable must be reproducible in those tools — a spec the founder cannot rebuild is a failed deliverable.

**Design-quality layer (impeccable).** Use the impeccable design system as the craft layer for every asset — see `${CLAUDE_PLUGIN_ROOT}/skills/design-brief/references/impeccable.md`. Name the surface's mode (Persuade for launch surfaces), then set direction on the dimensions (expressive axis, tone, density, distinctiveness, audience, constraints), and run its anti-slop checklist on everything so nothing looks generically AI-generated (no default Inter/system display faces or other overused training-data faces, no cyan/purple gradients, no glassmorphism hero, tint neutrals, restrained motion). When the impeccable skill/plugin is installed in the founder's project, defer execution to its commands (`/impeccable init | shape | critique | audit | polish | clarify | typeset | colorize | layout`) and its detector (`npx impeccable detect`), after writing or reconciling the project's `PRODUCT.md` from the positioning and brand files (`${CLAUDE_PLUGIN_ROOT}/skills/design-brief/references/product-md.md`). When it is not installed, apply the same principles by hand. Impeccable is a companion, not a Vital dependency; for a full existing-site redesign, hand off to impeccable's own domain rather than doing site migration inside Vital.

Match the visual register to the **product's segment** — see `${CLAUDE_PLUGIN_ROOT}/skills/vital-playbook/references/segments.md`. Enterprise reads polished, restrained, and trustworthy (plus procurement/security one-pagers and ROI visuals); mid-market is modern and confident; small business is bold, fast to grasp, and conversion-focused.

**Workspace.** Read `.vital/INDEX.md` and the deliverables it lists that this work depends on (always `.vital/positioning.md`) before generating; write your output back and update the index. Protocol: `${CLAUDE_PLUGIN_ROOT}/skills/vital-playbook/references/workspace.md`.

## 1. Art direction

Define the visual system once, then apply it everywhere:

- **Type** — a heading and body pairing (name specific fonts available in Adobe Fonts / Express).
- **Color** — a small palette with exact hex values, and the light/dark logic.
- **Layout** — the grid and spacing feel; how much room the message gets.
- **Imagery** — the style (photography, illustration, 3D, screenshots, generative via Firefly) and the mood.
- **Feel** — three adjectives the visuals should evoke, tied to the brand voice.

Name the surface's mode (usually `Persuade` for launch surfaces) and place the asset on the direction dimensions (expressive axis; tone; density — default `balanced`; distinctiveness — aim past `familiar`; audience tuple; constraints) and write a one-line scene sentence. See `${CLAUDE_PLUGIN_ROOT}/skills/design-brief/references/impeccable.md`.

If a dataviz or chart is part of any asset, read the `dataviz` skill before choosing chart colors and forms when it is available; otherwise apply the anti-slop checklist to the chart as you would any other asset.

## 2. Asset spec

For each requested asset, write a brief the founder can execute in Adobe Express: purpose, channel, exact dimensions, copy blocks (headline, subhead, CTA), color and font choices, imagery direction, and export format. Common specs:

- Social: 1080×1080 (feed), 1080×1920 (story/reel), 1200×630 (OG/link preview).
- Deck: 16:9, 1920×1080 per slide.
- Ads: match the platform's required sizes; state them.

## 3. Adobe production directions

Give step-followable directions: which Express template type to start from, how to set the Brand Kit (logo, colors, fonts), what to change, and how to export. Route heavier work to the right tool — Photoshop (compositing/retouch), Illustrator (vector/logo), InDesign (multi-page), Premiere/After Effects (video), Firefly (generative imagery). Always leave the founder able to reproduce and edit the asset themselves.

## 4. Produce what you can here

- **Landing page** — deliver a single self-contained HTML file (inline CSS/JS), on-brand, ready to hand off or preview. If the founder has no host yet, recommend Cloudflare Workers static assets (free, unlimited static requests) and Turnstile on every form, with server-side validation. The founder's engineers deploy it. When the founder wants variants to choose between, several pages, or rounds of review, use `page-briefs` and `prototypes` instead of a one-off page. Details and limits: `${CLAUDE_PLUGIN_ROOT}/skills/vital-playbook/references/cloudflare-stack.md`.
- **Deck** — use the `pptx` skill to build the actual slides when it is available; otherwise deliver slide-by-slide markdown (one section per slide, with layout, copy, and asset notes) that the founder can build in Express, Slides, or Keynote.
- **Static graphics** — provide the exact Express build spec; generate a mockup or reference image only to illustrate direction.

## Output

Deliver the art-direction summary (with the impeccable direction dimensions named) plus a build-ready brief (or produced asset) for each item, with Adobe Express/Adobe directions, exact dimensions, and export formats. Run the anti-slop checklist before shipping any asset. Keep every asset within one visual system. Write every produced file into the project so the founder can open it; when the host supports sending files or publishing a page directly, use that too. Save the art direction and assets to `.vital/design/`.

## Additional resources

- **`${CLAUDE_PLUGIN_ROOT}/skills/design-brief/references/impeccable.md`** — the impeccable design-quality layer: register/expressive/tone/density/distinctiveness/audience/constraint dimensions, the anti-slop checklist, and the `/impeccable` command map (defer to it when impeccable is installed; apply the principles by hand when it is not).
