---
name: feedback-figma-autolayout-child-positioning
description: "Setting x/y directly on an auto-layout child is silently ignored (or worse, treated as a flow insertion) — wrap in a padding frame instead, matching the target file's own convention"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 80ef15e8-93b1-45e6-89b6-ce57c0adeae7
  modified: 2026-10-21T14:36:17.211Z
---

Recurring gotcha across multiple Figma build sessions (Collection Orchestration, Table primitive, SAR/Thermal Tasking work): when a parent frame has `layoutMode` set (HORIZONTAL/VERTICAL auto-layout), a child's `x`/`y` cannot be set directly unless that child's own `layoutPositioning` is `'ABSOLUTE'` — otherwise the auto-layout engine recomputes its position on every flow pass and silently overrides the manual value back to wherever the flow places it (usually flush to the padding edge, i.e. `x=0`).

**Why this keeps recurring**: many "cards" in these Tasking files look like they have simple absolute-positioned children (each top-level section sits at a specific x/y in the metadata dump), but the *parent itself* is often auto-layout with zero padding — so children just happen to render at consistent positions that look manual but aren't. Don't infer "this frame uses absolute positioning" from a metadata dump alone; check `layoutMode` directly before assuming you can set a child's `x`.

**The fix, in order of preference:**
1. If the child should really be an overlay (independent of flow), set `layoutPositioning = 'ABSOLUTE'` on it *before* assigning `x`/`y`.
2. If the child should participate in the flow but needs internal inset (e.g. a 16px left/right gutter matching sibling content), don't fight the flow — wrap the real content in its own full-width frame that matches the parent's width, and inset the real content *inside that wrapper* via the wrapper's own manual child positioning (which works fine, since the wrapper itself is a non-auto-layout — or differently-configured — container). This matches the convention already used throughout the Tasking sidebar components (e.g. "Timezone helper wrapper" is full-width, its child "Timezone helper" is inset at `x=16`).

**How to apply**: before setting `x`/`y` on any node you're inserting into an existing file's flow, check the target parent's `layoutMode` and the sibling convention (does content span full width and inset internally, or does it get placed at a real offset?) — match what's already there rather than guessing.

**Recurred again, 2026-10-21, Individual-to-Organization file**: a form's "Body" frame looked exactly like manual/absolute positioning from a metadata dump (every child had a clean, sequential, non-overlapping `y`) — it was actually real `VERTICAL` auto-layout (`itemSpacing: 20`, children all `layoutPositioning: 'AUTO'`). Setting `checkbox.y = ...` directly appeared to silently no-op across several follow-up script calls, and worse, the value kept drifting further (1030 → 1228) each time a new sibling got `appendChild`-ed elsewhere in the same frame — because every append reflows the *whole* stack by array order, so a manually-assigned `.y` that happened to "stick" after one append was really just the auto-computed flow position for that moment, re-overwritten again on the next mutation. Spent two failed attempts trying to fix it by re-assigning `.y` with fresh math before realizing the assignments were cosmetic no-ops the whole time. **Fix:** stop computing/assigning `.y` entirely on `AUTO`-positioned auto-layout children — use `parent.insertChild(index, node)` to fix *array order* instead, and let `itemSpacing` + padding produce the correct `.y` for free. For a child that needs a *tighter* internal gap than the frame's uniform `itemSpacing` (e.g. a headline sitting 8px above its own supporting copy, inside a frame that otherwise uses 20px between all its fields), don't fight the parent's single spacing value — wrap just that pair in their own small auto-layout sub-frame with its own `itemSpacing`, inserted as one flow child (mirrors the existing "Domain Field + Helper" wrapper pattern already used elsewhere in the same file for an input+helper-text pairing).

Related: [[project_thermal_provider_designs]], [[project_collection_orchestration]], [[project_table_primitive_build]], [[project_individual_to_org_transition]]
