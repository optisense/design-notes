---
name: project-skyfi-drive-asset-preview
description: "SkyFi Drive design, started by Dominic (Projects-viewport reuse for asset preview), now actively carried forward by Ryan post-handoff: empty/hover/select states, sticky filters, context menu, interactive mini-map, multi-select least-common-denominator action rule. PRD firming up as of 2026-11-30."
metadata:
  node_type: memory
  type: project
  originSessionId: 4b2ab046-f50f-4ece-b7ef-58df8cc35425
  modified: 2026-11-30T21:22:50.806Z
---

Shared by Dominic Distretti in the 2026-10-28 1pm Design Sync (with Ryan Arnaudin, Jackson present) — read via Granola transcript. Distinct from Collection Orchestration; this is Skyfi Drive's own asset-preview surface.

## The concept
Reuse the **Projects viewport** itself for image/asset preview rather than building a separate preview UI from scratch. Scope: **Phase 1 = archive images**; fast-follow = analytics, base maps, and other asset types. Dominic shortened the left sidebar to show more map, specifically to make it visually obvious when you're in asset-preview mode vs. full Projects mode. He also reused the newer cart-card grid metadata layout, adapted into a repurposed map-layers panel — showing the actual image on the map below the metadata grid, with a back action to return to Drive proper. Entry point not yet wired up (planned: likely a row-level overflow-menu action and/or a card hover-state action — both explored as sketches, neither finalized).

## Open design question Dominic raised, and how it was resolved
For an **analytic** asset, there are really 2 layers on screen at once: the base image and the analytic overlay. Which one carries the metadata display?
- Dominic's first iteration: metadata on the analytic layer.
- Dominic's preferred second iteration: metadata stays with the **image** layer; the analytic is a separate, independently toggleable layer above or below it.

**Ryan's ruling (the confirmed direction)**: don't invent a Drive-specific answer — **just follow whatever Projects already does for each layer type.** Vector/analytic layers carry their own vector properties (counts, rollups); image layers carry the tasking metadata. If something's missing from the existing Projects pattern, add it there so the fix applies everywhere, rather than forking a parallel pattern inside Drive.

## Other notes from the discussion
- Ryan likes the denser grid-metadata layout specifically, but wants to hold it as a **planned future upgrade for Projects itself** (once Projects' own metadata display is more stable) rather than fork it just for Drive right now.
- A full-height sidebar with only 1–2 thin vector-layer property panels risks looking sparse/dead-space-y. A floating or expand-from-card treatment was floated as possibly better once there are 2–3 layers max in practice (e.g. change-detection: 2 images + 1 vector/raster diff layer) — not decided, just discussed.

## Handoff note
Dominic is leaving soon — the transcript is internally inconsistent on the exact last day (Ryan said "through the end of next week," but a garbled aside from Jackson suggested Friday 10/30; **don't treat either as confirmed** without checking directly). Ryan and Dominic agreed to sync **midweek next week** specifically on Skyfi Drive handoff/coverage, since Dominic won't be the one carrying this forward.

## How to apply
If picking this up after Dominic's departure, start from "does this match the current Projects layer/metadata pattern?" as the design test, per Ryan's ruling above — not from Dominic's own mockups in isolation, since those predate that ruling on the image-vs-analytic question. Check in with Ryan on the handoff sync outcome before extending this further.

## Design Sync, 2026-11-30 — Ryan has picked this up and fleshed it out substantially; real PRD in progress
Confirms Ryan did end up carrying Drive forward post-Dominic, per the handoff note above (this is now squarely Ryan's own project, separate from [[project_collection_orchestration]] and from [[reference_workspace_projects_design]]'s own Phase 2 PRD work — Jackson is reviewing/commenting, not driving). Ryan's own Drive PRD hasn't gone out from Asya yet, but is "firming up behind the scenes." (Compare: [[project_collection_orchestration]] notes the related **Projects Lite** PRD has already gone out and is firming up — a separate, sibling initiative, don't conflate the two.)

**Fleshed out since last review**: empty state added; hover and select states for assets worked out (with Asya); the whole top filter/search bar is now sticky; a right-click context menu was added that mirrors the multi-select action toolbar's own available actions (not a separate command set).

**Multi-select action-availability rule, confirmed**: actions disable based on the **least common denominator** of the selected items' types. Examples given: selecting 2 items of the same type keeps most actions enabled except single-item-only actions (e.g. "Revisit AOI" disables as soon as more than one item is selected, even same-type, since it's inherently a single-item action). Selecting **mixed types** (e.g. a 3D model + an image) disables any action that doesn't apply to every selected type — "View on Map" and "Add to Project" both disable in that example, while "Download" stays enabled since it applies to both.

**Interactive mini-map now in progress, per Asya's explicit push**: Asya wants Drive's mini-map to be a real **interactive** map (zoomable in place), not static — this is specifically why Ryan had earlier asked Jackson whether the Collection Orchestration map treatment was static or interactive (cross-referenced, not a coincidence). Ryan reused existing interactive-map elements he'd previously built for Resin as a starting point: new coordinate readout + bottom bar with zoom in/out/view-fullscreen. Unresolved: whether the "expand to bigger view" action opens a temporary Projects view, or a dedicated Drive-only fullscreen view — Ryan still needs to work through this.

**Minor, real bug flagged by Jackson, confirmed by Ryan as a known leftover, not a design question**: Drive's date formatting currently uses a monospace typeface (Jackson likes the typeface itself) but the actual date format is hard to read — confirmed by Ryan as a straight carryover from Resin's own UTC-date display convention, not how it should look in Commercial. Needs swapping before ship; not yet done.

**Next step**: Ryan wants to sync on **Projects** (the Workspace Projects feature, see [[reference_workspace_projects_design]]) together at the next design sync — ran out of time this session. In the meantime, review comments on his Drive file are being addressed incrementally; most of Jackson/Asya/Mike's prior comments are already resolved as of this session.

**How to apply**: treat Drive as Ryan's actively-progressing project now, with its own soon-to-ship PRD — check with Ryan for the current file/link rather than assuming Dominic's original mockups are still current; the empty-state/hover-select/sticky-filter/context-menu/interactive-map additions above are all real, newer than anything logged in this file previously.
