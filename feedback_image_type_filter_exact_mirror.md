---
name: feedback-image-type-filter-exact-mirror
description: "Image Type Filter component must be an exact structural clone of Tasking/Sensor Selector, not just similar in spirit — but Checkbox Card's selected-stroke weight stays 1px, don't copy Radio Card's 2px"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: a4a25bd0-dfec-463f-b807-703748f0533e
  modified: 2026-10-01T19:55:56.443Z
---

`Tasking/Image Type Filter` (Screen Archive assembly at node `46:907`, Staging component `Tasking/Image Type Filter` `222:881`) must be built as an **exact structural clone** of `Tasking/Sensor Selector` (Staging `195:860`) — same slot mechanism (`component.createSlot()`), same container/padding/sizing structure, same naming conventions — with the ONLY difference being the item inside each slot: a checkbox-based card (`Forms/Checkbox Card`) instead of `Forms/Radio Card`.

**Why:** Jackson explicitly said "remember this" when correcting a prior pass that built a custom bordered-checkbox-card from scratch instead of literally mirroring Sensor Selector's real node tree. "Similar" or "same visual result" isn't sufficient — the actual Figma structure (slot, container hierarchy, property model) should match 1:1 apart from the swapped control.

**How to apply:** Before building or fixing any new slotted selector-style component in this design system, fetch full `get_metadata` on `Tasking/Sensor Selector` (`195:860`) first and treat it as the literal template to copy node-by-node, rather than reconstructing an approximation from a live-app screenshot alone. This generalizes beyond Image Type — any future "just like the sensor selector" component request should start from this same literal-clone approach. See [[project_design_system_audit]] for the broader Pass Opportunity Settings rebuild this belongs to.

**Correction, 2026-10-01 — "exact mirror" does NOT extend to stroke weight on the selected state.** Ryan flagged (via Figma comment) that `Forms/Checkbox Card`'s `Selected=True` variant had regressed to an orange 1px outline (wrongly bound to the legacy `theme/brand/border highlight` token). The color/token fix is real: it should bind `border/border inverted` (black), same semantic token as `Forms/Radio Card`'s `Selected=True, Position=Left (SkyFi)` variant. But Jackson corrected the first attempt at this fix, which also copied Radio Card's `strokeWeight: 2` — Checkbox Card's selected stroke should stay **1px**, not 2px. So the mirror rule applies to structure and color-token choice, but each component can have its own correct stroke weight — don't assume every numeric property should match Radio Card 1:1 just because the token does.
