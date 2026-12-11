---
name: project-rowan-tasking-recommendation-cards
description: "2026-09-23 design review with Atanas (Rowan eng lead) on Rowan recommendation cards surfaced inline in tasking — his automation-vs-form-helper concerns, session-lifecycle questions, and the page-aware split he proposed"
metadata: 
  node_type: memory
  type: project
  originSessionId: c20e1b0d-5e59-4c49-8f71-b6ce39b3da76
  modified: 2026-09-23T13:47:15.910Z
---

Meeting: "Rowan/Collection Orchestration," 2026-09-23 7:00am MDT. Jackson, Dominic Distretti, Ryan Arnaudin, Atanas Balevsky ("Nasko," Rowan eng lead). Direct continuation of the "Cloud-Forecast Suggestion" / "Contextual Provider Options (BlackSky)" work already built in [[project-rowan-poi-actions-build]] — this was the first time that work got real feedback from Rowan's own eng owner.

## What was shown
Jackson presented the design where a user fills out the normal tasking form and Rowan surfaces a recommendation card (likelihood of collection, price, rationale) rather than making the user compare providers manually. Clicking "see all N evaluated" expands into a full comparison (sidecar or full-screen), recommended option highlighted at top. Also floated: contextual nudges like "based on AOI + hourly forecast, switch to SAR?"

**Open UX question going in, still unresolved coming out:** does the experience start in the tasking form and hand off to Rowan chat, start in Rowan chat and populate the form, or not connect left-right at all? Jackson's own answer on the call was "this is a question too, we haven't figured out which is best" — genuinely open, not a design Atanas pushed back into ambiguity.

## Atanas's core pushback
1. **Rowan's stated design goal is to avoid the form entirely** — a couple of clarifying questions, then straight to cart. A form-integrated recommendation experience sits in tension with that. He drew a real distinction between "is this an automation improvement" (his primary mandate) vs. "is this a product/UX improvement" (valid, but a different bucket he wants named explicitly rather than assumed to be the same goal).
2. **Session-lifecycle question, unanswered on the call:** what happens to an existing Rowan chat session's state when a user clicks a recommendation-card button mid-session? Not modeled in the designs shown.
3. **Comparison content (e.g. "difference between Umbra and ICI") should live in the chat/right side**, not as isolated static cards — so it can stay part of a followable conversation thread rather than a dead-end display.
4. **Proposed resolution — page-aware split (his leading idea, not fully decided):** on the tasking page specifically, Rowan acts as a **form helper** (guides/explains, does not auto-cart); on every other page, keep Rowan's existing fully automatic behavior (e.g. "add Umbra over Austin next two weeks" → straight to cart).
5. **Explicitly deferred UX judgment to design** — "I don't have a UX opinion, so I'm not giving it" — but flagged that recommendation content shown on the right (chat/sidecar) might, from a pure UX read, actually belong on the left (form side) instead, without stating which is correct.
6. **Won't be the bottleneck on every Rowan-surfacing decision.** Plans to sync with PM Jordan by end of week (target ~2026-09-26) on this and the general question of how/where Rowan should show up outside the chat window.

## Ryan's broader framing
Wants the team thinking past this one card toward the general pattern: Rowan proactively surfacing insight outside the big chat/sidecar — e.g. seeing parking lots/cityscape/car clusters in a delivered image and suggesting a vehicle-detection or pool-count analytic. Bigger unresolved process question he raised: how much of "what Rowan should surface where" is design-driven vs. PM-driven, and how to get visibility into that earlier so design isn't looped in at the last minute with no eng capacity/appetite left. Ties directly to the undocumented-feature-shipping pattern logged in [[feedback-skyfi-eng-collaboration]] (same meeting, pre-Atanas).

## Dominic's addition
Floated making the tasking flow's existing tooltips more interactive/Rowan-powered — not just provider info, but resolution guidance, image-type explanations, etc. Atanas responded positively: existing tooltip copy could double as training/knowledge-base material for Rowan.

## Outcome
No decisions locked. Atanas is open to Rowan living in more places across the platform, not just the chat window, and called this design a good concrete example to keep iterating on. Next step: Atanas + Jordan sync, then reconvene with the design team.

## Ties to existing open threads
- Directly the same "does Rowan replace or wrap the existing mechanism" tension already flagged as unresolved in [[project-rowan-poi-actions-build]] (the Power-Ups vs. Rowan-suggestion-cart merge/keep-separate/replace decision in Cart) — now showing up again one step earlier in the funnel, in the tasking form itself.
- Validates [[project-collection-orchestration]]'s game-plan doc line that "Rowan is a named future consumer" of the feasibility-scoring API — this meeting is the first real design-vs-Rowan-eng conversation about what that consumption actually looks like in the UI, though Collection Orchestration itself wasn't the explicit subject.
- Reference componentry for building this correctly: [[reference-design-system-rowan-feature]] (`Rowan/Message Block`'s `Action(s)`, `Sources Collapsed`/`Sourced Expanded` for the "see all N evaluated" trust-building pattern).
