---
name: feedback-figma-destructive-edits
description: "Before removing/replacing a Figma node (even a plain-named one like 'Background'), screenshot + read its children first — same-named nodes can hide very different content"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 3c25e89f-3eeb-4481-a9e2-47be76b4ccde
  modified: 2026-09-04T21:18:10.778Z
---

Before removing or replacing any Figma node via `use_figma` — even one with a reassuringly generic/repeated name like "Background" — screenshot the containing frame AND read that node's own children first. Never assume two nodes with the same name across sibling frames play the same structural role.

**Why:** While applying a consistent background screen across several exploration frames in the "Sub-Organizations" file ([[project_sfec3117_csv_bulk_invite]]), a node named "Background" was blindly replaced on the assumption it was a plain app-screen backdrop (as it was in a different, already-verified frame). It turned out to actually be the **modal's own outer container** (header/table/footer nested inside it) — deleting it destroyed the real, hand-built "Review Invitations · Option A" modal content. `Cmd+Z` in the Figma client **did not undo it** — plugin/API-driven mutations aren't reliably caught by the client's local undo stack — so recovery required going around undo entirely (version history / Jackson restoring it independently).

**How to apply:**
- Screenshot the frame before editing it, not just after — you need a "before" to know if a change actually did what you intended, and to catch cases like this where the visible result (e.g. no modal at all) reveals the assumption was wrong.
- Read the target node's own children before deleting/replacing it. If a "backdrop" node's internal structure looks like modal anatomy (header/body/footer, or its bounding box matches the visible modal's exact position) rather than a full app screen, treat it as off-limits.
- When unsure whether a node is safe to remove, prefer the **additive/non-destructive** fix: insert new content behind or alongside the existing node rather than replacing anything. This is always reversible by simply not using the new content; a replace is not.
- Separately confirmed: a `use_figma` script that throws partway through does not persist any of its earlier mutations in that same call — failed scripts roll back entirely, so retries after fixing an error start from a clean slate (this does NOT extend to the client's undo stack, which is a different, unreliable mechanism for these edits).

Related: [[project_sfec3117_csv_bulk_invite]], [[feedback_figma_rotated_frames]]
