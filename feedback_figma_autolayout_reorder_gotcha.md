---
name: feedback-figma-autolayout-reorder-gotcha
description: "insertChild() on an auto-layout frame can report a corrected child order in the same script, then silently revert by a later script — re-verify order with a fresh read before relying on it, especially before cloning"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 75984b1d-3cd8-4d29-a88d-d0796c4562df
  modified: 2026-09-16T17:05:15.389Z
---

While building the ATAK segmented-control explorations ([[project_atak_tak_plugin]]), a `headerFrame.insertChild(index, wrapper)` call to move a segmented control before a feasibility-text frame was confirmed correct by reading `header.children` back **in the same `use_figma` script** (order: title → desc → wrapper → feasibility). Several unrelated edits later (text/fill/fontSize mutations only, no structural calls), a fresh `get_metadata` / direct `children` read on the *same node* showed the order reverted to title → desc → feasibility → wrapper — the exact broken order from before the fix. The reverted node was then cloned for a second exploration frame, which inherited the same wrong order.

**Cause: unresolved.** None of the intervening scripts touched child order, structure, or called `insertChild`/`appendChild` on that subtree — only `.fills`, `.characters`, `.fontSize` on descendant nodes. Not yet reproduced in isolation.

**How to apply**: don't trust a same-script read as proof that a reorder persisted. Before cloning a node you previously "fixed," or before treating a structural fix as done, re-verify child order with a **fresh, separate** `use_figma` read (or `get_metadata`) rather than relying on the fix script's own return value. If it reverted, just re-apply the fix directly — it's cheap — rather than debugging the root cause under time pressure.

Related: [[feedback_figma_autolayout_child_positioning]], [[project_atak_tak_plugin]]
