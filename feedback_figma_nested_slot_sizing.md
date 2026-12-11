---
name: feedback-figma-nested-slot-sizing
description: "Figma auto-layout gotcha — a resized parent's width doesn't propagate to a nested slot/text automatically; must explicitly set layoutSizingHorizontal='FILL' at every nesting level, and text has its own sizing mode separate from textAutoResize"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 08a1247f-ec5c-4ea8-87d8-8c739b944682
  modified: 2026-09-14T18:34:08.764Z
---

When building slot-based composable components in Figma (established pattern this project — see [[project-table-primitive-build]] and the earlier Rowan Gold Card work in [[project-rowan-v2-exploration]]), resizing an OUTER instance does not automatically resize an INNER slot to match, even when the slot is meant to fill its parent. This bit the same build three times at three different nesting depths in one session:

1. A `❖ Table Column` instance resized to its target column width — but its own `Cells` slot stayed stuck at the master component's default width until `layoutSizingHorizontal = 'FILL'` was explicitly set on the slot itself.
2. One level deeper: a `Component`-type `Table Cell` wrapping a Chakra Tag had the *same* bug on its own inner `Content` slot — fixing the outer Column's slot didn't cascade down to this nested one; it needed the identical explicit fix.
3. Text nodes have their **own** `layoutSizingHorizontal`, separate from `textAutoResize`. Setting `textAutoResize = 'NONE'`, calling `.resize()`, then setting `textAutoResize = 'HEIGHT'` looks like it should lock in a manual width — but if the text's `layoutSizingHorizontal` is still `'HUG'` (the default), the auto-layout parent silently reverts the width back to hug on the next layout pass. Must also explicitly set `layoutSizingHorizontal = 'FIXED'` on the text node itself.

**How this went wrong in practice**: after finding bug #1, a fix was applied broadly — resizing *every* text node in the table to match its cell's width — without realizing cell.width itself was still wrong for most cell types (bug #2 hadn't been found yet) and that the text-level fix (bug #3) wasn't actually holding. This produced a real regression (header labels and tag text visibly truncated to a few characters) that had to be diagnosed and walked back before applying a properly scoped fix (only the actual wrapping multi-line cells needed manual width; everything else was fine left at its natural hug width).

**How to apply**: when a component built with nested slots doesn't visually reflect an expected resize, check `layoutSizingHorizontal` at *every* level of nesting between the resized node and the content that looks wrong — don't assume a fix at one level cascades to children. And don't apply a width-forcing fix broadly across many cells/texts at once without first confirming, cell by cell, that its measured width is actually what's expected — a blanket fix based on a wrong assumption can break more than it repairs.
