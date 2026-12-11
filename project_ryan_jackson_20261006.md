---
name: project-ryan-jackson-20261006
description: "2026-10-06 Ryan/Jackson 1:1 — Pick Up Where You Left Off cards should be gray (no color-coding was ever decided), chip/corner-radius cleanup before Constellation promotion, Projects-confirmation-card direction (Ryan favors structured card over markdown), inline suggested-prompts idea"
metadata:
  node_type: memory
  type: project
  originSessionId: a630411b-8ae7-4aa6-9567-aea8e328711c
  modified: 2026-10-06T16:51:05.678Z
---

Granola-style meeting transcript, "Ryan / Jackson," 2026-10-06. Ryan reviewing the Rowan gold-card work and chip work live for the first time this session.

## Big finding: "Pick Up Where You Left Off" cards should be plain gray, not color-coded — that idea was never actually decided or built
Ryan, verbatim: *"the dialed down one is the right one. It lights up when you hover over it. That makes sense... We never actually got this colored. There was like some idea out there to have different types of activity be different colors, but we never got that. So I think you just make them all gray for now unless we want to bring that idea back."*

**This resolves the open critique thread from earlier in this same session** (the "too much competing color" / gold-vs-green-signal concern raised when the Default/Hover/Active [[project_rowan_gold_components]] states were dropped into this row for demo purposes): the premise that these activity cards have a sanctioned per-type color scheme (green = new, gold = active/featured, etc.) was never real — it's an old, unrealized idea, not a shipped convention. **Correct direction per Ryan, right now: all "Pick Up Where You Left Off" cards use the gray, non-Rowan-styled card** (`Project Card — Non-Rowan (Gray) States`, `826:10068`, sibling to the gold `Rowan/Project Card (real variants)`, `826:10107` — both already exist side by side, built the same day as the original gold work) — **not** the gold variant-set at all. The gold treatment is reserved for genuinely Rowan-authored/suggested content (e.g. the "Suggested Project" cards Rowan surfaces inline), not for this general-activity dashboard row. Dropping the gold Default/Hover/Active demo states into this row (done earlier this session) was never the right component choice for this context — it was useful for proving the states exist, but the real fix is swapping this row to the gray card family, or reverting to gray for now and revisiting color-by-type only as a deliberate, later decision.

**Engineering context Ryan added**: this row's activity-type set is still growing — engineering already added a "continue conversation" activity type on their own, and more are expected. Treat this as an evolving taxonomy, not a fixed 3-type set.

## Confirmed as correct, minor cleanup only
- **Default (muted/"dialed down") state and Hover ("lights up") both read correctly** to Ryan — no concept-level issue, just needs finishing.
- **Corner radius inconsistency across states** — flagged as a real, visible inconsistency to fix before promotion. Jackson to note and fix.
- **Chips: content/behavior confirmed good as-is.** Icon color bug (chips rendering white instead of gray) and the icon-swap-resets-the-component-state bug are both **real, already-known issues to Ryan**, not something introduced this session — Jackson confirmed today's session already fixed the icon-color instance of it (see [[project_rowan_gold_components]] for the exact gotcha: swapping a nested icon instance can silently reset the parent variant-set instance back to its Default state, confirmed twice in one session, fix is to re-apply `setProperties({State: ...})` afterward and re-verify, not just trust the identity read).

## Process / path to shipping
Jackson: tighten up and make the variant sets internally consistent (corner radius, gray-vs-gold context correctness) → Ryan takes one more final pass → then move the components over to the real **"Rowan" page in Constellation** (the actual library, not Staging) — matches the established fork-then-promote pattern already documented in [[project_rowan_gold_components]] (detach, recreate as local component, eventually migrate into the real library file + publish). **Action: tag/link Ryan once the cards are in a better spot for final review** — his words: "whenever those cards are ready for final review, just tag me or send me the link."

## Sidecar placement shown, well received
Jackson showed the chips/cards mocked into an actual Sidecar context (vertically stacked) to preview how they'd read in that narrower layout. Ryan: "that looks good too" — no objection, no further design direction given beyond that.

