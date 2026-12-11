---
name: figma-bulk-swap-script-gotchas
description: "Plugin-script gotchas from bulk-swapping component instances across files (Alert/Inline Alert/Image Card, 2026-12-09): collect ids first, guard page-level nodes, re-set sizing, read-before-swap text, screenshot hidden layers"
metadata:
  type: feedback
---

Learned doing the Alert/Toast/Inline Alert and Mosaic Image Card swaps ([[project_alerts_toasts_chakra3_alignment]], [[project_mosaic_ordering_prd]]):

- **Collect node ids first, then process by id.** `findAllWithCriteria` results go stale once `swapComponent` replaces a parent's children ("node ... does not exist" on nested ids like `I818:8413;5007:37`). Two phases: gather `{pageId, id}` for top-level instances only (skip ids starting with `I`), then `getNodeByIdAsync` each.
- **Failed scripts roll back entirely** (atomic), so after an error re-check state before re-running; nothing was half applied.
- **Guard `layoutPositioning = 'ABSOLUTE'`:** it throws if the parent is a PAGE or has `layoutMode === 'NONE'`. Only set it when the parent is an auto-layout frame; page-level nodes just need x/y/resize.
- **After `swapComponent`, re-set `layoutSizingHorizontal`** (swap resets FILL to FIXED) and set `layoutSizingVertical = 'HUG'` after any `resize()`, or heights stay stale (52px vs real 60px).
- **Record text overrides before a swap** and compare after; for a master swap inside a component set, re-apply per-instance text on the outer instances via `setProperties` on the nested instance (ids stay the same after the swap).
- **Property keys carry ids** (`Title#2356:0`): look them up by base name (`k.split('#')[0]`), and use `editComponentProperty(key, {name})` to rename a published-unpublished property before publish.
- **Library variants of Archive/Image Card are all 424 wide FIXED**: instances in a 406 list must be FILL or they clip. Check width vs parent after any state swap.
- **Screenshots of hidden layers return 1x1** (e.g. the hidden Vantor banner in `Tasking/Resolution`); verify by properties instead.
- **Variant name ids:** to add a variant property, rename existing variants (`, Cart Button=Enabled`), `clone()` each, `set.appendChild(clone)`, rename; then fix positions and `set.resize`.
