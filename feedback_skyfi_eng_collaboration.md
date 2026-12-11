---
name: feedback-skyfi-eng-collaboration
description: "How to work with engineering at SkyFi - no formal process, ownership-driven culture, incremental changes only, shout out ideas early in #dev-commercial"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 75984b1d-3cd8-4d29-a88d-d0796c4562df
  modified: 2026-09-23T13:47:26.828Z
---

Per Emil Todorov (EM, commercial engineering, [[reference_skyfi_dev_contacts]]), 2026-09-16 1:1:

**Don't design around historical reasons.** SkyFi has a lot of legacy decisions (e.g. tasking flow is "completely broken" — tightly coupled to the first 1-2 providers SkyFi signed, before there was any thought of scaling to 10+ providers with wildly different product catalogs/naming). No one can fully explain most past decisions and there's no source of truth for them. Don't try to reverse-engineer *why* something was built a certain way — instead talk to the current owner about where they want it to go.

**Changes must be incremental, not big-bang rewrites.** SkyFi ships continuous delivery — every change goes straight to prod, feature-flagged at most. There's no capacity to build a parallel "v2" page/flow for months while maintaining the old one; that creates a maintenance mess. Break any redesign (tasking, Projects, Rowan flows) into small shippable increments toward a known end goal rather than proposing a full rebuild.

**No formal design/eng collaboration process exists yet — own it yourself.** Culture is ownership-driven and result-focused, not process-driven (company doubled headcount in the last year and is still catching up on process). If working on an idea, proactively post in **#dev-commercial** and invite whoever's relevant to a quick 30-60 min ideation/whiteboard session before building — don't wait for a process to invite you in.

**Why:** Emil framed this as his top piece of onboarding advice — be proactive, don't be shy about starting these conversations, and don't try to solve every problem in the backlog (there are "thousands," many not even in Jira yet since the company just started using it company-wide).

**How to apply:** Before proposing a redesign of an existing flow (tasking, Projects, Rowan integration), (1) don't over-invest in learning "why it's like this today," (2) frame the proposal as a sequence of small increments, and (3) start a #dev-commercial thread/ideation session with the relevant eng owner (Emil for platform/tasking/enterprise; Joshua's team for AI/Rowan; Jim Tason for SIPs) before committing significant design time. Relevant to [[project_customer_pain_points_analysis]] and [[project_tasking_cart_funnel_analysis]] since both touch the tasking flow Emil called out as broken.

## Undocumented features shipping with no design/PM loop-in (Ryan, 2026-09-23)
Raised by Ryan Arnaudin at the top of the [[project_rowan_tasking_recommendation_cards]] meeting, as a recurring pattern he wants to fix: features come up as **test requests that are the first time design has seen them** — no design involvement, no written spec — and he only finds out after the fact (e.g. seeing it posted in Slack as already live, or testing a feature and discovering undocumented decisions like SIIS's provider badge or BlackSky's point-not-AOI map treatment).

**Why:** with no formal process (see above), features silently reach "in the product now" status before design/PM even see them, so decisions get baked in without review.

**Proposed fix (not yet built, still an open ask as of 2026-09-23):** Ryan wants a shared list characterizing what different *types* of projects/features need before they start — should this one get a one-pager? A 30-minute sync? Nothing? The goal is a lightweight triage rubric, not a heavyweight process, so small changes don't get the same overhead as big ones but nothing ships totally dark either.

**How to apply:** when picking up a new feature area, check whether it's already live/decided (ask in #dev-commercial or check Slack/prod first) before assuming design has a blank slate — and if Ryan's triage list materializes, use it to judge how much design rigor a given ask actually needs.
