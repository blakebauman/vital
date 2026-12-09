# Critique rubric

Run this on every variant before the founder sees it, and again after every round of changes. Use it whenever impeccable's own critique is not available, and tell the founder which one you used.

Each check is pass or fail, with the evidence written down. Fix a fail before showing the page. If you cannot fix it (the cause is in the brief or the brand record), show the page with the failure stated plainly.

## 1. The message lands

Open the page at 1440px and at 360px and read only the first screen.

- The brief's first-ranked message is there, in the brief's words.
- A stranger could say what the product is and who it is for.
- The primary action is visible and is the most prominent thing after the headline.

Fail if any of the three needs a scroll.

## 2. The hierarchy matches the brief

Read the page as headings alone, top to bottom.

- The order tells the brief's story without the body copy.
- Sizes follow importance: nothing outranks the `<h1>`, and no two neighbouring sections compete at the same weight.
- There is exactly one primary action style, and it is used only for the brief's primary action.

## 3. It is the founder's brand, and only that

- Every colour, family, spacing step, and radius in the file is a token from `:root`; search for raw hex values and pixel sizes outside it.
- Every token traces to the brand record, or is listed in `NOTES.md` as a proposed addition.
- The logo follows the record's clear-space and "never" rules.

## 4. It could not be anyone else's page

Swap the logo for a competitor's in your head. If the page still works, it fails.

- No machine-default look: a cyan-to-purple or purple-to-blue gradient, a frosted-glass hero panel, a default system or Inter display face chosen by nobody, identical three-up icon cards carrying the whole page.
- At least one decision on the page comes from this product's positioning and would be wrong for a competitor. Name it.
- No invented proof: every logo, quote, and number is confirmed in the brief's Proof table or is a visible `[OPEN]` marker.

## 5. It holds up

- Contrast: 4.5:1 for text, 3:1 for large text and interface elements, measured on the pairs actually used.
- At 360px nothing overflows, overlaps, or shrinks below a readable size, and tap targets are at least 44px.
- Tab through the page: every control is reachable, in order, with a visible focus state.
- The file makes no outside requests and looks the same with the network off.

## Reporting

Give the founder one line per variant: the count of checks passed, what you fixed before showing, and anything still failing with its cause. Record the same line in `NOTES.md` for the round.

A variant that passes all five is ready to be judged. It is not thereby approved; only the founder approves.
