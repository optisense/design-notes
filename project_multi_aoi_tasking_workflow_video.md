---
name: project-multi-aoi-tasking-workflow-video
description: "Analyst workflow for multi-AOI tasking (archive-first triage, provider feedback asymmetry, bounded windows) + platform improvement ideas from a screen-recording walkthrough"
metadata: 
  node_type: memory
  type: project
  originSessionId: 4af29214-9245-414f-9677-ec607cad2f51
  modified: 2026-10-22T14:20:16.598Z
---

Summary of a screen-recording walkthrough (Drive file "Copy of Copy of Screen Recording 2026-09-23 at 2.13.02 PM.mov", folder id `1_VbwfHg4wXjxA6R44WyR5KuCWLtViG3O") where an analyst narrates their real workflow for tasking imagery collection across multiple AOIs. Source text was Google Drive's own Gemini-generated video summary (the "Transcript" button in Drive's video toolbar actually opens this AI summary, not a literal word-for-word transcript — no raw transcript exists for this file).

Confirmed via screenshot at t=32s: this is **real customer tasking work**, not a generic/internal walkthrough. The screen shows a live Mattermost channel with an actual OPP (tasking request) for **AFRL Dragon Army**, named participants (Colton Cramer, Nick Petershofer, Evelyn Villarreal, Mike, Kevin), and a note that 2 external people are from **Altitude Intelligence and Geospatial Analysis**. Visible content includes real AOI coordinates, Vantor order/pass discussion, and OPP due dates — so treat this as genuine customer-facing evidence, not internal dogfooding.

**Workflow as described:**
- New tasking request → runs it through an LLM first to parse JSON and define AOI parameters.
- Checks archive (SkyFi + other repos) before tasking new collection — archive-first, only tasks new imagery if nothing existing meets requirements.
- Evaluates providers by resolution AND feedback quality, not resolution alone: Vantor has good resolution but gives no feedback on pass selection; other providers expose pass metadata, which the analyst uses as a proxy for confidence in the collection succeeding.
- Under tight/uncertain timelines, deliberately uses bounded tasking windows (3-4 days) rather than a single fixed date, specifically to leave room to pivot if a collection attempt fails.

**Platform improvement ideas (analyst's own proposals, not committed designs):**
- Bulk-upload AOIs and render them directly on a map, paired with a "dynamic table" kept in sync with the map — selecting a table row zooms/highlights the matching AOI (and presumably vice versa).
- Reduce friction by letting users check archive, place orders, and view metadata directly from the project/analysis screen, instead of forcing a trip to a separate tasking menu.
- Adaptive data loading by default (e.g. auto-load 3 days of optical passes) with SAR/thermal pulled in only on request, to manage data/resource cost.
- Explicitly skeptical of over-investing in a rigid, dedicated multi-AOI tasking UI — favors an iterative, flexible dynamic-table-plus-map approach over a prescriptive purpose-built screen.

**Why this matters:** direct overlap with [[project_collection_orchestration]] (multi-AOI handling, P1/P2/P3 phasing), [[project_provider_selection_pattern]] (provider confidence/feedback asymmetry — Vantor's no-feedback gap is a concrete data point for that work), and [[project_point_based_tasking]] (bounded/pivotable tasking windows as a real analyst pattern). Should also feed [[project_customer_pain_points_analysis]] since it's a genuine AFRL Dragon Army / Altitude Intelligence & Geospatial Analysis tasking session, not a hypothetical.

**How to apply:** when scoping Collection Orchestration's dynamic table or the provider-selection override flows, cite this as real customer-workflow evidence (AFRL Dragon Army via Altitude Intelligence and Geospatial Analysis), not a hypothetical analyst persona.
