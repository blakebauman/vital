# Impeccable design system integration

Vital's design work uses the **impeccable** design-quality system as its craft layer. Impeccable (by pbakaus, Apache-2.0 — https://github.com/pbakaus/impeccable) gives AI-generated design a shared vocabulary for hierarchy, contrast, and restraint, plus a deterministic detector for AI-slop clichés. Use its concepts to set direction and its checklist to keep every asset from looking generically AI-made.

When the **impeccable** skill/plugin is installed in the project, defer to its commands for execution (see the command map below). When it is not installed, still apply the direction dimensions and the anti-slop checklist manually — they are the principles, not the tooling.

## 1. Mode — the first decision

Impeccable names a surface by what the visitor's success looks like on it. Choose the mode from the surface, not the product: a developer tool's landing page is still Persuade.

- **Persuade** — the visitor decides and acts: landing pages, launch pages, marketing sites, campaigns, pricing. Vital's default, since Vital produces launch and marketing surfaces.
- **Read** — the visitor understands something: docs, guides, changelogs, long-form launch posts.
- **Operate** — the visitor completes a task: dashboards, app UI, admin, settings. This is the founder's product, not a Vital surface; when it appears in a request, separate it out.
- **Experience** — the work itself leads: portfolios, galleries, showcases.

Most Vital deliverables are **Persuade**. Name the mode explicitly before designing; it sets the defaults for every axis below. Persuade wants full commitment: a point of view, an offer that is clear in the first viewport, and one unmistakable primary action. Operate and Read show ambition as precision and restraint.

## 2. Direction dimensions

Set the visual direction by placing the asset on these axes. They are Vital's own direction language, built on impeccable's principles; impeccable does not use these names, so when handing work to its commands, pass the mode and the scene sentence and describe the rest in plain words. State where each lands and why, tied to the brand voice and the ICP.

- **Expressive axis** — `restrained` (muted, system-feeling) → `committed` (distinct palette/type, clear POV, functional hierarchy) → `drenched` (full saturation, full bleed, expressive type). Persuade launch pages usually want `committed`; `drenched` for high-conviction brand moments.
- **Tone** — `serious` ↔ `neutral` ↔ `playful`. Independent of the expressive axis (a quiet design can be playful; a bold one can be serious). Enterprise skews serious; consumer/SMB can go playful.
- **Density** — `airy` (96px section padding; editorial-led only) / `balanced` (64–72px; Persuade default) / `packed` (40–48px; Operate or data-dense). Default `balanced` for Persuade launch pages. Reserve `airy` for genuinely editorial pages — on a multi-section marketing page it reads as empty padding and pushes the CTA below the fold.
- **Distinctiveness** — `familiar` (pattern-matched to category leaders) / `distinctive` (clearly itself, still legible) / `singular` (unmistakable; Persuade or Experience, strong conviction). Aim for at least `distinctive` — `familiar` is where AI-default slop lives.
- **Audience** — not a slider but a tuple: who, in what context, with what cultural references (e.g. "enterprise procurement, on a 27-inch monitor at 9 a.m." vs "first-time users, mostly mobile, developing markets"). Write a one-line "scene sentence": where, when, and how the design is encountered.
- **Constraints** — hard walls that beat the stated direction: `a11y-first`, `perf-first`, `brand-faithful` (bolder *within* the existing palette, not a rebrand), `RTL-required`, `print-ready`. Honor constraints over expressive ambition.

## 3. Anti-slop checklist (run on every asset)

Reject these AI-design clichés — they are the tells that make design look machine-generated:

- Default/overused fonts. Never Inter, Arial, or system-ui as the display face. On Persuade surfaces, also treat these as training-data defaults that signal nobody looked further: Fraunces, Playfair Display, Cormorant, Lora, Crimson, Newsreader, Syne, Space Grotesk, Space Mono, IBM Plex, DM Sans, DM Serif, Outfit, Plus Jakarta Sans, Instrument Sans. Use one only with a reason no other face could satisfy; "a tech product wants a mono" is not that reason. Operate and Read surfaces are well served by system stacks and workhorse UI faces. A face the founder's brand already uses is a stated value and always stands.
- Cyan/purple or purple→blue gradients; "SaaS gradient" hero.
- Glassmorphism hero; dark glows; dark-mode-by-reflex when the brand doesn't call for it.
- Pure black (`#000`) or pure gray — tint neutrals toward the brand hue.
- Gray text on colored backgrounds (contrast + slop tell).
- Excessive card nesting; everything-in-a-card layouts.
- Bounce/elastic easing (dated). Use purposeful, restrained motion.
- Side-tab borders and other decorative-only chrome.

