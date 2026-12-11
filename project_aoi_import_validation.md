---
name: project-aoi-import-validation
description: "New, unowned workstream surfaced 2026-10-28 Design Sync: AOI shapes with >500 points, self-intersections, zero area, or coincident points fail/crash silently on upload today. Ryan's proposed fix: surface inline with a quantified auto-simplify checkbox. Upstream of all provider/area-size recommendation logic."
metadata:
  node_type: memory
  type: project
  originSessionId: 4b2ab046-f50f-4ece-b7ef-58df8cc35425
  modified: 2026-10-28T20:39:51.169Z
---

Surfaced in the 2026-10-28 1pm Design Sync (Ryan Arnaudin, Dominic Distretti), as part of unpacking Emil's unsanctioned "Simplify AOI" prototype — see [[project_collection_orchestration]]'s 2026-10-28 entry for the full meeting context. This is the piece of that conversation that split out into its own genuinely new, previously-untracked problem.

## The real, currently-silent failures named
- A shape with more than ~500 points fails the import outright, with no actionable message.
- Self-intersecting shapes don't just error — they **crash the app**.
- Zero-area shapes.
- Coincident points.

None of these are messaged well today (Ryan's example of the current state: an error that just says "area is too high," which gives the user no idea what's actually wrong or how to fix it).

## Ryan's proposed pattern
Surface these **inline during upload**, with the specific fix quantified rather than a generic blocking error — his own example: *"Battery Park City has 500+ points; reducing to 500 points increases area by about 3% (25.1 km²)."* Pair with a checkbox so the user can accept SkyFi's auto-simplified version rather than being stuck.

## Where this sits relative to everything else
This is explicitly **upstream of** both (a) the provider/area-size recommendation work now living inside Collection Orchestration's fulfillment panel, and (b) the [[project_upload_flow_rework]] review/bulk-select screens — a shape has to be *importable at all* before either of those can apply. Don't design provider-recommendation UI assuming the shape is already clean; this validation layer has to run first.

## Related existing resources, not yet consulted in design
- **Alicia** already has related tooling built (described in the meeting as "vibecoded") — worth finding before starting from scratch.
- **Emil's original AOI-simplify work drew from an Alicia one-pager** on this same topic — that one-pager is probably the closest thing to existing prior art/spec.

## Status
Not yet scoped as a design deliverable — no owner, no timeline. Ryan explicitly expects **Mikkel** to raise this specifically in an upcoming conversation and wants an answer ready (he named this in the context of Friday 10/31's Collection Orchestration design review — see [[project_collection_orchestration]]).

## How to apply
Before building or extending any AOI-upload UI (Upload Flow Rework, Collection Orchestration entry points, the standalone multi-AOI flow), check whether this validation layer has been scoped yet — a polished review/bulk-select screen sitting on top of an importer that still silently fails or crashes on bad shapes is building on sand. If asked to scope upload-related work, surface this dependency explicitly rather than assuming shapes always arrive clean.
