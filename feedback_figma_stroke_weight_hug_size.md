---
name: feedback-figma-stroke-weight-hug-size
description: "Figma gotcha: a full all-sides individual stroke weight (even strokeAlign INSIDE) adds to an auto-layout frame's hug-computed size, unlike an asymmetric/partial individual stroke or a uniform stroke"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 0963275e-f7e7-4de0-9687-b893d8008cdf
  modified: 2026-10-15T17:15:44.014Z
---

When fixing an auto-layout component's padding to match a reference height, matching the reference's padding numbers exactly isn't sufficient if the two components have different stroke configurations — found while normalizing `Rowan/Suggestion (real variants)` in [[project_rowan_gold_components]].

**What happened**: shipped `Rowan/Suggestion` master hugs to 26px with `4px` top/bottom padding and an asymmetric individual stroke (`strokeTopWeight: 1, strokeBottomWeight: 0` — a top-only divider line). Applying the same `4px`/`4px` padding to a sibling component that instead has a **full 1px stroke on all four sides** (`strokeTopWeight/strokeBottomWeight/strokeLeftWeight/strokeRightWeight` all `1`, `strokeAlign: 'INSIDE'`) produced **28px**, not 26px — the full border added 2px to the computed hug height despite being inside-aligned, which should in theory draw inward without affecting the layout box.

**Why**: Figma's auto-layout hug-size calculation treats a full individual-stroke-weight border as taking up layout space on its own axis, separate from and additive to padding — this held even with `strokeAlign: 'INSIDE'`, which normally implies the stroke draws inside the existing bounds without affecting size. An asymmetric/partial individual stroke (only one side set) did not show this effect on the reference component, so the trigger appears to be a genuine stroke present on both sides of the axis being measured, not individual stroke weights as a feature in general.

**Fix**: don't assume padding parity gives size parity when strokes differ — after setting padding, read the node's actual `.height`/`.width` back and compare to the target, then adjust padding by the stroke's contribution (here, reducing padding by 1px per side absorbed the 2px the border added) rather than trusting the padding numbers alone.

**How to apply**: whenever matching a component's size to a reference by copying padding values, if either component has a stroke (especially a full-perimeter one with individual per-side weights), verify the resulting `.height`/`.width` directly rather than assuming identical padding yields identical hug size — the stroke configuration is a second variable that can silently throw off the match.
