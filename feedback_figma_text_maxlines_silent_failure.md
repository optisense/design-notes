---
name: feedback-figma-text-maxlines-silent-failure
description: "Figma Plugin API text node's `maxLines` property silently fails to persist via this MCP bridge — use resize(width, singleLineHeight) instead to force single-line truncation"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 4af29214-9245-414f-9677-ec607cad2f51
  modified: 2026-10-22T17:09:12.763Z
---

Setting `textNode.maxLines = 1` (intended to force single-line ellipsis truncation alongside `textTruncation = 'ENDING'`) silently does nothing through this Figma MCP bridge — confirmed by setting it then immediately reading it back in the same script: still `null`. No error thrown, no indication of failure. Also noted: setting `textTruncation = 'ENDING'` auto-switches `textAutoResize` to `'TRUNCATE'` on its own (not `'NONE'` as might be assumed).

**The actual fix that works**: call `.resize(width, singleLineHeight)` directly on the text node *after* setting `textTruncation = 'ENDING'`. `resize()` forces a real, persisted height override even in `'TRUNCATE'` auto-resize mode — confirmed by reading `.height` back immediately after, matching the forced value. With a genuinely single-line-height box, overflow content correctly truncates with an ellipsis instead of wrapping to multiple visible lines (which is what happens if you rely on `maxLines` alone — the box silently grows to fit all wrapped lines, maxLines having no effect).

**Why this matters**: hit while building a column-style table row exploration ([[project_aoi_layers_bulk_manage_gap]]) at a fixed 438px width — cells weren't truncating, instead stretching every row's height to fit full wrapped text, breaking the whole table's row-height consistency.

**How to apply**: whenever building fixed-width table/list cells that need single-line ellipsis truncation in this Figma bridge, skip `maxLines` entirely — set `textTruncation = 'ENDING'`, then immediately `resize(width, knownSingleLineHeight)` (read the single-line height from the untruncated source text node before modifying it). Don't trust `maxLines` reads/writes in this environment generally; verify with an immediate read-back if ever relying on it elsewhere.
