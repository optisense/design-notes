---
name: feedback-figma-section-auto-merge
description: "Cloning/positioning a Figma SECTION near other sections can silently merge them (Figma's auto-merge-on-overlap behavior) — content survives, but the section wrapper structure changes without warning"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2026-11-23-co-step-through
  modified: 2026-11-24T14:53:53.249Z
---

Hit while building a 5-screen concept mockup in [[project_collection_orchestration]] (2026-11-23): cloned a `SECTION` node (`someSection.clone()`) to make a third variant of an existing 2-screen comparison, then repositioned it with `.x`/`.y`. A later read showed the clone's own section now contained 3 child *frames*, and the two previously-separate sibling sections ("Before"/"After") had vanished — `getNodeByIdAsync` on their ids returned `null`.

**Root cause**: a freshly cloned node spawns at the exact same `x`/`y` as its source, before any reposition call runs. If that position happens to overlap a sibling `SECTION` (even briefly, before you move it), Figma's own section behavior auto-merges overlapping sections — it dissolves the section wrappers and reparents their child frames as direct siblings into one surviving section. This isn't a `use_figma` scripting bug; it's standard Figma section UX (dragging one section over another merges them), and it fires here because the script's clone-then-reposition sequence genuinely causes a transient overlap.

**Why this is easy to miss**: no error is thrown, and no content is lost — the previously-separate frames are still fully intact, just reparented as children of one section instead of being their own sections. A screenshot of the *new* section's node id can show something 3x wider than expected (e.g. 5405px instead of ~1900px) with multiple full-screen children inside, which is the tell.

**How to apply**:
- After cloning and repositioning a `SECTION`, check `section.children.length` and each child's name/bounds before assuming the structure matches what you built — don't assume a clone kept its source's exact shape.
- If a previously-known section id returns `null` from `getNodeByIdAsync`, don't assume data loss — search its expected content by distinguishing features (a specific button label, badge, or text) among the new merged section's children first. The content is very likely still there, just reparented.
- To avoid triggering the merge in the first place, reposition far from any existing content *before* the overlap window matters — in practice this is hard to fully avoid with `.clone()` (which always spawns at the source's position first), so the real mitigation is: expect the merge, verify afterward, and re-sort/rename children into the right order rather than trying to prevent it.
