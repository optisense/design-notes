---
name: project-aoi-layers-bulk-manage-gap
description: "Real \"Areas of Interest\" tab (Bulk Manage mode) in Collection Orchestration already covers most of the multi-AOI-tasking-workflow-video's ask — documents what it already does and the 3-4 real gaps left"
metadata: 
  node_type: memory
  type: project
  originSessionId: 4af29214-9245-414f-9677-ec607cad2f51
  modified: 2026-10-23T14:01:49.116Z
---

Jackson shared a real screenshot (not a mockup from memory) of the **Areas of Interest tab** inside the Layers panel, Collection Orchestration file (`VoE2GKSPRffYrw8ZUsF24i`, node `1370:3835` region), in its **Bulk Manage** state. This corrects the earlier assumption in [[project_collection_orch_projects_entry]] that the multi-AOI list is card-based (Texas/Rotterdam/Alabama cards) — that may still exist elsewhere, but this is a separate, more table-like real view:

**What it already has:**
- Tab switcher: `Tasking` / `Areas of Interest` (with a count badge).
- `New AOI` entry row: Point / Rectangle / Polygon / Upload.
- A **"Select Multiple AOIs" toggle** ("Bulk Manage") — switching it on reveals a checkbox on every row (including inside file-import groups) plus `Select All` / `Deselect All` and a `Delete (n)` bulk action.
- Rows grouped by **imported file** (e.g. `central_tx_airfields.geojson` holding 2 AOIs), alongside standalone rows (Tribeca, Hoboken).
- Each row already shows real per-AOI status inline: area (`25 km²`), config state (`Not yet configured`), or — critically — **provider + resolution + confidence** once configured (`Planet, 50cm · 81-88%`, `SIIS, 50cm · 64-70%`). This is functionally the same "provider feedback as a confidence proxy" idea from [[project_multi_aoi_tasking_workflow_video]], already surfaced inline per row, not a separate screen.
- Per-row affordances: drag handle, visibility (eye) toggle, overflow menu, expand chevron.
- Map shows at least one AOI's bounding box highlighted (seen: Hoboken, `25 km²`) alongside the list.

**Real gaps against the workflow video's ask (not yet confirmed either way, need verification not more speculation):**
1. **Row→map sync direction**: unconfirmed whether clicking/hovering a row actually zooms/highlights that AOI on the map, or whether the one highlighted box is unrelated to list interaction. This is the single highest-value piece to confirm/build — it's the core of the video's "dynamic table synced to map" ask.
2. **Map→row sync (reverse direction)**: unconfirmed whether clicking an AOI shape on the map highlights/scrolls to its row.
3. **Bulk actions are Delete-only so far.** The video's ask was bulk order placement / bulk archive-checking across selected AOIs — not currently visible in the Bulk Manage toolbar.
4. **Status-line scannability at scale**: today it's one concatenated string per row (`25 km² · Planet, 50cm · 81-88%`). Fine at a handful of AOIs; worth watching (not yet solving) whether a true multi-column layout is needed once rows get to the workflow video's scale (5-10+ AOIs with mixed configured/provider states) — this is the open thread [[project_table_primitive_build]]'s column-oriented work could plug into, if it turns out real columns are needed.

**How to apply:** before building any new "dynamic table" UI from scratch, start here — most of the video's ask is already real. The next concrete step (2026-10-22 session) is exploring a column-style variant of this same component (node `1370:3835`), built as a new variant alongside the existing one rather than modifying the shipped version.

## Column-style exploration, built 2026-10-22 (same day)
Built two real exploration frames in the Collection Orchestration file (`VoE2GKSPRffYrw8ZUsF24i`), same page as `1370:3835`, as **separate new frames — the real `AOI Row (Expandable)` component was not touched**:

