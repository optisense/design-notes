---
name: feedback-figma-absolute-paints-over-static
description: "In a Figma auto-layout frame, an ABSOLUTE-positioned child always paints in front of normal-flow (static) siblings, regardless of child-array index — same as CSS position:absolute, not simple z-order-by-index"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 336d9920-fac6-4165-8e5f-a6db68e0d1b4
  modified: 2026-11-10T18:22:56.623Z
---

Hit twice in [[project_mosaic_ordering_prd]] building the mosaic map/card selected-state visuals.

**The gotcha:** inside an auto-layout (`layoutMode !== NONE`) frame, setting a child's `layoutPositioning = 'ABSOLUTE'` pulls it into its own paint layer that always renders **in front of** every normal-flow (static) sibling — even if that absolute child is `insertChild(0, ...)`'d to be first in the children array. This mirrors CSS `position: absolute` semantics (positioned content paints after static content in the stacking order), which is easy to forget since Figma's docs frame `layoutPositioning` as purely about layout/flow, not paint order.

Concretely: tried to add a full-size `ABSOLUTE` "Selected Background" rectangle as child index 0 of an auto-layout card, expecting it to sit *behind* the card's real content (thumbnail, text, price button) the way a lower array index normally would. Instead it fully obscured everything — a solid, opaque-looking cover — because being `ABSOLUTE` lifted it above all the static children regardless of index. Confirmed by isolating: a small absolute rectangle rendered fine (nothing to hide behind); a full-bleed absolute rectangle at any index covered all static content; a non-absolute (normal flow) rectangle at index 0 correctly rendered behind, but pushed the layout (added unwanted height).

**Fix / how to apply:** never use `ABSOLUTE` positioning for a "background/backing" layer you want to sit *behind* static content in an auto-layout frame — it will always paint in front, no matter the child order. Options that actually work:
1. **Put the "selected" look on the container's own `fills`/`strokes`** instead of a separate overlay child — a frame's own background always paints behind all its children, with zero z-order ambiguity. This is what ended up working for the Archive/Image Card selected state (just set `card.fills`/`card.strokes` directly to the state's tokens — no detach, no overlay, no z-order fight).
2. If you genuinely need a decorative overlay in *front* (a gradient fade, a checkbox badge, a cursor annotation), `ABSOLUTE` is the right and reliable choice *precisely because* it paints on top — that part of the mechanism is a feature, not a bug, when front-layering is what you want (e.g. the CO-style gradient-fade "shadow" above a pinned footer, or a checkbox badge on a thumbnail).

Related but distinct from [[feedback_figma_overlay_clipping_and_zorder]] (that one is about `clipsContent` defaults and paint-order-by-sibling-position among *static* nodes); this one is specifically about the static-vs-absolute stacking rule itself.
