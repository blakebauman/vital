# Brief format

## Page brief — `.vital/design/briefs/<page>.md`

Use every heading, in this order. A part with nothing known yet keeps its heading and holds an `[OPEN: …]` marker.

```markdown
# Pricing — page brief

Status: draft · Updated: 2026-01-15 · Positioning: 2026-01-08 · Brand: 2026-01-12

## Job
One sentence: what a visitor does or believes after this page that they did not before. One outcome only: if the sentence needs "and", the page has two jobs, so keep the one a visitor must leave with and make the other a section.

## Reader
Who arrives, where they came from, what they already know, and what would make them leave.

## Messages
1. The most important thing — (positioning: "…")
2. The second — (brand: value pillar 2)
3. The third, if there is one

## Actions
- Primary: label → destination
- Secondary: label → destination (who it is for)

## Tone
One or two lines on how the voice in .vital/brand.md applies on this page in particular.

## Sections
1. hero — why it is first
2. proof — what doubt it answers
3. …

## Copy
### 1. hero
Headline: …
Subhead: …
Button: …

### 2. proof
Heading: …
Body: …
[OPEN: two customer names with permission to publish — client's head of sales]

## Proof
| Claim on this page | Evidence | Status |
| --- | --- | --- |
| "Set up in a day" | onboarding data, Q4 | confirmed by client |
| "Trusted by banks" | — | OPEN |

## Imagery
What each image must show and why; never "a nice hero image".

## Open items
- What is needed — who has it — which section waits on it
```

### Rules for the parts

- **Job.** If you need "and" to write it, the page has two jobs. Split it or pick one. "A visitor understands how onboarding works and books a call" is two: the job is "a visitor books a call", and how onboarding works is a section that earns it. Two outcomes joined by a comma, "then", or "whether… and which…" are still two.
- **Reader.** A real arrival, not a persona summary: "an IT manager sent the link by a colleague, checking whether this passes security review" beats "technical decision-makers".
- **Messages.** Ranked. The first message must be legible in the first screen of the page; if the section order buries it, fix the order.
- **Sections.** Each section names the question in the reader's head that it answers. Cut a section that answers no question.
- **Copy.** Final words, at the length they will run. Headlines carry the message; they are not labels ("Features") or slogans that could sit on any competitor's page.
- **Proof.** Every factual claim in the copy appears in this table. A claim with no evidence is `OPEN` and the copy that makes it is marked in place.
- **Imagery.** Direction only. Briefs do not choose colours, type, or layout.

### The `[OPEN]` marker

`[OPEN: what is needed — who has it]`, written in the copy at the exact place the missing thing belongs, and repeated in Open items. Later stages render the marker visibly; they do not replace it with sample content.

## Site map — `.vital/design/briefs/_site.md`

```markdown
# Site map

Status: draft · Updated: 2026-01-15

## Pages
| Page | File | Job | Release |
| --- | --- | --- | --- |
| Home | home.md | … | launch |
| Pricing | pricing.md | … | launch |
| Security | security.md | … | after launch |

## Navigation
Header: Product · Pricing · Security · [Start free]
Footer: …

## First visit
The route a new visitor from the main launch channel takes, page by page, and where they convert.

## Shared sections
| Section | Owned by | Appears on | Variation allowed |
| --- | --- | --- | --- |
| proof strip | home.md | home, pricing | none |
| pricing summary | pricing.md | home, pricing | home shows two tiers only |
```

A shared section's copy lives only in the owning brief. Other briefs list the section under Sections and write `Copy: see <owner>.md` under Copy.
