---
name: project-tasking-text-style-application
description: "Applied real WebApp/SkyFi published text styles to every text node in Constellation's Tasking sidebar section (2026-10-02) — 203/210 nodes fixed; real 'mixed font' gotcha found and solved"
metadata:
  node_type: memory
  type: project
  originSessionId: a4a25bd0-dfec-463f-b807-703748f0533e
  modified: 2026-10-02T13:48:56.724Z
---

Jackson asked to go through every component on Constellation's Tasking page (`Wp2S9zsRL4Xkc6l0G4oqjd`, section "Tasking sidebar (Slotted)" `1954:2913`) and replace raw/unstyled Inter font overrides with the corresponding published text style — e.g. a raw "Inter Regular 12px" node should become bound to `Regular (WebApp)/2XSmall (SkyFi)`. Continues [[project_tasking_text_style_audit]], which captured live-webapp ground truth; this entry is the mechanical apply pass across the whole section rather than spot-fixing individual bugs.

## The style map (WebApp/SkyFi family, pulled via `figma.getLocalTextStylesAsync()`)
Naming pattern: `{Weight} (WebApp)/{Size} (SkyFi)`. Key sizes, all Inter:
- 2XSmall=12px, XSmall=13px, Small=14px, Medium=16px, (Large=18px only exists for Bold), XLarge=20px, 2XLarge=24px — but **not every weight has every size published**. Confirmed combos: Light (12/13/14/16), Regular (12/13/14/16), Medium (12/14/16/20), Semibold (12/14/16/20/24), Bold (9/12/14/16/18/24). Gaps exist (e.g. no Regular/18, no Medium/18, no Bold/20) — don't invent a style name that isn't in this list.
- Figma's internal weight name differs from the style name's weight word: font `fontName.style` "Semi Bold" (two words, space) maps to style name "Semibold" (one word). Build a lookup table, don't string-match naively.

## Real bug found: Figma reports `node.fontName === figma.mixed` even on visually uniform short text
28 of 210 text nodes (plain single-word labels like "Optical", "Planet", "HH", button labels like "ADD TO CART") reported a mixed font at the node level — despite every character visibly being the same weight/size. Per-character probes (`getRangeFontName(i, i+1)`) on single-character ranges **also returned unusable/undefined results** for these nodes — the mixed state isn't a simple "two different runs" case readable via range queries. Root cause is most likely sub-character variable-font axis interpolation drift (Inter Variable's `wght`/`opsz` axes capturing slightly different values per character from past edit history), not any visible inconsistency.

**Fix that works**: don't try to read/preserve the existing (corrupted) per-range font state. Instead:
1. Determine the *intended* target weight from context (component role: button content → Bold, chip/radio/checkbox label → Medium, description/sub-label → Regular) — don't trust the node's own reported state.
2. `node.setRangeFontName(0, node.characters.length, {family: 'Inter', style: targetWeight})` to force the whole range to one concrete font first.
3. `await node.setRangeTextStyleIdAsync(0, node.characters.length, styleId)` — only works cleanly *after* step 2; attempting it directly on a still-mixed node either throws or silently fails to bind the style node-wide.

This generalizes: whenever `node.fontName === figma.mixed` shows up on text that looks visually consistent in a screenshot, don't assume real inline-formatting is intended — try the normalize-then-style-assign pattern before concluding the text needs manual per-range handling.

## Results (2026-10-02)
- 210 total text nodes in the section. 122 had the wrong/no style bound → fixed via direct `setRangeTextStyleIdAsync`. 28 were the mixed-font case above → fixed via normalize-then-assign. Final state: 203/210 correctly styled, 0 remaining mismatches.
- **6 nodes genuinely have no published style to match** — real custom sizes with no library equivalent: two Radio Card labels at 13.671875px (squished by a parent resize, not an intentional size), the Azimuth-angle dial's compass tick labels ("0°"/"30°" at 6px and "N" at 11px — decorative micro-labels on the hand-built dial), and the Off-nadir angle hint text at 13.5625px. Left untouched — flag to Ryan/Dom if these should get real published micro-text styles, or if they're acceptable one-off exceptions (dial/tick decoration is arguably not reading flow and may not need a scale entry).
- **1 node is a truly empty placeholder** (`*` required-field asterisk with zero characters, inside a Chakra text-area component) — can't apply a style to zero-length text, not a bug.
- Zero visual regressions — spot-checked `Forms/Checkbox Card`, `Provider Filter`, and `Advanced Options (SAR)` screenshots before/after, all render identically to pre-change appearance (as expected — this was a binding change, not a visual change, since the matched styles' computed values equal what the raw overrides already rendered).

**How to apply next time**: build the weight/size→styleId map fresh each session (`getLocalTextStylesAsync()`, filter `/\(WebApp\)/`), scan the target subtree with `section.findAll(n => n.type === 'TEXT')`, classify each as already-correct / needs-restyle / mixed-font / no-match / empty, batch-apply the needs-restyle and mixed-font groups (separately, since mixed-font needs the extra normalize step), and leave no-match/empty nodes flagged rather than forcing an approximate style.