## New idea, from Ryan's conversation with Paul: inline suggested-prompts on every Rowan response, not just the landing screen
Ryan wants to pursue showing auto-suggested follow-up prompts (the same `Rowan/Suggestion` chip mechanism used on the Welcome/landing screen) after **every** Rowan response in an ongoing conversation, not only as a landing-page "Try Asking" row. Not scoped/sized yet — a direction to carry forward, worth keeping the Suggestion chip component's construction flexible enough to drop into a chat-stream context, not just a landing-page swimlane.

## Projects-row-in-Rowan confirmation card — direction discussion (ties to [[project_rowan_projects_phase2_prd]])
Jackson raised the open design question from that PRD directly: when Rowan proposes creating/changing a Project (per PD-826/RWN-513's trust/confirmation model), should the confirmation surface read as a plain chip, or as a richer card-style treatment (the structured/gold-card direction already explored same-day in that PRD's memory)? Framed as: is a chip obvious enough that it opens a new page/window, and is a card easier to actually read through than inline prose.

**Note on attribution, flagged for caution:** Ryan initially guessed this was "the new card from Chris," Jackson corrected to "the new PRD, the projects row in PRD" — transcript doesn't make the author unambiguous. Given the exact subject matter (chat → propose Project creation with details → user confirms → opens Projects with those details populated) matches [[project_rowan_projects_phase2_prd]]'s PD-826/RWN-513 (Atanas "Nasko" Balevsky) precisely, treat this as the same PRD unless a different doc surfaces — but don't assert the author name from this transcript alone, it may be a mis-transcription.

**Ryan's direction, fairly clear:**
- He likes the custom/structured card treatment over a plain chip or default markdown list: *"I like having custom layout for that... I like the custom HTML visualization of any changes it's going to make. And if we need to classify those and give them icons and give them like order of information, we can do that for whatever's in scope."* This leans the open "markdown-realistic vs. structured card" question from [[project_rowan_projects_phase2_prd]] toward **pushing for the structured card**, not settling for the markdown-only MVP fallback that memory had flagged as the safer near-term bet.
- **Footer/CTA simplification suggested**: doesn't think a literal "Cancel" button is necessary — *"you don't even really need to cancel because you just like do nothing or continue chatting maybe."* Proposed something like a single **"Confirm and go to Project"** action, which could take up more visual weight/width than a small Confirm+Cancel pair.
- **New open question Jackson needs to explore, not resolved in the meeting**: should individual proposed changes be toggleable/editable before confirming (e.g. hide one change, flag something to rename instead of accepting as-given)? Ryan explicitly floated this ("I don't know if you were imagining these are like toggles, like you turn them on and off or edit them... I don't know what people will be asking anyways") without answering it — Jackson's own next step: "I'll play around with that a bit."

**Broader rationale Ryan gave for pushing toward visually-prominent, structured Rowan-action UI generally (not just Projects)**: real support-ticket evidence — users draw an AOI on the map, then ask Rowan (e.g.) for high-resolution archive imagery of that same area in text, and Rowan silently draws its **own** AOI behind the scenes that doesn't overlap the one already on screen, causing misdelivered orders. Ryan's conclusion: actions Rowan takes need to be visually prominent and structured, not buried in text/bullet lists, as a **general pattern** — this card-style direction should be built reusable across Projects, AOI-setting, and other Rowan actions, not as a one-off for Projects alone. Connects directly to the AOI-anchor confusion already tracked in [[project_rowan_poi_actions_build]] (the "Power-Ups vs. Rowan-suggestion cart conflict" and anchor-ambiguity work) — this is now real, cited user-harm evidence for that same problem class, not just a hypothetical design concern.

## How to apply going forward
1. Swap the "Pick Up Where You Left Off" row back to the gray non-Rowan card family (or revert the gold demo states) — gold does not belong in this context per Ryan.
2. Fix corner-radius consistency across Default/Hover/Active/Disabled before the next Ryan review.
3. Re-verify chip icon color and card variant-state integrity one more time before sending Ryan the link (both have had repeat regressions this session — see the gotcha in [[project_rowan_gold_components]]).
4. When ready, tag Ryan directly with the link for final review before promoting into the real Rowan page in Constellation.
5. Keep the Projects-confirmation-card exploration moving toward the structured-card direction (not markdown fallback), simplify the footer toward a single confirm-and-navigate action, and explore the toggle/edit-before-confirm question as a next design pass.
6. Keep in mind the newly-raised inline-suggested-prompts-on-every-response idea when touching the Suggestion chip component again — don't build it landing-page-only in a way that'd need rework.