- **Wide version** (`1797:10337`, "AOI Rows — Column Style (Exploration)"): breaks the single concatenated status line into real columns — Name, Area, Provider, Resolution, Confidence — using cloned real instances (grip handle, visibility eye toggle, crosshair/overflow toolbar) so it's not a flat mockup. Demonstrated with the real example content from the Bulk Manage screenshot (Tribeca/Flatiron District/Cobble Hill). Natural width ~816px.
- **Narrow version** (`1800:10376`, "AOI Rows — Column Style (438px Narrow)"): same component, forced to the real docked-sidebar width (438px, matching `Layers Side Docked` at `3073:27553`). At this width, Name and Status both need single-line ellipsis truncation to fit — confirmed by screenshot that meaningful content (provider/confidence) becomes unreadable (`Planet, 50…`), which is real evidence for why a fixed 438px column table doesn't work for this data on its own.
- Jackson's proposed resolution: make the panel **dynamically resizable (drag to widen)**, progressively revealing full column content as it widens, rather than picking one fixed width. **Confirmed via `get_libraries` + `search_design_system`: no resize-handle or panel-divider component exists anywhere in Constellation** — this would be new interaction surface, not a reuse. Added a placeholder visual-only drag handle (plain rounded rect, node `1800:10463`) next to the narrow version as a stand-in, explicitly flagged as new-pattern-not-precedent.

**Open, unresolved from this session**: the actual column-collapse order as the panel narrows (which columns drop/merge first — Provider+Resolution+Confidence were kept merged as one truncating "Status" string at 438px, Name+Area stayed separate) was picked pragmatically for this exploration, not confirmed as the right order. Also unresolved: whether drag-resize is the right interaction at all for a docked sidebar (sidebars conventionally scroll vertically, not resize horizontally) vs. the earlier-floated alternative of horizontal scroll-within-row (reusing the already-built `❖ Table` primitive's overflow-fade + chevron pattern from [[project_table_primitive_build]]) — Jackson steered toward "dynamic/drag" over that alternative, but neither was built to completion.

**Real Figma gotcha hit along the way**: see [[feedback_figma_text_maxlines_silent_failure]] — `textNode.maxLines` silently fails to persist in this bridge; use `resize(width, singleLineHeight)` after `textTruncation='ENDING'` instead.

## Mocked into the real screen, same day (2026-10-22)
Jackson asked to mock the 438px column-style rows into the actual real screen "Phase 2 — Tabs (AOI selected)" (`1799:8698`) — real app chrome: side nav, map with 2 live AOI widgets (Tribeca/Hoboken), search bar, "NYC Port Activity · 2 AOIs" header, Tasking/Areas of Interest switcher, New AOI action row.

**Built**: cloned the whole screen → `1802:10684` ("Phase 2 — Tabs (AOI selected) — Column Style"), same page, original untouched. Inside the clone's `List` frame (`1802:10697`), removed the 2 original `AOI Row — Tribeca`/`AOI Row — Hoboken` instances (Expandable component, Collapsed variant) and the stray divider rectangles, and replaced them with clones of the already-proven 438px column rows from `1800:10376` (header row + the Tribeca row cloned twice, second one retexted to "Hoboken" via the font-load-then-edit recipe). **Kept the real data as-is** (both AOIs genuinely "Not yet configured" in this screen) rather than fabricating a configured example — deliberate, since the point was fidelity-in-context, not re-selling the provider-confidence idea again (already covered by the wide/narrow exploration).

**Screenshot-verified**: header row (Name/Area/Status) sits naturally directly under the existing "New AOI: Point/Rectangle/Polygon/Upload" row with no spacing conflicts; both data rows render with correct truncation (`Not yet co...`), real grip/eye/toolbar icons, and inter-row dividers — reads as a plausible in-product screen, not a disconnected component mockup.

**Not yet addressed**: this real screen only exercises the "not configured" status case for both AOIs — doesn't demonstrate the provider/confidence column payoff in situ (that's only shown in the standalone wide/narrow explorations above, using the Bulk Manage example data). The drag-to-resize affordance and column-collapse-order questions from the standalone exploration remain equally open here.

