---
name: data-table-graduation-20261207
description: "Dec 7 2026: row-based table primitive graduated from Staging to Constellation as Data Display/Data Table*, Mosaic swapped over, what's left to clean up"
metadata:
  node_type: memory
  type: project
  originSessionId: 2853a05d-41bf-4266-bff1-f1d99e5eb885
  modified: 2026-12-07T23:57:56.858Z
---

On 2026-12-07 the row-based table primitive ([[project_table_primitive_build]]) was graduated into the Constellation Library (fileKey `Wp2S9zsRL4Xkc6l0G4oqjd`, page "Data and Analytics", section "Table Components"). Jackson did the cut-paste and publishes; I did renames, checks and the Mosaic swap.

**Source of truth was Staging, not Rowan in Commercial.** Mosaic's instances pointed at the Staging copies (shell key `30e3e464`). Rowan in Commercial had a Nov 25 duplicate set (keys `b47fa9e7`, `cd5c16e0`, `7b8b195d`, `51bccb8f`); Mosaic also used 22 of its cells and 1 of its Highlights per frame. Staging's `Table Row` set (State Default/Hover/Selected, Dec 3) is the newer row.

**New names (Constellation, published):** `Data Display/Data Table` (key `f5011959`), `Data Display/Data Table Row` (set `b4f85ff1`, 3 States), `Data Display/Data Table Cell` (set `58fbae0e`, 10 variants, Type x Size M/XS, properties Hover, Selected, one `Content` slot, Type, Size), `Data Display/Data Table Row Highlight` (`66825d12`). Highlight stays published (not dot-prefixed) because it's placed directly on screens. Same renames were applied in Staging and (earlier, less usefully) Rowan in Commercial.

**Chakra sandbox tables retired:** the old Constellation `Data Display/Table`, `/Table/Cell`, `/Table/Columns` were unused Chakra references (only use: a "table examples" demo frame) and were moved to the Retired page.

**Mosaic swapped (7 frames, 11 shells, 219 rows, 1533 cells, 7 highlights):** both Mosaic pages (First Pass Flows, Sandbox) now use only the Constellation components; Components and Examples pages have none. Geometry verified identical before/after. Gotchas: [[feedback_figma_swapcomponent_and_slot_gotchas]].

**Still open:**
- Cell size L (Projects density) not built; AOI rows (~51px, 30px thumbnail, two-line cell) in CO need it or a custom cell.
- Old copies not yet retired: Staging (`Table`, `Table Row`, `Table Cell`, `Table Row Highlight` plus the older experiments `Table`, `Table (v2)`, `Table Column`, `Table Column (v2)`, `Table Cell (v2 top-aligned)`, `Rowan Table`) and Rowan in Commercial `❖ Table...`. I scanned only Mosaic and the Constellation file, NOT the CO file or Rowan in Commercial, so check those before retiring.
- Constellation cleanup: delete `.Data Table Cell (old, unpublished)`; retire the stray `Table` and `Table Column` that came across from Staging.
- Cell and Highlight still bind to a remote hidden `Table Row Highlight` variable collection (highlight-fill/highlight-stroke) from Staging; Constellation has no local copy, so it could orphan when Staging's copy goes. Not confirmed as a publish blocker (Highlight published fine).
- Mosaic's check passed only on geometry; a visual pass of the real frames wasn't done.

**Why:** Jackson wants the CO AOI tables built on "our table component", and the primitive had to live in the real library first. See [[project_co_componentization_plan]].

**How to apply:** use the `Data Display/Data Table*` components from Constellation for any new table; don't build on the Staging or Rowan in Commercial copies. Ryan should review before the old copies are retired.

## Later on 2026-12-07 (supersedes the open list above)
Done and verified after Jackson's republish: all four `Data Display/Data Table*` still resolve from the library; Constellation now has its own local `Table Row Highlight` variable collection (Light/Dark, values copied from Staging; 42 bindings rebound, none left on Staging's); old `.Data Table Cell (old, unpublished)` deleted; stray `Table` and `Table Column` moved to Retired as `.Retired/...` and no longer resolve. Mosaic's highlight instances override the fill with `theme/brand/bg selected` (peach), so the variable change did not affect them.
Still open: Ryan review, then retire Staging and Rowan in Commercial copies (CO file only subscribes to Constellation, so it can't hold them; Rowan in Commercial screens not scanned); Cell size L; visual look at the real Mosaic frames.
Note: the Rowan in Commercial masters (`❖ Local Components` page, `3115:2580`, `3116:2554`, `3116:2556`, `3116:2566`) were renamed to the `Data Display/Data Table*` names earlier on 12/7, so they now share names with the Constellation ones but have different keys. Jackson hasn't decided whether to revert those renames or retire them; retiring waits on Ryan's review and a scan of Rowan in Commercial's screens. Recheck on 12/7 after the final publish passed: all four Constellation components resolve, the new `Table Row Highlight` collection is in the library, old/stray ones don't.
