---
name: project-pass-selection-warnings
description: "Dominic's pass-selection warning pattern (off-nadir angle + cloud cover) for tasking — established text-color+icon convention, undecided cloud-cover threshold, a real regression where a designed tooltip got lost after implementation"
metadata: 
  node_type: memory
  type: project
  originSessionId: 0c44ad4c-207a-4d22-8624-1f3c7f65d3d4
  modified: 2026-10-05T20:17:45.763Z
---

Surfaced 2026-10-05 Design Sync, prompted by two separate posts from Mike in #product-internal (Thu/Fri last week and the morning of this sync) about "multi-provider pass warnings." On Dominic/Ryan's 1:1 agenda for 2026-10-06, alongside [[project_point_based_tasking]]. Lives in the **pass selection** Figma file (same file Ryan/Dominic were already working in before this sync).

## The established pattern
A simple **text-color change + warning icon** on the affected field/value, already applied for off-nadir angle: Mike set the threshold at **greater than 40 degrees** as the point where this warning styling kicks in. The open ask from this sync: should cloud cover reuse the exact same color+icon pattern, just with its own threshold? Candidate thresholds floated but **not decided**: 25% / 50% / 75% / 80%.

**Why cloud cover needs a warning at all**: for optical providers, there's no cloud detection at booking time — "if you book a pass, you're getting a picture whether there's clouds or not." This is true across all current optical providers, not just one.

## Real regression found, with a broader lesson attached
While discussing this, Dominic discovered that a **previously-designed tooltip had been lost from the live product** — under Advanced Optical's cloud-cover slider (which is itself currently non-functional, just sits there with a warning that never activates), there was supposed to be messaging reading: *"Vantor FastView: captures are on the first available pass regardless of weather, regardless of weather, within a 24-hour window"* (Dominic eventually found the real source copy and pasted the exact text into the Slack thread). It's gone from the current build.

**Dominic's direct lesson to Jackson, worth keeping as a standing reminder**: *"just because we've designed a thing and it's been implemented doesn't necessarily mean it's going to be there till the end of time"* — i.e., shipped designs can silently regress over time, which is part of why ongoing testing and "eyes on the product" matters, not just the initial handoff.

## Discoverability problem, not yet solved
Even where this messaging should exist, Dominic flagged it as "still fairly hidden" — buried under Advanced Optical, on a slider that doesn't do anything. Ideas floated, none decided:
- Surface the equivalent message as an info box that appears alongside optical results specifically (first optical result that loads gets the explanatory line).
- Make the currently-inert cloud slider **actually interactive** — reframe it as a real "Max Cloud Forecast" filter field, with the regardless-of-weather warning attached directly to that control once it does something.

## Adjacent, unrelated-but-noted problem: results-card header height creep
While screen-sharing, Dominic noticed the results-card area's header keeps growing over time (more elements getting added), which is now pushing content out of the visible viewport — down to only 2 cards visible on screen where there used to be more room. Flagged as "something we're going to have to be mindful of moving forward," not a decision or action item yet, just a tracked concern.

## How to apply
This is Dominic's lead, with Jackson not directly assigned — but worth checking back after the 2026-10-06 1:1, since Dominic said he'd "do a rev or two" on this before syncing with Ryan again. If picked up: confirm the cloud-cover threshold decision lands somewhere in the 25–80% range being discussed, and don't assume the Vantor FastView tooltip is actually live in the product without checking first.
