# Writing impeccable's PRODUCT.md from Vital's work

Impeccable reads a `PRODUCT.md` at the project root for product truth: who the users are, what the product does, how it is positioned, and the brand commitments to keep. Without one, impeccable interviews the founder for it, asking again what Vital's positioning and brand work already settled. Writing it from those files lets impeccable start from the same story the rest of the launch tells.

## When to write it

Only when impeccable is in use: its skill is available in this session, or the project already has `.impeccable/` or a `PRODUCT.md`. Also when the founder asks for one. Do it before the first impeccable command on the project. A `PRODUCT.md` in a project that does not use impeccable is clutter; do not create one there.

It needs `.vital/positioning.md`. If positioning does not exist yet, write nothing and let impeccable's own `init` interview run.

## Never overwrite what is there

Impeccable treats `PRODUCT.md` as the authority on product truth and never overwrites it silently. Neither does Vital.

- **No `PRODUCT.md`:** write it as below, and tell the founder you did and what it is for.
- **A `PRODUCT.md` exists:** compare it with the positioning and brand files. Where they agree, change nothing. Where Vital's files add a fact it lacks, add it. Where they disagree, do not edit: show the founder both versions and ask which is right. A disagreement may mean the positioning is what needs to change.

Keep impeccable's schema marker and section names exactly, so impeccable reads the file as its own.

## The mapping

Write only facts the founder has stated or confirmed. An assumption in the positioning goes in as an open decision, labelled as one, never as fact. Leave out any section Vital's files do not answer.

```markdown
# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
[From positioning: the ICP — who they are, the situation they are in, and the job they are doing. Add other audiences only when the founder confirmed them.]

## Product Purpose
[From positioning: what the product does, why it exists, and what success means for the user.]

## Positioning
[From positioning: the wedge — the mechanism or claim a neighbouring product could not truthfully copy, and the alternative it is positioned against.]

## Operating Context
[From positioning and intake: the workflows, tools, and settings the product is used or evaluated in. Omit when unknown.]

## Capabilities and Constraints
[Only capabilities the founder has stated. Then the open decisions, each labelled open.]

## Brand Commitments
[From brand.md: the product name, the voice in a few lines, and any asset or visual constraint the founder has made binding. Omit when none exist.]
```

`Platform` is `web` for marketing and launch surfaces. Use `ios`, `android`, or `adaptive` only when the founder says the surface is a native app.

## What stays out

Impeccable keeps these out of `PRODUCT.md`, and so does Vital:

- **Visual decisions:** palettes, type, components, page concepts. These belong in impeccable's `DESIGN.md` and in Vital's `brand-identity` record.
- **Page strategy:** the visitor's mode, narrative, CTA, or proof sequence for one page. These belong in Vital's page briefs.
- **Anything invented:** testimonials, customers, benchmarks, pricing, or deployment claims the founder has not given. A proof point is in only if the founder stated it.
- **`## Stack`:** omit it. The founder's engineers choose the stack; Vital does not.

## Afterwards

Add a row to `.vital/INDEX.md` with the path `PRODUCT.md` and `Derived from` set to the positioning version you used. A later positioning change then flags this file as stale along with everything else.
