# Builder check

Run this on `.vital/positioning.md` once it is drafted, and on the synthesized launch plan, before the founder sees either. It finds the gaps a reader would have to guess at, which the author cannot see because the author already knows the answers.

## How to run it

1. **Open the file yourself first.** Confirm the deliverable exists at its `.vital/` path and says what the specialist reported. A specialist's summary is not the deliverable; if they disagree, the file wins and the specialist fixes it.
2. **Hand it to a fresh reader.** Start a general-purpose subagent with the prompt below. Give it the file path and nothing else: no brief, no conversation, no summary of what the document means. The point is that it knows only what the document says.
3. **If you cannot start a subagent** (for example, you are already running as one), do the check yourself in a separate pass: reread only the file, as the reader in the prompt, and tell the founder this was a self-check, not an independent one.
4. **Act on what comes back.** For each question, either answer it in the document, or ask the founder when only they know the answer. Drop questions the document already answers. Do not hand over the list itself as a deliverable.

Run it once per deliverable per version. A second round is only for a rewrite.

## The prompt

Fill in the reader and the path.

```
You are [READER, e.g. "a VP Marketing at a mid-market SaaS company",
"a seed-stage founder's first sales hire"]. You have been handed the
document below and asked to run the launch it describes. You cannot talk
to the people who wrote it.

Read [ABSOLUTE PATH TO THE FILE].

Report only the questions you would still need answered before you could
act on this well: places where you would have to guess, and a wrong guess
would matter. For each, give the question and why the answer changes what
you would do. Rank them by importance.

Also list any number or claim the document presents as fact without saying
where it came from.

Skip anything the document leaves to your judgement, anything you could
reasonably decide yourself, and wording nitpicks.

If nothing important is left, say "nothing important left".
```

Pick the reader the deliverable is for: whoever will act on it, at the product's segment. Positioning goes to the person who will write the messaging; the launch plan goes to the person who will run launch week.
