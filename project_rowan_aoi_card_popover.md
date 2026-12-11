---
name: project-rowan-aoi-card-popover
description: "Ryan's new Rowan AOI Card (6 states) + AOI Popover (3 states) built in Staging 2026-12-09; where the Resources designs in Rowan in Commercial use them; open area-mismatch (25 vs 500 km²) and unverified instance-vs-detached question"
metadata:
  node_type: memory
  type: project
  originSessionId: 17813c54-7e37-4f25-9289-2c88ccc8fdf0
  modified: 2026-12-09T14:44:09.766Z
---

2026-12-09: Ryan built new Rowan components in **Staging** (`DeV14owQKvNZY4rz0tRkCo`), section "Rowan AOI Card Review" (node `2305:7548`) to fit the new Resources designs. Jackson looked, did not edit anything.

**Components**
- `Rowan/Message Block/AOI Card`, 348x116, 6 states: Default, Hover, Saved, Loading, Cleared, Preview Error. Thumbnail with AOI outline, name, area, "Save" + "Go to: Tasking / Archive" links. Saved shows "Saved ✓"; Cleared is dimmed with orange "AOI cleared"; Preview Error shows a broken-image icon in place of the thumbnail.
- `Rowan/AOI Popover`, 320x266, 3 states: Default (Mapbox map + AOI box, name and region header), Loading, Map Error.

**Where used** (Rowan in Commercial `iMCMHXCIhInH1D1DEb0bYu`, page "Resources and Context" `1502:14871`, section "AOI Preview In Chat" `3180:55615`): card appears inline in Rowan chat replies (Saved frame `3309:67933`, Cleared frame `3180:55676` paired with an "AOI removed" toast with Undo and Rowan confirming in chat). Same section has "B · AOI chip state explorations" (composer chip remove X, tasking-page lock RWN-679, overflow/popover for multiple AOIs). The "Resources in Chat" section (`3180:25096`) was not opened.

**Open items**
- Saved frame shows the card at **25.00 km²** while the chat text and composer chip say **500 km²**. Placeholder data or a real binding gap, undetermined.
- Not verified whether the chat frames use live instances of Ryan's components or detached/older copies. Check before any swap (see [[project_rowan_in_commercial_component_swap]]).
- Only 2 of 7 chat frames were opened.

Related: [[project_rowan_resources_skills]], [[project_rowan_poi_actions_build]], [[reference_design_system_rowan_feature]]

**Why:** Part of the Rowan Resources design work; these are the Staging components the Resources screens should be built from.
**How to apply:** When asked about the AOI card/popover/chip or swapping Resources frames to real components, start from the node IDs above and verify instance status first.

**Constellation comparison (2026-12-09):** no AOI card or popover exists in Constellation; `Rowan/Message Block` has 18 Types, none AOI. These would be net-new. Menu comparison in [[project_menu_component_exploration]].
