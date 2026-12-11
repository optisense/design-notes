---
name: project-menu-component-exploration
description: "Ryan's Menu component set in Staging (2026-12-09), explored for Projects updates; variants, structure, examples, and what was not verified"
metadata:
  node_type: memory
  type: project
  originSessionId: 17813c54-7e37-4f25-9289-2c88ccc8fdf0
  modified: 2026-12-09T14:44:51.226Z
---

2026-12-09: Ryan explored a **Menu** component set in Staging (`DeV14owQKvNZY4rz0tRkCo`), section "Menu" (node `2220:1095`), driven by needs from the Projects updates. Jackson shared the link alongside the Rowan AOI Card work ([[project_rowan_aoi_card_popover]]). Looked only, no edits.

**Parts**
- `Menu/Item`: Size sm / md / lg x State Default / Hover / Disabled x Tone Default / Danger (18 variants). Leading icon, label, optional description line, optional trailing slot (shortcut like ⌘E, ⌘D, ⌘R, a chevron for submenus, a check, a radio dot).
- `Menu/Group Label` (sm / md / lg), `Menu/Separator`, `Menu/Group` (slot of items), `Menu` container with an `Items` slot.
- Examples on the board: trigger + menu (Actions: Edit, Duplicate, Download, Share >, Delete), checkbox items (sm, "Show columns" + "Reset columns"), with descriptions ("Area of interest": Search archive, New tasking order >, Rename, Download AOI, Delete area), hover on a described row, open submenu (`Menu.TriggerItem`, "Share as": Copy link / Send by email / Export GeoTIFF), radio items (`Menu.RadioItemGroup`, "Sort by"), Size=lg.
- Names map to Chakra v3 Menu parts (TriggerItem, RadioItemGroup). Light and dark checks are included, both on `Shadows/md`.

**Not verified:** token and text-style bindings, whether Menu is published to Constellation or Staging-only, how the Projects screens consume it, and the Menu/Item description variant sizes (47px rows with a description vs 33px without).

**Why:** Projects updates need row/overflow action menus; this is Ryan's Staging take.
**How to apply:** If building Projects action menus or swapping existing menus, start from node `2220:1095` and confirm publish status first. Relates to [[reference_design_system_components_core]] and [[project_alerts_toasts_chakra3_alignment]] (same Chakra v3 alignment effort).

## Comparison vs Constellation (checked 2026-12-09, structure only, no token/style bindings)
Constellation (`Wp2S9zsRL4Xkc6l0G4oqjd`) already has `Overlays/Menu` (set key `d852815d...`, updated 2026-12-04) and `Overlays/Menu/Item` (key `38fc72a7...`, updated 2026-11-25).
- **Constellation Item:** only Divider yes/no and Title yes/no variants; Icon, Image, Selected Item are booleans. No size, hover/disabled or Danger tone.
- **Constellation Menu:** `Num of items` variant (2 to 7), fixed heights, no slot. No Group Label, Separator, Group, submenu or radio.
- **Ryan's:** Size x State x Tone (18), slot-based Menu, Group Label / Separator / Group parts, shortcuts, descriptions, checkbox/radio/submenu patterns. It is a fuller rebuild, effectively the slot-based successor.
- **Unchecked:** token/text-style parity, whether product screens use the current Constellation Menu (swap impact), and whether Ryan intends replace vs. coexist.

## Same check for AOI Card / Popover
Nothing equivalent in Constellation. `Rowan/Message Block` has 18 Types and none is an AOI card; only `Atoms/AOI/Save Button` exists. Constellation Tooltip is scoped to brief hints, so it can't stand in for the popover. Would be new components (`Rowan/Message Block/AOI Card`, `Rowan/AOI Popover`). See [[project_rowan_aoi_card_popover]].
