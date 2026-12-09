# Choosing a palette

Use this when the founder has no palette, has part of one, or has one that fails contrast. The output is three candidates the founder can choose between, each defensible from the positioning. Candidates are built here, from the brief; they are not drawn from a stock list or from whatever is popular this season.

## 1. Write the colour brief

One sentence, four decisions, each tied to something in `.vital/positioning.md`:

- **Ground** — light, dark, or mid, and why (where the product is seen, how long a visitor reads).
- **Temperature** — warm, cool, or neutral.
- **Energy** — calm, steady, or loud.
- **Anchor** — one hue the identity is built around, with the reason. A colour the founder already owns (in the product, on the logo) wins unless it fails step 3.

Example: "Light, warm ground for long reading; steady; anchored on the rust already used in the product's status bar, because buyers know it from the app."

If you cannot justify the anchor from the positioning or an existing asset, stop and ask. An anchor chosen because it looks nice produces a palette nobody can defend later.

## 2. Build three candidates

Each candidate fills the six roles in the profile schema (`ground`, `surface`, `ink`, `quiet`, `accent`, `signal`). Make the three differ in structure, not in a few degrees of hue:

| Structure | How it is built | Suits |
| --- | --- | --- |
| **Tinted neutral + one accent** | Ground, surface, ink, and quiet all carry a little of the anchor's hue; the anchor itself appears only as `accent`. | Enterprise and anything read at length |
| **Two-hue** | Anchor as `accent`, with a second hue from across the wheel used sparingly for `signal` or one supporting surface. | Mid-market, products with a strong status language |
| **Committed ground** | The anchor, darkened or lightened, becomes the `ground`; `ink` and `accent` are chosen against it. | Small business, launch pages that need to be recognised in a feed |

Work in a perceptual space (OKLCH) so steps in lightness look even, then write the result as hex. Neutrals are tinted toward the anchor, never pure grey, and `ink` is never pure black.

## 3. Screen every candidate

Drop or repair a candidate that fails any of these, and say which check it failed.

- **Contrast.** `ink` on `ground` and on `surface` at 4.5:1 or better; `quiet` on `ground` at 4.5:1 if it carries text; `accent` at 3:1 against whatever it sits on, and text placed on `accent` at 4.5:1. Record the ratios in the profile.
- **Not colour alone.** `accent` and `signal` stay distinguishable to someone who cannot tell red from green. If they do not, plan a second cue (icon, weight, position) and note it.
- **Category sameness.** Look at the competitors named in `.vital/competitive.md` or the positioning. A candidate that would be mistaken for one of them is rejected, however good it looks.
- **Machine-default tells.** No cyan-to-purple or purple-to-blue gradient, no neon accent on near-black as the whole idea. These read as generated and say nothing about the founder.
- **Existing assets.** The founder's logo must sit on `ground` and `surface` without a box drawn round it.

## 4. Present the choice

Show each candidate as swatches with role names, hex values, the two most important contrast ratios, and one line each for what it says and what it costs. Mark the one you recommend and why. Ask the founder to choose one, or to name what is wrong with all three.

Do not blend two candidates on request without re-running step 3 on the result.

## 5. Record it

Until the founder chooses, write all three to `color.candidates`, set `color.selection` to `"pending"`, and put the recommended candidate's roles in `color.roles`, so the board can show the choice and nothing is kept only in the conversation.

Once they choose, the chosen roles go in `color.roles` with `origin: "proposed"` until the founder approves the record, `color.selection` becomes `"chosen"`, and `color.candidates` is emptied. The two that lost go in `color.rejected` with a one-line reason, so the question is not reopened by accident.
