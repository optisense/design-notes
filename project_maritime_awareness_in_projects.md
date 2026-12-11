---
name: project-maritime-awareness-in-projects
description: "Figma exploration for Maritime Awareness inside Projects (AIS tracks, vessel detection, timeline scrubber, map annotations) — fileKey cb5IOR2lKvPIB7IJ1PKGWu, node 612:32036, studied 2026-10-05"
metadata: 
  node_type: memory
  type: project
  originSessionId: 0c44ad4c-207a-4d22-8624-1f3c7f65d3d4
  modified: 2026-10-05T16:09:02.372Z
---

Companion to [[reference_workspace_projects_design]] (the shipped Projects MVP) — this covers the **Maritime-specific layer on top of Projects**: AIS tracks, optical/SAR vessel detection & classification, a combined timeline scrubber, and map annotations. Lives in the same Figma file, **"Projects in Commercial"** (fileKey `cb5IOR2lKvPIB7IJ1PKGWu`), canvas **"👉 🟢 Maritime Awareness 1.0 • Crawl (September Demo)"** (`612:32036`) — 🟢 = reviewed/kicked off with eng, per [[reference_skyfi_design_process]]'s status-circle convention. Per the PRD ([[reference_workspace_projects_design]]), "Maritime-specific rendering and interaction do not gate the Projects release" — this is the layer that extends the shipped MVP for the Maritime use case specifically, not a blocking dependency of it.

**Recurring example project used throughout: "Zhoushan Port Activity"** — a real-feeling scenario (Zhoushan, a major Chinese port, ~29.9°N 122.0°E) with a mixed layer stack: Maritime AIS, Optical Vessel Detection, Optical Building Detection, SAR Vessel Detection & Classification, plus their source images from real named providers (Vantor, Planet, ICEYE US). "Optical Vessel Detection" and "Optical Building Detection" are SkyFi's own in-house analytics — same ones covered in the "PRD: SkyFi Object Detection v2.0" doc (Confluence, seen 2026-10-05 in a recent-pages scan, not yet read in full) that revises SkyFi's three in-house optical detection models (Vessels, Buildings, Vehicles).

## Canvas structure (8 sections, by y-position)
1. **Project v1 Basics** (`828:62170`) — empty-state and alternative-empty-state variants, a right-click context menu exploration, a conceptual timeline frame.
2. **Project Import and Layers** (`828:63315`) — Import, Image Layers, Image Layer Selected/Right-Click/Menu, Remove-Dataset-from-Project (confirmation modal), a SAR image example.
3. **Optical Vessel Detection (SkyFi Vessel Detection)** (`920:72967`) — 4 variant screens plus a Color Picker frame and an isolated Analytics-overlay frame.
4. **Vessel Detection and Classification (SATIM OREC)** (`925:78043`) — same "Project • Image Layers" shell, SATIM OREC is the SAR detection/classification vendor.
5. **Maritime AIS (Spire)** (`1020:79680`) — the richest section; track-rendering styles, timeline scrubber, slider concepts, an explicit error state.
6. **Additional Map and View Settings** (`928:81020`) — Project Properties panel (basemap/labels/grid/etc.), Scale Bar explorations.
7. **Map Annotations** (`934:23932`) — Marker/Text/Drawing/Shape/Measure, default + hover rows.
8. **WIP/Parking Lot** (`1110:119725`) — explicitly parked ideas, incl. an "OREC • Expand Properties and Filters" ask — not committed, don't treat as scoped.

## Maritime AIS (Spire) — the core Maritime layer
The Layers panel for an AIS layer, selected/expanded, shows a **Layer Properties** panel distinct from an image/analytic layer's:
- **Style** dropdown with 3 real options: **Lines**, **Dots**, **Chevrons** (chevrons/arrowheads were also explored as separate named frames — Style is the one surviving, consolidated control, not three separate components).
- **Glow** toggle (on/off) — a visual treatment, independent of Style.
- **Tails** dropdown, **only shown when Style = Dots** — a duration picker (e.g. "15 minutes") controlling how much trailing track history renders behind each current-position dot. This is the concrete mechanic behind "AIS Dots • With Tails."
- Below the style controls, read-only **analytic metadata**: Analytic name, Results (point count, e.g. "1256 points"), Data Type (Vector), Start Date.
- Name / Layer Color (hex swatch) / Opacity are the same generic fields every Layer gets, not AIS-specific.

