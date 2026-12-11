---
name: feedback-figma-hidden-min-size-constraint
description: "A frame's leftover minWidth/minHeight (from whatever it was sized at before being repurposed) silently blocks every later .resize() call with no error — check node.minWidth/maxWidth/minHeight/maxHeight before assuming a sizing-mode bug"
metadata:
  node_type: memory
  type: feedback
  originSessionId: ec752ce6-5df5-4174-a111-5cee44cf9e74
  modified: 2026-11-02T18:31:13.698Z
---

Hit while resizing two screens from 1920×1200 down to 1440×1024 in the Collection Orchestration file ([[project_collection_orchestration]]): `.resize(1440, 1024)` repeatedly reported success in the same call, but a fresh read in a later call kept showing the old 1920×1200 (or a partial mix, e.g. width took but height didn't). Toggled `primaryAxisSizingMode`/`counterAxisSizingMode` between `AUTO` and `FIXED`, tried `resizeWithoutConstraints`, tried reordering — nothing worked.

**Real cause**: the frame had `minHeight: 1200` (and on one screen `minWidth: 1920` too) — a leftover constraint from whatever the frame's original size/origin was, invisible unless you specifically read `node.minWidth` / `node.maxWidth` / `node.minHeight` / `node.maxHeight`. A `.resize()` call that asks for a value smaller than `minHeight`/`minWidth` just silently clamps back up to the minimum, with no thrown error and no indication in the sizing-mode properties that anything is constraining it.

**How to apply**: if a `.resize()` call keeps failing to take effect and the usual sizing-mode debugging (`primaryAxisSizingMode`, `layoutSizingHorizontal`, parent HUG/FILL chain per [[feedback_figma_fill_hug_collapse_order]]) all look correct, check `node.minWidth`, `node.maxWidth`, `node.minHeight`, `node.maxHeight` next — these are a completely separate constraint system from auto-layout sizing modes and won't show up when inspecting layout properties. Fix by explicitly nulling them (`node.minWidth = null`, etc.) before calling `.resize()`.
