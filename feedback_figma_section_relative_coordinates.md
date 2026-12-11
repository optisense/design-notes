---
name: feedback-figma-section-relative-coordinates
description: "A frame's x/y are relative to its immediate parent (often a SECTION), not the page — appending an annotation to the page using those numbers places it far from the frame"
metadata: 
  node_type: memory
  type: feedback
  modified: 2026-11-30T18:57:16.055Z
  originSessionId: f6d19427-f9f8-4f87-9e2d-54853b545c31
---

A node's `.x`/`.y` in the Plugin API are relative to its immediate parent, not necessarily the page. When screens are organized inside `SECTION` nodes (a common Jackson/Ryan convention for grouping explorations on a page), a frame's `x`/`y` are relative to that Section, which itself sits at some arbitrary page-absolute position.

**Concrete failure**: built annotation notes for 7 exploration screens, computed each note's position as `frame.x`, `frame.y + frame.height + 24`, then did `figma.currentPage.appendChild(note)`. The numbers were correct *in the Section's coordinate space* but were applied as if page-absolute — the notes landed far from their screens (near page origin), invisible to Jackson in his actual viewport.

**How to apply**: before appending a new sibling/annotation next to an existing frame, check `frame.parent.type` — if it's `SECTION` (or any non-PAGE container), append the new node into that same parent, not `figma.currentPage`, so the already-computed relative coordinates land correctly. If `absoluteBoundingBox` is needed for cross-checking, use that property directly rather than manually summing `.x`/`.y` up the ancestor chain. See [[feedback_figma_destructive_edits]] and other figma gotchas for the broader pattern of verifying structure before trusting coordinates.
