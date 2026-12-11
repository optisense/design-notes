---
name: project-purchase-awareness-blackbear
description: "Dominic's Black Bear PRD-04 'Organizational Asset Purchase Awareness' flow — nearing eng handoff, reviewed 2026-09-14; not Jackson's build but a design-sync review he participated in"
metadata: 
  node_type: memory
  type: project
  originSessionId: 1c1171d7-d589-49d1-8773-95a4d4adab68
  modified: 2026-09-14T21:01:01.425Z
---

Reviewed in the 2026-09-14 design sync (Jackson + Ryan Arnaudin + Dominic Distretti) as one of a couple of items nearing engineering handoff, surfaced from the biweekly CX/planning meeting (see [[reference_skyfi_planning_cadence]]). This is **Dominic's design**, not Jackson's — captured here in case Jackson gets pulled into related work (it touches the same AOI/tasking/archive surfaces other projects of his live in) or asked about it later.

**File:** Black Bear PRD cluster share file (a single Figma file holding 3 requirement docs Dominic grouped together); this specific page is **PRD-04, "Organizational Asset Purchase Awareness."** PM: AIA (per Ryan, though Dominic initially conflated her with "Ann" from the broader Black Bear work).

**Why it exists:** government customers (Black Bear context) want to avoid redundant imagery purchases across their own org — i.e. before tasking or buying an image for an AOI, surface whether the org already owns something relevant (an existing archive image or a prior tasking) for that same area.

**The flow, as reviewed:**
- User draws an AOI in **Tasking**. A button below the AOI controls shows a count of previously-acquired images with meaningful overlap (an overlap threshold applies — Ryan recalled roughly ~70%, not confirmed exact).
- Clicking it opens a floating panel, **"Previously Acquired Imagery"** — cards borrowed directly from Archive Images UI (hover shows footprint, chevron expands/collapses to a low-res render on the map).
- Same button can stack alongside other AOI-level alerts (e.g. AI errors).
- The identical interaction pattern is also applied to **Archive Images** screens, not just Tasking — deliberate consistency, not two different builds. Ryan and Dominic both confirmed this was the right call ("really like the consistency of it").
- Clicking into a result only routes to **the originating order** — there is no separate detail view; Ryan asked to remove a details-tab affordance since it's redundant with that.

**Real gaps/decisions from this review:**
1. **Result set mismatch bug, resolved as intentional:** frame 2 showed tasking SAR but results including optical imagery. Dominic initially thought this was his own mistake, but checked AIA's own comments in the file — she'd explicitly reversed an earlier stance: results should include **all image types/sensors that overlap the AOI**, not just the sensor type the customer is currently tasking. Dominic to fix the mockup to actually show a SAR+optical mix (currently only shows SAR, an oversight).
2. **New requirement surfaced from that fix: need to message that results are unscoped/"all types."** Both Ryan and Jackson flagged that showing mixed sensor types without any explanation could confuse users who assume results are filtered to their current selection. Ideas floated: a count/ticker at the top (cf. Archive's existing "14 images already captured" pattern), or **filterable chips with counts** so a user can show/hide by image type. Not decided which, not yet built.
3. **No persistent/alternate access path to "previously acquired imagery" outside the AOI-button flow** — Jackson's concern: if a user closes the panel, the only way back is redrawing/re-clicking the AOI button; there's no way to browse "what has my org already acquired" independent of an active tasking/archive session (e.g. via My Orders). Ryan's answer: this is explicitly a **Projects**-shaped problem long-term — once Projects matures, users will draw an AOI and choose task/archive/"see what overlaps" directly from there. A second, related long-term idea Ryan floated: a **map-based/visual order search** (zoom-to-cluster, unclustering as you zoom in) spanning Drive + My Orders, eventually covering purchased imagery and gov-specific sources like GEGD. Neither is scoped/built yet — noted as the long-term answer, not something to solve within this ticket.
4. **Only one expanded card at a time, across both the floating panel AND the Archive results panel combined** — a real edge case Ryan caught live (can two previews be open simultaneously, one in each panel?). Dominic agreed: should be mutually exclusive, expanding one collapses the other. Dominic to draw/annotate this explicitly — not built as of the review.
5. Filter-panel-vs-previously-acquired-panel overlap: when the user opens the image-type filter panel (used for narrowing archive/tasking results), it currently visually overrides/covers the previously-acquired-imagery floating panel. Dominic flagged this for himself to address, marked in red in the file.

**Status:** Dominic believes AIA already signed off once; will re-confirm with her at a scheduled review session (day after this sync). If capacity allows, this could get slotted in soon per the CX planning-meeting cadence.

Related memory: [[project_socom_sip_debranding]] (reviewed same sync), [[reference_skyfi_planning_cadence]].
