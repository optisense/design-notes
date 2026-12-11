---
name: feedback-figma-overlay-clipping-and-zorder
description: "Two distinct Figma Plugin API gotchas building a tooltip/popover overlay, 2026-10-07: fresh createAutoLayout() frames default clipsContent=true (crops their own ABSOLUTE children even when position/data is correct), and paint order follows parent nesting not literal overlap (an overlay nested in an early sibling renders behind later siblings)"
metadata:
  node_type: memory
  type: feedback
  originSessionId: b809d71c-6abb-4a13-b91f-b688614724a8
  modified: 2026-10-07T18:47:22.484Z
---

Hit building a tooltip-style popover on the Individual-Org "Request an Organization" card ([[project_individual_to_org_transition]]) — an info icon trigger inside a small `HORIZONTAL` auto-layout row, with the popover itself as an `ABSOLUTE`-positioned child of that row so it could overlap content below it.

## Gotcha 1: a freshly-created `figma.createAutoLayout()` frame defaults `clipsContent: true`, silently cropping its own ABSOLUTE child
The row was tiny (hugged to ~32px tall, just the icon+label). The popover, parented inside that row with `layoutPositioning = 'ABSOLUTE'`, had fully correct `x`/`y`/`width`/`height`/`visible` data on readback — but rendered as only a sliver (just the top ~6px nib), because the row's own `clipsContent` (true by default on a frame made via `figma.createAutoLayout()`) cropped the popover to the row's own small hug-sized bounding box. This is **distinct** from [[feedback_figma_autolayout_clipping_and_absolute]]'s already-documented gotcha (flow-cell clipping from a *parent* several levels up) — here the culprit was the *immediate* container's own default `clipsContent`, and ABSOLUTE positioning itself worked fine (data was correct from the first attempt).

**Fix:** explicitly set `row.clipsContent = false` on any auto-layout frame meant to host an ABSOLUTE-positioned overlay child that's allowed to extend past the frame's own hug bounds. Never assume a freshly-created auto-layout frame has `clipsContent: false` just because it wasn't explicitly set — same spirit as the already-logged "`createAutoLayout()` defaults to white fill" gotcha, another silent default that bites overlay-style content specifically.

## Gotcha 2: paint order follows parent-nesting order, not literal visual overlap — an overlay nested in an early sibling renders *behind* later siblings
After fixing Gotcha 1, the popover rendered — but *behind* the Organization Name input field below it, even though the popover visually extended down over that field's screen position. Root cause: the popover's actual parent was the small "intro + icon" row, which is an **early** child of Body; the Organization Name field is a **later** sibling of that same row within Body. Figma paints children in parent-child order, so the later sibling (the input field) painted on top of the earlier sibling's descendant (the popover), regardless of their absolute on-screen bounding boxes overlapping.

**Fix:** reparent the overlay to be the **last child of the lowest shared ancestor** it needs to paint above (here: moved the popover out of the small row and appended it directly to `Body`, as `Body`'s last child) — not just ABSOLUTE-positioned somewhere convenient. Position (`x`/`y`) then needs recalculating relative to the new parent's coordinate space (captured the trigger row's `x`/`y`/`height` as plain numbers *before* reparenting, consistent with [[project_individual_to_org_transition]]'s own already-logged "capture a threshold before the loop that might mutate it" lesson — same root principle, applied to reparenting instead of a loop).

## How to apply going forward
Whenever building any floating/overlay element (tooltip, popover, dropdown) as an ABSOLUTE child in a Figma mockup:
1. Explicitly set `clipsContent = false` on its immediate parent frame — don't trust the default.
2. Don't just parent it to "whatever's nearby" — parent it to the last-child position of whichever ancestor frame needs to visually sit *underneath* it, so normal paint order does the work instead of fighting z-index.
3. If data (`x`/`y`/`visible`/`width`/`height`) all reads correct but the overlay still doesn't look right in a screenshot, check `clipsContent` on the immediate parent first, then check paint order/sibling position — both are silent, non-erroring causes.
