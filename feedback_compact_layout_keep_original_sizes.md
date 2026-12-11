---
name: feedback-compact-layout-keep-original-sizes
description: "When asked to compact a component into a smaller/one-line layout, change the arrangement only — keep original element sizes and colors unless told to shrink them"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: a7e5a1c3-6994-494d-9a95-30f2e4edc027
  modified: 2026-11-06T22:26:59.259Z
---

When Jackson asks to fit an existing, real component into a smaller space (e.g. "try it in one line, maybe 56px"), the default move is to **rearrange**, not **rescale**. Keep button sizes, icon sizes, font sizes, padding, and colors exactly as they are in the real component — only change how the pieces are laid out (e.g. stacked rows → one row).

**Why:** During the Rowan home-screen input work (2026-11-06), Jackson asked to try the `Rowan/Immersive Input` component as a single 56px-tall line. Claude's first pass shrank the font size (20→14) and icon buttons (40×40→28×28) to make everything "fit." Jackson rejected that outright and clarified: he wanted the *arrangement* compacted into one line, with the original sizes and the same color styles as before — not a miniaturized version of the whole component. Restoring the real 40×40 buttons, 24×24 icons, and 16px padding (just reflowed into a horizontal row with 8px top/bottom padding to total 56px) was the correct result.

**How to apply:** when a target height/width is given for an existing component, work backward from the *real* element sizes to figure out what padding fits that target (e.g. 8+40+8=56), rather than shrinking the elements themselves to force a fit. Only scale down actual content (text, icons) if explicitly asked to make things "smaller," and even then, treat it as a separate, distinct request from "make it one line" / "make it compact" — those are about layout, not scale.
