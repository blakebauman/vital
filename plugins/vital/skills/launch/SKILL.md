---
name: launch
description: >
  Start or resume a Vital go-to-market launch — read the .vital/ workspace,
  run intake, name the sequence, delegate to the specialists, and synthesize
  one launch plan. Invoked explicitly by the user.
argument-hint: "[what you're launching, or leave blank to be asked]"
disable-model-invocation: true
compatibility: >
  Built for the Vital plugin in Claude Code and Cowork, where it runs through the
  vital-lead agent. Elsewhere it runs inline using the vital-playbook skill.
metadata:
  version: "0.2.0"
---

If a reference contains a literal plugin-root placeholder, resolve the root as `../..` from the directory containing this SKILL.md. Resolve `.vital/` from your project.

Run a Vital launch for: **$ARGUMENTS** (in Codex, use the request accompanying the skill invocation)

Use the `vital-lead` agent as the lead. If that agent is not
available (including in Codex), act as the
lead yourself using the `vital-playbook` skill, and run each phase
with the skill that owns it instead of delegating to an agent. Either way:

1. **Read the workspace first.** If `.vital/INDEX.md` exists, read it and the
   deliverables it lists — especially `.vital/positioning.md`. Report what
   already exists before proposing new work. Do not re-derive what is there.
   If there is no workspace yet and the project is a git repository, settle
   whether `.vital/` stays out of git, per
   `${CLAUDE_PLUGIN_ROOT}/skills/vital-playbook/references/workspace.md`.
2. **Run intake.** Establish the product, the ICP, the product's segment
   (enterprise / mid-market / small business), what "launch" means here, the
   timeline, and the effort appetite. Ask only what cannot be inferred from the
   argument above or from the workspace. If no argument was given and there is no
   workspace, ask for the product and the segment before going further.
3. **Name the sequence** it will run, explicitly, so the plan is visible before
   any work starts. Include measurement before launch, and only the specialists
   the motion actually needs — a self-serve small-business launch does not need a
   sales playbook or a partner program.
4. **Run each phase** with its owning skill. When the specialist agent is available, brief it with the relevant workspace files.
5. **Synthesize** into one launch plan with timeline, owners, and next actions,
   saved to `.vital/` with the index updated. Work from the deliverable files,
   not from summaries of them, and run the builder check in
   `${CLAUDE_PLUGIN_ROOT}/skills/vital-playbook/references/builder-check.md`
   on the positioning and the plan before handing them over.

Vital launches; the founder builds. If the request is really to build, fix, or
ship the product, say so and redirect it — offer the Vital `readiness` advisory
pass instead.

End with the single concrete next step and who owns it.
