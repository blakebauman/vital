# Wireframe guide

## What a wireframe may contain

| Allowed | Not allowed |
| --- | --- |
| Five greys (below) | Any hue, including for links or buttons |
| The system typeface | The brand typeface, or any web font |
| Boxes, rules, and text | Logo artwork, photographs, icons, illustration |
| Real headlines and button labels | Invented copy, or sample text standing in for an `[OPEN]` marker |
| Size and weight to show hierarchy | Shadows, gradients, rounded "card" styling, motion |

The greys:

| Use | Value |
| --- | --- |
| Page | `#FFFFFF` |
| Section block | `#F2F2F2` |
| Image or media placeholder | `#D9D9D9` |
| Text | `#595959` |
| Headings and the primary button | `#1A1A1A` |

The primary button is a solid dark box with its real label; a secondary action is an outlined box. That difference in weight is the only emphasis a wireframe needs.

Typeface: `font-family: system-ui, sans-serif`. Use three sizes at most (page heading, section heading, text).

## Page skeleton

- One centred column, 1200px at most, with generous vertical space between sections so each reads as a unit.
- Under 720px wide, everything stacks to one column in source order. Source order is the reading order; do not reorder with CSS.
- A thin bar at the top states the page name, the brief it came from, the date, and `draft` or `approved`.

## Section markup

Every section is a `<section>` with three attributes:

```html
<section data-section="proof" data-job="answers: who else trusts this?" data-shared="home">
  …
</section>
```

- `data-section` — the section's name, exactly as in the brief's Sections list.
- `data-job` — the reader's question it answers.
- `data-shared` — present only on shared sections; its value is the page whose brief owns the copy.

Prototypes keep these attributes unchanged, which lets a later structural change be traced to the page it affects.

## Annotations

Each section has a numbered marker in its top corner and a matching note. On a wide screen the notes sit in a margin column to the right of the page; on a narrow screen each note follows its section.

A note has two lines:

1. **Why it is here** — the reader's question, in their words.
2. **Why it is here in the order** — what the reader needs to have seen first, or what this sets up.

Add a third line only for a decision you want the founder to make ("could move above pricing if most visitors arrive from ads").

Notes are styled apart from the page content (smaller, with a left rule) so nobody mistakes them for copy.

## Placeholders

- **Images:** a `#D9D9D9` box at the intended proportions, with a centred label: what the image shows, and the ratio. "Product screen: the weekly schedule view, 16:10", never "image".
- **Logos and proof strips:** one box per logo, labelled with the customer name from the brief, or the brief's `[OPEN]` marker when names are not confirmed.
- **Forms:** labelled boxes for each field, in order, with the submit button. List the fields the brief names and no others.
- **Navigation:** the real labels from `_site.md`.

## Open items

An `[OPEN: …]` marker from the brief is shown where it falls, in a dashed outline, with its text intact. Do not hide it and do not fill it.

## Showing a proposed change

When you think the order in the brief is wrong, build the wireframe in the brief's order and describe the alternative in a note at the top of the file, with the reason. If the founder agrees, the brief changes first, then the wireframe.