## Alignment cleanup, same day (2026-10-22)
Two follow-on fixes to the wide exploration (`1797:10337`), both from Jackson's direct review:
1. **All columns forced left-aligned** (Area/Resolution/Confidence had been right-aligned per the Table primitive's "numeric right-aligned" convention) — audited via script (`findAll` for `textAlignHorizontal !== 'LEFT'`) and confirmed 0 remaining non-left text afterward. Applied the same fix across the wide exploration, the narrow 438px exploration, and the mocked-into-real-screen `List` frame (scoped to just that frame, not the whole real screen).
2. **Real bug caught by Jackson, not by me**: Tribeca's merged "Not yet configured" cell (spanning where Provider+Resolution+Confidence sit on configured rows) was sized from the *original* build formula using Resolution=64px — but Resolution had since been widened to 90px (the earlier header-wrap fix) without recomputing this span. Result: Tribeca's row was 26px short, throwing off every row's trailing crosshair/overflow icon alignment. **Fixed by measuring real current widths, not recalculating from the original formula**: read Flatiron's actual Provider/Resolution/Confidence cell widths + the row's real `itemSpacing` directly off the live nodes (110+16+90+16+90=322, vs. the stale 296 the span cell actually had), then resized Tribeca's cell to the measured value. Screenshot-confirmed all 3 rows' trailing icons now land in the same column.

**Reusable lesson**: when one row's cell is a computed "span" standing in for N other rows' separate cells, any later per-cell width change (anywhere) silently invalidates that span's hardcoded formula — don't recompute spans from remembered constants, re-measure the real sibling cells' current widths at fix time.

## Ryan's reaction, 2026-10-22 2pm call
Showed Ryan the column-style exploration directly. He confirmed: "the table view is really nice... especially if you're confident the AOIs are correct... very powerful, and with multi-select or batch-select, this would be the way to go" — validates building toward real columns, not just the concatenated-string row.
- **No draggable left panels exist in the product except Rowan** (confirmed by Ryan, not just the earlier `search_design_system` check) — so Jackson's proposed drag-to-resize panel is new-but-precedented, not unprecedented.
- **Jump-to-layer auto-zoom-on-click (Kevin's ask)**: Ryan explained why Projects deliberately does NOT auto-zoom on row click today — they tried it, and with many annotation layers it felt too jarring/dynamic (zoom in on click, zoom back out clicking the image, repeatedly). But for a more single-item-at-a-time AOI workflow (less "see everything together" need), auto-navigate on click could reasonably work differently than it does in Projects.
- **Suggested fix for icon noise either way**: show the explicit nav/jump button only on hover, matching the existing drag-handle pattern (currently the only element in the row already behaving that way) — keeps the default row state clean without forcing the zoom-every-click behavior.
- Ryan also wants row actions to stay consistent between this view and Projects specifically so jumping between the two doesn't mean learning a different button each time.

**How to apply**: green light to keep developing the column/table direction. Open items: decide hover-reveal for nav icons, and whether this AOI-tasking context should actually auto-navigate-on-click even though Projects itself shouldn't.

**Same class of bug, found by re-checking the narrow version on request**: Tribeca's narrow row (`1800:10376`) was 436px wide against the other two rows' 438px, putting its trailing toolbar 2px left of the other rows' (x=332 vs x=334) — likely a rounding artifact from the FILL-sizing Status cell computing slightly differently for that row during the earlier truncation fix. Fixed by forcing `row.resize(438, row.height)` directly on the Tribeca row; toolbar now matches at x=334 on all three. **Checked the mocked-into-real-screen rows (`1802:10697`) for the same issue — clean, both at 440px/x=336**, since those were cloned from the already-corrected row. Worth proactively re-checking row-width consistency (not just text alignment) any time one row in this family gets resized or retexted independently of its siblings.
