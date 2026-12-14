---
name: project-mosaic-cart-card-readiness
description: "Staging .Cart/Item/Existing Image Mosaic (1797:857) badge fixed and prepped for Constellation 2026-12-11; plan is a Type=Mosaic variant on Cart/Item, not yet moved"
metadata:
  node_type: memory
  type: project
  originSessionId: 0ff9a3f1-50c7-4875-92a4-b1572bd71ec3
  modified: 2026-12-14T18:50:19.686Z
---

Staging component `.Cart/Item/Existing Image Mosaic` (`1797:857`, file `DeV14owQKvNZY4rz0tRkCo`, Cart page). Related: [[project_mosaic_ordering_prd]], [[project_order_cart_receipt_audit]].

**Done 2026-12-11:**
- Stack badge (layers icon + scene count, `1797:892`) was clipped: 25px tall at y=98 inside the 120px clipping left group. Fixed: text now `Semibold/XSmall`, 32x22, inset 4px from the thumbnail bottom-right (absolute, constraints MAX/MAX). No Constellation precedent for a count badge on a thumbnail (`Data Display/Badge` is a text label only), so it stays a one-off.
- All raw padding/gap/radius bound to Constellation `spacing/*` and `radii/sm` (5 and 3 snapped to 4); audit now 0 raw text, fills, strokes, spacing, radii; no deprecated instances.
- Added text props (Title, Scene Summary, Scene Count, Price, Toggle Label, Caption), Show Caption, Show Scenes (bound to the new `Scenes` slot holding both scene cards), Toggle Chevron swap; component-only description. Verified via an instance render, not the bare master.

**Follow-up 2026-12-11:** badge now lives in an auto-layout `thumbnail` frame (bottom-right, spacing/2 padding, no absolute position). Component is now a set `2535:1813` with `Type=Mosaic, State=Default|Invalid|Loading` (mirrors published Cart/Item: Invalid/Loading dim left group, price, metadata grid, plus the toggle row and Scenes slot (my call) to 50%, Remove stays full; Loading adds the published Inline Progress Spinner centered). Props merged cleanly on combine, one Scenes slot property. Descriptions on the set; audit clean.

**Ryan's "missing component" dealbreaker, fixed 2026-12-14:** his 12/11 and 12/14 comments (on the Mosaic card) = every Metadata Field instance showed "Restore main component". Cause: the master `.Building Blocks/Cart Item/Metadata Field` (`1706:847`) had been deleted from the canvas (parent null, unpublished) while instances still pointed at it. Restored by cloning the orphan onto the Cart page below the set (`2821:17929`, same props/description) and repointing all ~132 instances (Cart 81, Icon Playground 27, My Orders 24); sizing/text/icon verified identical per instance. Mosaic set + Cart page now have zero orphaned mains. Still dot-prefixed and unpublished, so it must graduate with the card. See [[feedback_figma_orphaned_main_component_detection]].

**Not done / open:** (State variants above are now done, ignore that gap below) still dot-prefixed and unpublished. Plan is to add it as `Type=Mosaic` on the published `Cart/Item` set (edit in place, heads-up in #design-internal, Ryan review per [[feedback_constellation_publish_workflow]]); Cart/Item also has `State=Default|Invalid|Loading`, which the mosaic card does not have yet. Its metadata grids still use the Staging `.Building Blocks/Cart Item/Metadata Field`; on graduation they must point at the Constellation copy (same props; swapComponent worked with zero size change in the Mosaic file). The Mosaic file's own `Cart/Item v2` frame is a separate hand-built copy.
