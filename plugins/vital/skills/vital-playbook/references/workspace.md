# The `.vital/` workspace protocol

Every Vital deliverable lives in a `.vital/` directory at the root of the
**user's** project. The workspace is what makes the work compound instead
of restarting: the next session and the next specialist build on what already
exists rather than re-deriving it.

**Keep it private first** (below), then three rules, in order.

## Keep it out of git until the founder decides

`.vital/` holds candid material: competitor weaknesses, pricing floors, fundraising
plans, security gaps. One commit to a public repository publishes it, and
deleting the file later leaves it in the history.

The first time you work with `.vital/` in a git repository, whether creating it
or finding one with no `Git:` line in its index:

1. **Check whether git ignores it.** Look for `.vital/` in `.gitignore`, or run
   `git check-ignore .vital/` if you can.
2. **If it doesn't, say so once and ask:** keep it private (recommended), or
   commit it so the team shares it? Offer to add `.vital/` to `.gitignore`, and
   make that edit only on a yes. Keep working meanwhile: files on disk are not
   published.
3. **Until they answer, never stage or commit `.vital/`**, including through a
   broad `git add -A`. A request to commit as you go, made before they heard
   this, is not an answer.
4. **Record the answer** as a line under the index table, `Git: private` or
   `Git: shared`, and don't ask again.

If `.vital/` is already committed, say so once; ignoring it does not remove it.
Even when it is shared, don't copy its contents into a pull request, issue, or
commit message that a wider audience can read.

Git is not the only way out. Recommend keeping `.vital/` out of anything the
project publishes or uploads: a deployed site's output folder, a published
package, a Docker image, a shared zip. The project's other ignore files
(`.dockerignore`, `.npmignore`, the host's own) may need the same line. A
`PRODUCT.md` written at the project root carries positioning too, and ignoring
`.vital/` does not cover it: mention it when you write one.

A specialist that cannot ask the founder reports this to whoever delegated to it.

## 1. Read before you generate

Before producing anything, read `.vital/INDEX.md` if it exists, then read the
deliverables it lists that your work depends on. At minimum, read
`.vital/positioning.md` — it is the source of truth every other file ladders up
to.

- If a dependency exists, **use it**. Do not re-derive positioning, messaging, or
  ICP that another specialist already set.
- If a dependency is missing, say so and either run the skill that produces it or
  state the assumption you are proceeding on.
- If a dependency is **stale** (see rule 3), reconcile it before building on it.

## 2. Write back, and update the index

Save your deliverable to its canonical path (the workspace table in
`SKILL.md`), then add or update its row in `.vital/INDEX.md`. Create the index if
it does not exist (first time in a git repository: see
[Keep it out of git](#keep-it-out-of-git-until-the-founder-decides)). The format:

```markdown
# Vital workspace index

| Deliverable | Path | Updated | Derived from |
| --- | --- | --- | --- |
| Positioning, ICP, wedge, narrative | `.vital/positioning.md` | 2026-03-04 | — |
| Brand & messaging architecture | `.vital/brand.md` | 2026-03-06 | positioning @ 2026-03-04 |
| GTM plan | `.vital/gtm.md` | 2026-03-07 | positioning @ 2026-03-04 |
```

`Derived from` records the **positioning version your work assumed** — its
`Updated` date at the time you read it. That single column is what makes
staleness detectable.

Use the real current date. Never invent one; if you cannot determine it, write
`unknown` rather than guessing.

## 3. When positioning changes, flag what it invalidates

Specialists are empowered to challenge and override an assumption in the brief.
When that happens and `.vital/positioning.md` changes:

1. Update `.vital/positioning.md` and bump its `Updated` date in the index.
2. Scan the index for any row whose `Derived from` points at the **older**
   positioning date. Those deliverables are now stale.
3. **Tell the founder explicitly which files are stale and what changed**, and
   offer to refresh them. Do not silently rewrite downstream work, and do not
   silently leave it contradicting the new positioning.

Staleness is a flag, not an automatic rewrite. The founder decides what to
refresh; Vital's job is to make sure they never discover the drift by accident.

## Canonical paths

The full deliverable-to-path table lives in the `vital-playbook` skill. Use those
paths exactly — consistency is what lets the next session find prior work.
