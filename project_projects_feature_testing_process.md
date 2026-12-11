---
name: project-projects-feature-testing-process
description: "Process decisions from 2026-09-15 CX/Design Sync for testing the 'Projects' feature — blind testing, shared feedback sheet due 2026-09-16, Maritime/AIS excluded"
metadata: 
  node_type: memory
  type: project
  originSessionId: 80ef15e8-93b1-45e6-89b6-ce57c0adeae7
  modified: 2026-09-15T17:54:48.987Z
---

Decided 2026-09-15 in the CX/Design Sync (Dominic, Rosie, Ryan Arnaudin, Claire, Evelyn Villarreal, Alicia Williams, Tyler Pantle, Jackson). Jackson and Dominic were tagged that same morning to test the **Projects** feature (see the Sept PRD scope in [[project_collection_orchestration]]'s "Projects" section — completed-orders-as-map-Layers, no tasking/AOI creation in scope). No customer release date exists yet; the internal target is a demoable prototype for Kate/BD to show government prospects.

**Decision: test blind, no walkthrough first** — Ryan's reasoning: giving testers a demo first would bias them toward "why doesn't it do X" instead of raw first-impression feedback, and there's no customer release riding on this yet so a rougher first pass is fine.

**Feedback routing:** Ryan is maintaining his own running list of small design-polish/cleanup items and doesn't want every visual nit (alignment, string issues, etc.) going through Marcus/Kim/Asiya on the PM side. **Evelyn + Ryan are building a shared feedback sheet** (single sheet, all design feedback logged there — not presorted by lane) that Ryan will triage into product afterward — **due 2026-09-16 (the day after this meeting)**. Jackson should log Projects-testing feedback there rather than routing it ad hoc.

**Maritime/AIS/vessel-detection is explicitly excluded from this testing round** — it's a separate, less-mature sub-area within Projects (vessel detection/monitoring, AIS import) that's "not ready for testing" per Ryan; expect it to look inconsistent/incomplete if encountered. Ryan wants a dedicated design-feedback session on Maritime specifically once it's further along — he flagged it as high-interest since Gov is actively pitching it to major customers. Note: vessel-detection **the analytic itself** (card/details/checkout flow) is a separate, already-shipping feature, distinct from the Maritime module inside Projects — don't conflate testing feedback on one with the other.

**How to apply:** When testing or reviewing Projects, use the shared sheet once it exists (ask Ryan/Evelyn for the link if not yet shared), give first-impression/raw feedback rather than guided walkthroughs, and don't file Maritime-specific complaints as if they were general Projects bugs.

Related: [[project_collection_orchestration]], [[reference_skyfi_planning_cadence]]
