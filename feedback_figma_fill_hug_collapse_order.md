---
name: feedback-figma-fill-hug-collapse-order
description: "Setting layoutSizingHorizontal='FILL' before primaryAxisSizingMode/counterAxisSizingMode silently reverts it to HUG; also a FILL child inside a still-HUG parent has nothing to fill into and collapses to ~1px"
metadata:
  node_type: memory
  type: feedback
  originSessionId: ec752ce6-5df5-4174-a111-5cee44cf9e74
  modified: 2026-11-02T18:31:03.168Z
---

Hit repeatedly (4-5 separate times in one session) while building the Collection Orchestration AOI Management Dashboard ([[project_collection_orchestration]]): a row/header/cell would report the correct width moments after being set to `layoutSizingHorizontal = 'FILL'`, but a later fresh read showed it collapsed to ~1px, with sibling content overlapping or bleeding off the right edge.

**Root cause, two compounding parts:**
1. **Order matters and isn't intuitive.** Setting `node.layoutSizingHorizontal = 'FILL'` and *then* setting `node.primaryAxisSizingMode` / `node.counterAxisSizingMode` on that same node resets the FILL back to HUG as a side effect. The fix is always: set the node's own sizing-mode properties first (even if they're already the value you want — re-assert them), then set `layoutSizingHorizontal = 'FILL'` as the true last operation touching that node.
2. **A FILL child needs a FIXED parent to fill into.** Even with the order above correct on the child, if the *parent* itself is still `primaryAxisSizingMode = 'AUTO'` (hug) rather than `FIXED` (with a real resolved width, often itself `layoutSizingHorizontal: 'FILL'` relative to *its* own parent), there's no concrete number for the child to fill — Figma resolves this contradiction by collapsing the child, not by erroring. This showed up specifically on table header rows and toolbar rows that were never explicitly given `primaryAxisSizingMode = 'FIXED'`, even though their child cells were configured correctly.

**Why this matters**: the collapse is silent — no thrown error, and a same-script read immediately after the FILL assignment can even report the size you wanted, only for a *later, separate* script's fresh read to show the real (collapsed) value. Never trust a same-call read as proof the sizing stuck; re-verify with a separate subsequent read, same as the related [[feedback_figma_fixed_sizing_reverts]] gotcha.

**How to apply**: whenever building a row of cells (or any horizontal auto-layout strip) that needs one cell to flex and others fixed:
1. Walk the parent chain from the row up to wherever a real pixel width is anchored, and explicitly set every link in that chain to `primaryAxisSizingMode = 'FIXED'` (with `layoutSizingHorizontal = 'FILL'` relative to *its* parent) — do this top-down before touching the flexible child.
2. Only then set the flexible child's own `layoutSizingHorizontal = 'FILL'`, as the last write to that node.
3. Immediately re-read the actual resulting `.width` in a fresh tool call (not reasoning from the same call) before moving on — if it's a tiny number instead of the expected fill width, the parent chain is still HUG somewhere.

This is the single most common build defect hit while making dense tables/toolbars in this project — expect to hit it again on any new multi-column row.
