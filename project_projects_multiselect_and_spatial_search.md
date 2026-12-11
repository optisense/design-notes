---
name: project-projects-multiselect-and-spatial-search
description: "Projects 'Feature Parking Lot' ideas raised 2026-11-04: multi-select action bar for cart items, spatial/visual map search for orders, new-activity indicator, and a projects table filter panel — all early/unbuilt"
metadata:
  node_type: memory
  type: project
  originSessionId: design-sync-20261104
  modified: 2026-11-04T21:21:40.346Z
---

Several early-stage ideas Ryan sketched into a "Feature Parking Lot" section (Projects Figma file, fileKey `cb5IOR2lKvPIB7IJ1PKGWu`), reviewed at Design Sync 2026-11-04. None of these are committed scope yet — captured here so they aren't lost, not as decisions.

## Multi-select action bar (cart/order items)
When multiple items get multi-selected (exact selection mechanism — click/ctrl-click — not yet built), Ryan mocked a bottom action bar showing selection count, with bulk actions like tasking (once Collection Orchestration Phase 2 exists) or "save to my areas."
- **Real constraint**: multi-AOI archive search and multi-AOI order search aren't supportable today — those actions must be grayed out (or per Jackson's suggestion below, hidden) during multi-select.
- **Open usability bug Ryan flagged himself**: per-card action buttons (e.g. "New Image") stay visually enabled during multi-select even though it's unclear whether clicking one acts on just that card or the whole selection. **Jackson's answer, agreed by Ryan**: when items are multi-selected, disable/hide all individual per-card action buttons entirely and force any action through the action bar — don't leave an ambiguous per-item button active alongside a bulk selection.
- **Placement question, unresolved**: Ryan's mock put the action bar near/on the map panel; Jackson pushed back — the bar controls actions on the selected list items, not the map, so it reads confusingly separated from what it acts on. It probably belongs directly below/near the selected cards instead. **Next step**: Ryan is mocking a toolbar/menu version placed with the cards, to show side-by-side against the map-adjacent version for Asya.

## Spatial/visual map search (for "my orders"/import screens)
Two directions explored for letting a user search/filter orders by map area instead of only list/search-text, prototyped against the existing "Import from Orders" screen:
1. **"Search this area" button** (Google Maps pattern): an action-bar button that, when clicked, enters a mode with an orange outline around the visible map bounds; button becomes "Searching this area" (click to exit); the list on the left filters down to results within those bounds.
2. **Live filter-to-map toggle**: a switch near the search bar that, when on, continuously re-filters the list as the user pans/zooms the map (with a loading state between moves).
Jackson's reaction: liked both, but flagged that a blank/empty map with just a "search this area" button gives no context — orders aren't shown as markers/dots on the map at all today, so there's nothing to visually anchor the search against. Ryan agreed and pointed to a related gap:
- A **clustered map view** already exists in the codebase (was live for Umbra Open Data, since disabled; a related build existed in the old RESIN project before it was retired) — clusters of nearby orders show as numbered dots when zoomed out, resolving into real shapes as the user zooms in. Ryan has a working prototype of this (Claude-built) saved in Drive.
- Jackson's refinement: pair the cluster/dot treatment with a small text label (not just a numbered dot) for more context, similar to patterns already explored for Collection Orchestration's own AOI-state dots.
- Jackson considers concept 1 ("search this area" button, Google-Maps-style) the most common/intuitive UX pattern of the two and would start there if only one gets built; whether/how clustering ships is being treated as a possible V2, not blocking.

## New-activity indicator (Projects)
A lightweight idea for surfacing when a colleague has been active in a shared project (created it, added layers, etc.) — Ryan's rough sketch was a small dot to the left of the project name/row.
- **Jackson's concern**: this visually reads exactly like an unread-notification dot, which implies users should be able to dismiss/clear it without opening the project — not currently designed. Needs either a "mark all read" affordance or a rationale for why it behaves differently from a normal unread indicator.
- Captured as a placeholder to revisit, not designed further.

## Projects table filter panel
A filter panel was added to the projects list/table as a placeholder, copied directly from an unrelated file/project (Ryan called it "Tropic Thunder") — **the copied filter columns don't actually apply to the projects table** and need to be replaced with real ones. Candidates discussed: date range, tags (ordered by frequency of use, since projects already support free-text tags used today only for keyword search, not a real filter), and creator. Not built — Ryan flagged it as something a couple of people have already asked for.

**How to apply:** none of the above is committed scope — treat as a backlog of real, team-acknowledged gaps to pull from when Collection Orchestration Phase 2 / Projects multi-select work actually gets prioritized, not as designs ready to hand off.
