# Brand profile — the record

One file, `.vital/design/brand-profile.json`. It is the only place visual values are defined; the brand board, wireframes, and prototypes read from it.

## Shape

```json
{
  "status": "draft",
  "updated": "2026-01-15",
  "derived_from": { "positioning": "2026-01-08", "brand": "2026-01-12" },
  "sources": [
    { "id": "site", "kind": "site", "ref": "https://example.com/", "read_on": "2026-01-15",
      "limits": "markup and CSS only; rendered layout unverified" }
  ],
  "color": {
    "selection": "chosen",
    "roles": [
      { "role": "ground", "hex": "#F6F3EC", "use": "page background", "origin": "observed", "source": "site" },
      { "role": "ink", "hex": "#1D1B16", "use": "body text", "origin": "observed", "source": "site" },
      { "role": "accent", "hex": "#B4441C", "use": "primary action", "origin": "proposed", "source": null }
    ],
    "contrast": [
      { "pair": ["ink", "ground"], "ratio": 15.5, "clears": "body text" }
    ],
    "candidates": [],
    "rejected": [
      { "summary": "cool grey ground, blue accent", "reason": "matches two named competitors" }
    ]
  },
  "type": {
    "display": { "family": "", "fallback": "", "weights": [], "origin": "", "source": "", "licence": "" },
    "body": { "family": "", "fallback": "", "weights": [], "origin": "", "source": "", "licence": "" },
    "scale": [ { "step": "h1", "size_px": 56, "line_height": 1.05 } ]
  },
  "logo": { "files": [], "clear_space": "", "minimum_size": "", "never": [], "origin": "", "source": "" },
  "shape": { "radius_px": null, "border": "", "elevation": "", "origin": "", "source": "" },
  "spacing": { "base_px": 8, "steps": [8, 16, 24, 40, 64, 104], "origin": "", "source": "" },
  "motifs": [ { "name": "", "description": "", "origin": "", "source": "" } ],
  "imagery": { "style": "", "subjects": [], "avoid": [], "origin": "", "source": "" },
  "open_questions": []
}
```

## Rules

1. **No value without an origin.** `origin` is `observed`, `stated`, or `proposed`. For the first two, `source` names an entry in `sources`. For `proposed`, `source` is `null`.
2. **Proposals never replace facts.** If the site uses one blue and you think another is better, keep the observed blue in its role and raise the alternative under `open_questions`.
3. **`unverified` is a limit on a source, not an origin.** Record it in that source's `limits` and repeat it in your summary to the founder.
4. **Status moves one way on the founder's word.** `draft` becomes `approved` only when the founder says so. Any later change to a role, family, or logo rule returns the record to `draft`.
5. **A pending palette is recorded as pending.** While the founder has not chosen between palette candidates, `color.selection` is `"pending"`, `color.candidates` holds all of them, and `color.roles` holds the one you recommend so the board and later stages have something to read. Each candidate carries `name`, `structure`, its own `roles` and `contrast`, one line each for `says` and `costs`, and `recommended` (true on exactly one). When the founder chooses, set `selection` to `"chosen"`, put the chosen roles in `color.roles`, empty `candidates`, and move the losers to `rejected`. A record with a pending selection cannot be `approved`.
6. **Dates are real.** `derived_from` carries the dates from `.vital/INDEX.md`; write `unknown` when there is none.

## Naming colour roles

Name a role for the job it does on the page, never for its hue or for a slot in a ramp. The working set:

| Role | Job |
| --- | --- |
| `ground` | the page background |
| `surface` | panels and cards that sit on the ground |
| `ink` | body text |
| `quiet` | secondary text, captions, rules |
| `accent` | the primary action and the one thing that must be seen |
| `signal` | status that needs attention (error, warning), kept apart from `accent` |

Add a role only when a page needs a job none of these does, and give it a `use`. A record with more than eight roles is usually a palette nobody has decided on.

## Type

- Record the family the founder actually uses, the fallback that is closest in width and x-height, and the weights in use.
- `licence` states what the founder told you about their right to use the face on the web. If you do not know, write `unknown` and add an open question; do not assume a face found on a page is licensed for new work.
- The scale lists only the steps a page needs. Six is plenty.

## Logo

List the files the founder supplied, by path. Record clear space, minimum size, and the "never" list (stretching, recolouring, placing on a busy image) as the founder states them. With no supplied files, `files` is empty and the board shows a labelled box where the mark goes.
