# Prototype guide

## File

- One HTML file per variant: `.vital/design/prototypes/<page>-a.html`, `-b.html`, `-c.html`. After the founder chooses, the surviving file keeps its name; do not rename it to "final".
- Everything inline: one `<style>` block, no framework, no build step. Script only where a state must be shown (a menu opening, a pricing toggle), and then a few lines of plain JavaScript.
- No outside requests of any kind: no font services, CDNs, analytics, or hotlinked images. The file must look the same opened from disk with no network.
- The first lines are a comment recording the page, the variant and the question it tests, the brief and brand record dates it was built from, and any assumption the founder accepted.

## Tokens

Declare the brand record once, as custom properties named for its roles, and use nothing else:

```css
:root {
  --ground: #F6F3EC;  --surface: #ECE7DB;
  --ink: #1D1B16;     --quiet: #6B665A;
  --accent: #B4441C;  --signal: #8A1F1F;
  --font-display: "Brand Display", Georgia, serif;
  --font-body: "Brand Text", system-ui, sans-serif;
  --step-1: 8px; --step-2: 16px; --step-3: 24px; --step-4: 40px; --step-5: 64px; --step-6: 104px;
  --radius: 4px;
}
```

- A raw hex value, pixel size, or font name anywhere outside `:root` is a defect.
- If the page needs a value the record lacks (a hover state, a second surface), derive it from an existing role, declare it in `:root` with a comment, and list it in `NOTES.md` as a proposed addition to the record.
- Where the record marks a value `proposed`, say so in the file's opening comment.

## Fonts

Name the brand family first in the stack, then the fallback the record gives. The prototype does not download fonts. If the family is not installed on the viewer's machine the fallback shows; state that when you hand over the file, and list the font files the engineers must license and host.

## Structure and layout

- Keep the wireframe's sections, order, and `data-section` / `data-job` / `data-shared` attributes. A structural change is raised with the founder and made in the brief first.
- Use semantic elements: one `<h1>`, headings in order, `<nav>`, `<main>`, `<footer>`, real `<button>` and `<a>` elements.
- Design the narrow layout as carefully as the wide one. Check 360px, 768px, and 1440px. Nothing scrolls sideways.
- Spacing comes from the step scale. Let the first screen carry the brief's first message and primary action with room around them.

## Copy

Paste the brief's copy exactly. Do not tighten a headline to fit a layout; change the layout, or raise the copy with the founder. `[OPEN: …]` markers render in place, clearly outlined, with their text.

## Imagery

- Default: a placeholder block at the true proportions, filled with `--surface`, labelled with the direction from the brief ("Product screen: weekly schedule, 16:10").
- Use a real image only when the founder has put the file in the project; reference it by relative path and record it in the hand-off.
- No stock photography pulled from the web, no hotlinks, no generated images, and no handling of anyone's API credentials.
- Customer logos appear only for customers the brief's Proof table marks as confirmed.

## Access

- Text contrast 4.5:1, large text and interface elements 3:1, measured on the actual pairs used.
- A visible focus state on every interactive element; the page is usable by keyboard alone.
- Every meaningful image placeholder has `alt` text saying what the final image will show.
- Motion is limited to short transitions on state changes and is removed under `prefers-reduced-motion`.

## What a prototype leaves out

- Working forms. Show the fields and the button; describe submission, validation, and bot protection in the hand-off.
- Tracking, cookie banners, and consent logic. Note where the measurement plan expects events.
- Content management, routing, and anything that needs a server.
- Pages nobody asked for.

## `NOTES.md`

One file for the track, `.vital/design/prototypes/NOTES.md`:

```markdown
## home

Variants: a (proof above the fold) · b (product screen leads)
Question tested: does a buyer need to see who else uses it before what it does?

| Round | Date | Asked for | Changed | Review |
| --- | --- | --- | --- | --- |
| 1 | 2026-01-20 | first showing | — | a: 5/5 · b: 4/5 (contrast on quiet text, fixed) |
| 2 | 2026-01-22 | chose a; shorter hero | hero copy changed in brief, then page | 5/5 |

Status: approved 2026-01-23 by <approver name or role>

### Hand-off
…
```