**"Too large to display" state, confirmed exactly as the PRD describes it** (see [[reference_workspace_projects_design]]'s Layer-states note): a red warning badge inline on the Layers-panel row AND duplicated in Layer Properties, text "This layer is too large to display. Reduce the display range, or download the CSV." The map itself shows a centered "Cannot be displayed" pill over the layer's bounding box (a dashed-outline rectangle), not a broken render. The per-layer **⋮ overflow menu** is real and consistent across layer types: Hide on map, Zoom to layer (both grey/disabled in the too-large state), Download GeoJSON, Bring to front, Send to back, and a red **Remove from project** destructive action at the bottom.

**Always-on map Legend** (bottom-right overlay, distinct from the Layers side panel): one row per visible layer — color swatch, name, and a one-line summary (detection count or date range). Present in every Maritime screen seen, including — oddly — the "No Layers" empty state screen, where it still showed 3 legend rows with no corresponding layers. Likely a stale leftover in that one exploration frame rather than an intended empty-state behavior — worth a sanity check if that empty state is ever built for real.

**Timeline/scrubber, confirmed as a real built pattern, not just a concept**: a horizontal bar docked under the map, with a day-tick axis (e.g. "May 1 … May 25"), a **purple highlighted range band** labeled with the active layer's name + date range (e.g. "Maritime AIS 01 May 2026 – 25 June 2026"), and small colored icon markers plotted above the axis at specific dates — these represent discrete-capture datasets (optical/SAR images) sitting on the same timeline as the AIS layer's continuous date range. One combined timeline for both continuous (AIS) and point-in-time (imagery) data.

**3 unresolved alternative designs for time-range selection**, not yet decided between: "Slider Range Concept," "Slider Time Segment Selector • Option 01/02/3." Treat these as live open options, not a settled pattern — check with Ryan/whoever owns this before building against any one of them specifically.

**Vessel detections render as rotated bounding-box rectangles** (matching each vessel's actual heading/orientation), not point pins/markers — confirmed by isolating the Analytics overlay layer alone. Optical Vessel Detection = red; SAR Vessel Detection & Classification = teal/blue (matches the legend swatches).

## Project Properties panel (Additional Map and View Settings)
Shown when nothing/no Layer is selected (as opposed to Layer Properties, which is per-Layer). Real toggles, confirmed rendered (this was previously an open "not yet confirmed" question in [[reference_workspace_projects_design]]'s earlier Figma-only entry — now resolved):
- **Basemap** dropdown (Satellite confirmed; other options not yet screenshotted).
- **Labels**, **Scale Bar**, **Coordinate Grid**, **Grid Overlay**, **North Arrow** — five independent toggles.
- Footer metadata: **Created by** / **Created on** (e.g. "Asya Mars" / "2026-02-24 12:36") — the Project's own attribution, shown here rather than in a separate settings area.
- A separate **"Scale Bar Explorations"** frame exists alongside — presumably alternate visual treatments for the scale-bar control itself, not yet reconciled into the main flow.
- One exploration frame (the "No Layers" empty state specifically) has an **"Export PNG"** button in the header next to "Import from Orders" — not mentioned anywhere in the released PRD (which explicitly excludes "Project package export" from MVP). Likely a speculative addition in this one frame rather than confirmed scope — flag before assuming it's real/shippable.

## Map Annotations
Five types match the PRD's released annotation list exactly: **Marker, Text, Drawing, Rectangle (Shape), Measure**. Each gets the same **Layer Properties**-style panel (Name, Layer Color swatch, Opacity) plus a type-specific field (Drawing's pen tool, a measurement reading like "1,259 m" for Measure) and a real **"Added by: [Name]"** attribution line — confirms annotations carry per-creator attribution in the UI, consistent with the PRD's "shared with other authorized Project users" line.

**Sticky-note design notes found directly on the canvas** (real, dated reasoning, not inferred):
- On the main Annotations frame: *"Mostly ported from RESIN. Need some basic cleanup but largely consistency ready to go for v1 prototype."* — confirms this annotation UI is adapted from Rowan/RESIN's existing dark-mode patterns (cross-reference [[project_rowan_shipped_baseline]]), not built from scratch for Projects.
- On the Hover-states frame: *"Need a consistent hover effect. We have rectangle for some in RESIN already, suggest extending. Perhaps orange to match selection of archive imagery on map? Or something unique? Show label on hover regardless of switch setting."* — three real open questions: (1) whether hover highlight should reuse the existing orange archive-image-selection color or get its own, (2) whether a label-visibility toggle should still show the label on hover even when "off," (3) general hover-treatment consistency across the 5 annotation types. Not resolved as of this read.

Note: in the Layers panel screenshots, an annotation (e.g. "MARKER 1") appears **in the same visual list as data Layers** (SAR Vessel Detection & Classification, SAR Image) with its own row and Layer-Properties-style panel — even though the PRD is explicit that annotations are "excluded from Layer count" and aren't Layers. Likely means the single list UI houses both for editing convenience while the backend/count still excludes annotations — worth confirming before assuming the visual grouping maps 1:1 to the data model.

## Project Import and Layers section — notable screens
"Project • Remove Dataset from Project" includes a real confirmation-modal copy: *"This will remove Optical Image · Vantor from the active project. All purchased data will remain accessible in My Orders."* — directly matches the PRD's soft-removal guarantee ("Removing a Layer removes only the Project reference... underlying Dataset remains available"). Other screens in this section (Import, Image Layers, Image Layer Selected/Right-Click/Menu) match [[reference_workspace_projects_design]]'s existing Import-flow entry — same shell, no major contradictions found.

## How to apply
This file is the Maritime-specific extension; for the base Projects MVP contract (permissions, data model, released scope) go to [[reference_workspace_projects_design]] first. Three genuinely open/undecided things worth flagging if picked up for real work: (1) the 3 competing timeline/slider interaction options, (2) the annotation hover-color/label-on-hover questions, (3) whether "Export PNG" is real scope or a one-off exploration. Section 8 (WIP/Parking Lot) exists but wasn't explored in depth this pass — check it directly before assuming its contents (e.g. the OREC filter/property-expansion idea) are out of scope rather than just parked.
