---
name: positioning
description: >
  Positioning, ICP, product-market-fit framing, and the core narrative
  everything else ladders up to. For "how do I position this", "who is this
  for", "ICP", "what makes us different", "positioning statement".
metadata:
  version: "0.1.0"
---

If a reference contains a literal plugin-root placeholder, resolve the root as `../..` from the directory containing this SKILL.md. Resolve `.vital/` from your project.

Develop sharp, honest positioning that every other launch discipline will build on. Work through the sections below in order. Anchor on the customer and their alternatives, not the product's feature list.

**Workspace.** Read `.vital/INDEX.md` and the deliverables it lists that this work depends on (always `.vital/positioning.md`) before generating; write your output back and update the index. Protocol: `${CLAUDE_PLUGIN_ROOT}/skills/vital-playbook/references/workspace.md`.

## 1. Intake

Establish these four points, from the founder's message, the workspace, and prior work:

- What the product does, concretely, in one sentence.
- Who it is for and what problem it solves for them.
- What those people use today instead (including "do nothing").
- Any traction, feedback, or usage signals that already exist.

Draft first. When a point is missing, infer it, write the assumption into the document where the founder will see it, and deliver the full positioning for them to correct. A founder who is "not sure who it's for" is asking you to commit to an answer, not to be asked the question back. Hold the deliverable for an interview only when the founder asks to talk it through, or when you cannot tell what the product does.

Drafting first is not agreeing first. Inferring a missing fact is different from inventing a strength: never present a differentiator, a capability, or a proof point the founder has not stated as if it were fact, and never write a number or a quote into a proof slot, even as a labelled guess. When the founder asks for a claim, an audience, or evidence the facts do not support, say so at the top of the reply, give the reason as it applies to their case, and keep the document honest. When they tell you the product is at parity, write that there is no wedge yet and what would create one. When they have simply not said what is different, still name the wedge as a situation (who, at what moment, against which alternative) and state what must be true of the product for it to hold, as an assumption for them to confirm. A draft that fails its own pressure test is delivered labelled not ready; it is never handed over as finished.

**Check what the product does before promising it.** When its docs or source are in reach, look up every capability you plan to put in the wedge or the positioning statement. A README or the founder's summary says what the product is for; the reference docs and code say where it stops. For each capability, look for the limit: what is off by default, what it excludes, what it needs first. Then check the combination. A wedge is usually two or three features together, and features that each work can still exclude one another. Read only; never run or change the product. Position on what survives, and tell the founder at the top of the reply which claim failed and why. Without access, mark the capabilities unverified and name the one the wedge depends on most.

For that interview, use the `brainstorming` skill from the superpowers plugin when it is available, and take only its questioning. Its approval gate, design document, and implementation plan do not apply here: once the four points are established, carry on with the sections below and write `.vital/positioning.md`. When it is not available, ask the questions yourself, only the ones still open.

Tailor depth and framing to the **product's segment** (enterprise / mid-market / small business) — see `${CLAUDE_PLUGIN_ROOT}/skills/vital-playbook/references/segments.md`. For enterprise, separate the user, economic buyer, and champion and map the buying committee; for mid-market, center a primary buyer who is also a heavy user, mapping the small committee (2–3) around them when they can block; for small business, nail one persona and one job.

## 2. ICP definition

Define the ideal customer profile — the segment that feels the pain most acutely and is easiest to reach:

- Who they are (role, company type/size, or consumer segment).
- The trigger that makes them look for a solution now.
- The alternatives they currently use and why those fall short.
- Where they are reachable (channels, communities, search terms).

Prefer a narrow, specific beachhead over a broad "anyone who…". Win the beachhead first, and say what choosing it gives up or risks, not only why it is attractive.

## 3. Competitive frame

Identify the real competitive set — direct products, adjacent tools, manual workarounds, and the status quo. For each, state the position they occupy in the customer's mind. Then find the **wedge**: the narrow place where this product is clearly the best choice. Position against the true alternative, which is often inertia.

## 4. Positioning statement

Write a positioning statement in this shape, then also as one natural sentence:

> For [ICP] who [need/trigger], [product] is a [category] that [key benefit]. Unlike [primary alternative], [product] [key differentiator].

The category choice is a strategic decision — the frame you claim shapes who you are compared to. Choose it deliberately, and say what the label you chose costs: who it puts the product beside, and on what terms.

## 5. Product-market-fit framing

State the value hypothesis (who gets what value, and why it is a must-have not a nice-to-have), the "very disappointed" test, and the two or three signals that would prove fit is real.

## 6. Narrative

Write a one-paragraph narrative — the throughline story that makes the positioning land emotionally: the shift in the world, the tension it creates for the customer, and how the product resolves it.

## 7. Pressure test

State the single strongest argument against this positioning and answer it honestly. If you cannot answer it, the positioning needs work — say so.

## Output

Deliver: ICP definition, competitive frame with the wedge named, the positioning statement (both forms), PMF framing, and the narrative paragraph. Add a short claims list for the specialists who write from this: what they can say, what they must not, and the limit behind each. Be concrete — name real competitors and real segments. Strike empty adjectives ("innovative", "seamless", "next-generation"). For a deeper competitor pass, use the `competitive-teardown` skill. Save the final positioning to `.vital/positioning.md` so brand, GTM, marketing, and PR can build on it.
