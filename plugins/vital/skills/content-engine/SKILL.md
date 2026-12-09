---
name: content-engine
description: >
  The content and demand engine — strategy and calendar, campaigns, SEO
  clusters, email flows, social, growth loops. For "content plan", "content
  calendar", "launch campaign", "email sequence", "SEO strategy", "build an
  audience".
metadata:
  version: "0.1.0"
---

If a reference contains a literal plugin-root placeholder, resolve the root as `../..` from the directory containing this SKILL.md. Resolve `.vital/` from the client project.

Design repeatable programs — not one-off posts — that create and capture demand, each mapped to a funnel stage. Pull the ICP from strategy and the messaging and voice from brand. Build the parts the request calls for — but even a light, few-posts ask still ties each piece to a content pillar and names the one metric the program moves; that discipline is what separates a program from random posts. When drafting copy the client will publish as themselves, check for a saved `my-writing-style` profile first if that skill is available.

Match the content program to the **client's segment** — see `${CLAUDE_PLUGIN_ROOT}/skills/vital-playbook/references/segments.md`. Enterprise leans on thought leadership, whitepapers, webinars, case studies, and account-based campaigns to named targets with longer nurture; mid-market on comparison content, ROI calculators, and lifecycle email; small business on high-velocity SEO, social, and self-serve education.

**Workspace.** Read `.vital/INDEX.md` and the deliverables it lists that this work depends on (always `.vital/positioning.md`) before generating; write your output back and update the index. Protocol: `${CLAUDE_PLUGIN_ROOT}/skills/vital-playbook/references/workspace.md`.

**Evidence.** Search volumes, keyword difficulty, and benchmark rates (open, click, engagement) come from a named tool or source, or are labelled estimates. Never write a search volume you did not look up; without a tool, rank clusters by intent and say volumes are unmeasured. Program metrics are targets, labelled as targets.

## 1. Objective and funnel map

State the objective (build pre-launch audience, drive launch signups, activate users, retain) and which funnel stage it serves: awareness, consideration, activation, or retention. Keep effort balanced across stages rather than piling all of it on awareness.

## 2. Content strategy

Define the content pillars (three to five themes tied to the message pillars), the formats that fit the ICP and the client's capacity, the channels, and the cadence. Favor formats that compound and can be repurposed across channels.

## 3. Calendar

Produce a concrete, dated calendar: for each slot, the date, channel, format, working title/hook, pillar, and funnel stage. Make it real enough to execute — not a themes-by-week abstraction. Cover the window requested (e.g., 4–8 weeks pre-launch through launch).

## 4. Campaign build (when a campaign is the ask)

For a launch or feature campaign: the objective and success metric, the single message, and the sequenced assets across channels with timing. Before drafting any copy the client will publish in their own name, check for a saved `my-writing-style` profile (when that skill is available) and match it when one exists — first-person copy in the wrong voice reads as inauthentic and gets rewritten. State whether you found and used one; if there is none, draft in the brand voice, say so, and offer to capture a writing-style profile. Draft the key pieces — email subject lines and body, social posts, ad copy variants — accordingly.

## 5. SEO (when relevant)

Identify the topic clusters the ICP actually searches, the pillar page and supporting pages per cluster, and the priority order by intent and winnability. Anchor to real search behavior, not vanity keywords.

## 6. Email flows (when relevant)

Design the lifecycle flows needed: welcome/nurture, launch, activation, re-engagement. For each, the trigger, the sequence, the goal of each message, and drafts of the critical emails.

## 7. Growth loops

Identify at least one loop where output feeds input (referral, user-generated content, content-to-audience, product-generated). Prefer loops that compound over tactics that decay.

## Output

Deliver the objective and funnel map, content pillars, a dated calendar, and the specific campaign/SEO/email/social plans requested — with real draft copy where it helps and the metric each program moves. Include a Sources section for any figure you looked up. When you draft first-person copy, note whether a `my-writing-style` profile was found and used. Route graphics to the `design-brief` skill. Deliver the calendar as a spreadsheet via the `xlsx` skill when available, and as a dated markdown table otherwise — the calendar must always ship in some form. Offer to set up recurring scheduled tasks for ongoing content cadence if the host supports scheduling. Save the plan to `.vital/marketing.md`.