If the founder has impeccable installed, run the detector to catch these deterministically:

```
npx impeccable detect src/
npx impeccable detect --json .
```

## 4. Impeccable command map (when impeccable is installed)

Defer execution to impeccable's commands rather than hand-rolling design steps. Syntax: `/impeccable <command> [target]`. With no command, `/impeccable` describes the work and it routes the request itself; that is the right call for a new page.

| Need | Command |
| --- | --- |
| Capture product context in PRODUCT.md (not DESIGN.md) | `/impeccable init` |
| Plan UX/UI before coding | `/impeccable shape` |
| Generate DESIGN.md from existing code | `/impeccable document` |
| Pull reusable components/tokens into a system | `/impeccable extract` |
| UX review: hierarchy, clarity, resonance | `/impeccable critique` |
| Technical checks: a11y, performance, responsive | `/impeccable audit` |
| Final pass, shipping readiness | `/impeccable polish` |
| Amplify / tone down | `/impeccable bolder` · `/impeccable quieter` |
| Strip to essence | `/impeccable distill` |
| UX copy, labels, error messages | `/impeccable clarify` |
| First-run flows, empty states, activation | `/impeccable onboard` |
| Errors, i18n, edge cases before launch | `/impeccable harden` |
| Page performance | `/impeccable optimize` |
| Typography: fonts, hierarchy, sizing | `/impeccable typeset` |
| Strategic color | `/impeccable colorize` |
| Spacing and visual rhythm | `/impeccable layout` |
| Purposeful motion | `/impeccable animate` |
| Adapt for devices | `/impeccable adapt` |
| Variants of one element to choose between | `/impeccable generate` |
| Iterate visual variants in the browser | `/impeccable live` |
| PRODUCT.md or DESIGN.md out of date with impeccable | `/impeccable doctor` |

`craft` is deprecated in impeccable and adds nothing; do not route work to it.

Impeccable also reads `PRODUCT.md` (audience, positioning, voice, anti-references) and `DESIGN.md` (colors, type, components, principles), and respects existing design tokens and component libraries — align Vital's brief with those files when they exist.

## 5. How this fits Vital

- Vital's positioning and brand work is impeccable's product truth. Before the first impeccable command on a project, write or reconcile the project's `PRODUCT.md` from `.vital/positioning.md` and `.vital/brand.md` (`${CLAUDE_PLUGIN_ROOT}/skills/design-brief/references/product-md.md`), so impeccable starts from the same story instead of interviewing the founder again.
- Vital's `design` agent sets direction with the dimensions above and produces build-ready specs; impeccable executes the craft when installed, and Adobe Express/Adobe produces the final pixels.
- Impeccable is a companion, not a dependency: Vital's design still works without it, applying these principles by hand. When a founder needs a full existing-site redesign, that is impeccable's own domain — hand it off there rather than doing site migration inside Vital.

## 6. What impeccable sends, for founders who need to know

Impeccable runs on the founder's machine, but it is not entirely offline. Tell the founder before an embargoed or confidential launch:

- **Telemetry is on by default.** Starting a new design fetches visual directions from impeccable.style and, with telemetry on, records anonymously which directions were shown and which was picked.
- **Signed in, results are saved.** When the founder is signed in to an impeccable account, critiques and detector results are saved there. Uploading DESIGN.md is off until they turn it on.
- **Not sent, per impeccable's documentation:** project name, files, code, and PRODUCT.md.
- **To turn it off** for the project: `"telemetry": false` in `.impeccable/config.json`, or `DO_NOT_TRACK=1` in the environment. With telemetry off, new designs get no catalog directions. A founder whose pages are under embargo may prefer to stay signed out.

Vital does not change these settings itself; the founder decides. Impeccable's privacy page has the full list.

*Impeccable is an independent open-source project (Apache-2.0). Vital adopts its principles and defers to its tooling when present; it does not vendor or modify impeccable.*
