---
name: project-tasking-revamp-initiative
description: "Separate initiative from Collection Orchestration, surfaced 2026-10-27 (Ryan 1:1): the destination for standalone single-AOI tasking-flow improvements. Surface-reflectance/Advanced-Options filter-vs-finishing-touch work redirected here from CO Phase 2. Two existing files (provider integration, recurring orders) already exist and need organizing; file/epic consolidation pending a Jackson/Dom sync."
metadata:
  node_type: memory
  type: project
  originSessionId: 4cec16cf-8db8-4684-aec0-39e0002e3806
  modified: 2026-10-27T18:30:34.077Z
---

Surfaced in [[project_collection_orchestration]]'s 2026-10-27 10:15am 1:1 with Ryan, as the real home for work that touches the existing single-AOI tasking flow but isn't part of Collection Orchestration's multi-AOI scope.

## Why this exists as its own thing
Yordan wants surface reflectance (and similar provider-specific advanced options) surfaced earlier in tasking, so recommendations filter by it upfront instead of only appearing after a resolution change. Ryan's read: real UX improvement, but it belongs in **Tasking Revamp**, not Collection Orchestration Phase 2 — the two should be kept clearly separate so Advanced Options reads as independent, standalone-value work rather than Phase 2 scope creep. See [[project_advanced_options_filter_finishing_touch]] for the actual design problem (filter-mode vs. finishing-touch-mode options, current live ambiguity) — that file's content didn't change, only its home did.

## Known state of the initiative
- **Two Tasking Revamp files already exist**: one for provider integration, one for recurring orders. Which to keep vs. archive is still an open organizational question.
- **Jackson's action item**: post in the product-internal channel, framing the Advanced Options work explicitly as a Tasking Revamp item, not a Phase 2 item — to prevent it being tracked against Collection Orchestration by mistake.
- **Ryan's action item (not Jackson's)**: sync with Dom the next day on file/epic organization — deciding what to keep or archive between the two existing files, and presumably where Advanced Options' new designs actually land.

## How to apply
Before scoping or presenting any tasking-flow improvement that isn't specifically about multi-AOI, check whether it belongs here instead of in [[project_collection_orchestration]]. When asked about Advanced Options / surface reflectance going forward, point to this file and to [[project_advanced_options_filter_finishing_touch]] — not to Collection Orchestration Phase 2 materials.

## Real file identified and used, 2026-10-27
The actual Figma file is fileKey `bBUEu096HKrihoFFhLKBl3`, "Tasking Revamp" — main working page is "🟡 Tasking Revamp Designs for Review" (`0:1`), which contains the "Main Flows" section (`144:3264`, the real current tasking sidebar states) plus several other exploration sections (Provider Mode Explorations, Explorations and Alternatives, SAR Flows, Pass Selection, Cart Explorations). Other pages: "💡 Parking Lot: Future Considerations" (exploratory ideas not yet in Main Flows) and several Archive pages. First concrete work against this file: the 3 Advanced Options filter-vs-finishing-touch concepts, built as a new section directly on page `0:1` — see [[project_advanced_options_filter_finishing_touch]] for detail. This resolves the "which of the two Tasking Revamp files" ambiguity from the original Ryan 1:1 note, at least for this specific workstream — the provider-integration-style content (Specific Provider, per-provider resolution/price) lives in this same file's Main Flows section, not a separate file.
