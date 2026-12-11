---
name: reference-workspace-projects-design
description: "What Ryan/Aspeya's 'Projects' (Workspace Foundations) product actually looks like — real Figma mockups, screen-by-screen, cross-checked against the PRD"
metadata:
  node_type: memory
  type: reference
  originSessionId: 4cec16cf-8db8-4684-aec0-39e0002e3806
  modified: 2026-10-15T17:42:41.726Z
---

Companion to [[project_collection_orchestration]] — Projects is the separate initiative whose dependency question was resolved there (no dependency; different lifecycle stage). This file captures what Projects actually **looks like**, cross-checked against its PRD ([Workspace Foundations: Projects MVP](https://optisense.atlassian.net/wiki/x/AQCMgg), Confluence pageId `2190213121`, PM Aspeya Aleksieva, Product Designer Ryan Arnaudin, epic SFEC-2810, document status **DONE**).

**Correction, 2026-10-05**: an earlier version of this memory called the PRD "requirements-only with zero visual/layout detail" — that was an inference, not an actual read. Having now read it in full: it's extremely detailed in prose (full data model, state/failure tables, eligibility tables, RBAC contract, 14 user stories, measurement contract) — it just has no screenshots/mockups embedded in the page itself, which is the real reason Figma stays the place to check actual layout.

**Why:** If Collection Orchestration or any other work ever needs to visually align with or hand off into Projects, this is the reference for its actual UI, not the PRD prose.

## Figma file
**"Projects in Commercial"** (fileKey `cb5IOR2lKvPIB7IJ1PKGWu`). Current source-of-truth page: **`👉 🟢 Projects to Support MAv1 (September Demo)`** (`612:52040`) — 🟢 = reviewed/kicked off with eng. Sits inside the broader **`👉 🟢 Maritime Awareness 1.0 • Crawl`** initiative (`612:32036`, with "1.1 Walk"/"1.2 Run" phase sub-pages). Other pages exist (`🚧 Projects · Future Looking and Temp Backup`, `🗂️ Projects Foundational Explorations`, `ARCHIVES`, `🗂️ OLD (2025)`) — not yet explored, likely superseded/speculative.

**Componentry:** real, shared, imported components (`remote: true`) — same `Side Nav Bar` (`Version=Updated with Slots`) pattern used throughout the rest of SkyFi's product (Collection Orchestration, Sub-Orgs). Not an isolated design system.

## Screens (node IDs, within page `612:52040`)

**Projects List** (`622:52840` section, table variant `626:38523` "Hover" state) — top bar "Projects" + black "New Project" button. Search bar ("Search by name, location, provider, or project contents") + filter/sliders icon. Table columns: **Project Title, Created, Creator, Layers, Tags** (multiple tag pills, "+2 more" overflow). Row hover reveals inline Edit/trash icons. Plain data table, not a card/gallery grid — matches the PRD's one-line spec but with real columns now confirmed (PRD only said "name, tags, layer count" — Created/Creator are additional, not in the PRD text).

**Project Map — empty state** (`734:86732`/`649:78072`, section `651:78419`) — dark top bar: back arrow, project name + dropdown chevron, black "Import from Orders" button. Left **Layers panel**: "Layers · 0 layers" header, centered empty state (stack icon, "No Layers," black "Import from Orders" CTA). Below it, a separate **"Project Properties"** panel: Basemap dropdown (Satellite default), Labels toggle, read-only Created by/Created on. Map has a floating right-side toolbar (location pin, polygon/AOI-shape, pencil/draw, share-node, ruler/measure) + a separate zoom cluster (expand, +, −). Mapbox attribution bottom-left.

**Project Map — populated** (`730:82276`, "Layers") — same shell, "Layers · 7 layers." Each row: drag-handle (⋮⋮), **colored left-edge stripe per layer** (this is the PRD's "auto-assigned colorblind-safe color" — rendered as an accent bar, not a swatch/dot), eye icon (visibility), name + metadata subtitle (e.g. "Maritime AIS / 26 May 2026 – 28 June 2026", "Optical Vessel Detection / 72 detections"), crosshair icon (zoom-to-layer), ⋮ overflow menu. Real sample layer names confirm `layer_type`/`dataset_kind` diversity is real in the mock: Maritime AIS, Optical Image, Optical Vessel Detection, SAR Vessel Detection & Classification, SAR Image.

**All of this section's previously-open questions are now resolved, confirmed 2026-10-05** (see the two follow-up study entries below): the opacity slider is real and present on every Layer Properties panel; the Project-properties↔Layer-properties swap is real (Project Properties shows when no Layer is selected, Layer Properties replaces it once one is); lat/long grid ("Coordinate Grid"), north arrow, and scale bar are all real independent toggles in Project Properties; and the sync/autosave indicator is real (see the Autosave entry below).

**Add to Project — entry point** (`656:40964`, "from Order List") — lives in the **My Orders** screen's order-item overflow menu: **View Image on Map, Download Image, Add to Project** (folder icon) — then a divider — Download Processed/Full Package, Download AOI, **Revisit AOI** ("View on SkyFi map"), Copy Image Tile Link, Copy WMTS Service Link, Order Again. Confirms the PRD's stated grouping exactly ("grouped with Download and View on map" — literally the first three items, in that order). **"Revisit AOI" is a live, pre-existing My-Orders action** distinct from Projects — an existing AOI-recall pattern, not something Projects introduced.

**Import to Project — docked panel** (section `658:42501` / current version in **`🟢 Import Flow (Selected Sep 1)`**, `2423:155602`, frame `2423:155614` "Docked • Import List") — **docks left in place of the Layers panel** (not a modal). Header "Import to Project" + X close, search field, then a **checkbox multi-select list** of candidate Datasets — each row has a thumbnail, bold title ("Optical Image · Vexcel," "SkyFi Building Detection"), source/sensor description, location + area (km²), captured date/time (UTC-tagged), resolution tag, and an order-number deep-link ("SKYFI-2635GTFO ↗"). Footer: Cancel (outline) + Import (dark, disabled until a selection is made). Richer than the PRD text (which only said "label, layer_type, source, relevant date" — no mention of thumbnails or order-number traceability).
- There's an older **`Add to Project`** section (`658:42058`) and a **`Layer Panel and Properties`** section (`660:44661`) on the same page not yet individually opened — the Sep-1 Import Flow section is confirmed as the current/selected version per its own 🟢 label, so start there for anything import-related.

## Relevance to Collection Orchestration
No multi-AOI selection, tasking status, or in-progress-order visualization anywhere in these screens — consistent with the PRD's confirmed September scope (completed orders only, see [[project_collection_orchestration]] round for the full dependency resolution).

Two patterns worth remembering if a future "AOI Layer" phase ever actually connects the two products:
1. The **My Orders "Add to Project" menu pattern** (grouped with View/Download/Revisit AOI) is a real, live UI a Collection Orchestration user would eventually land back in once a collection's tasking completes — Collection Orchestration's own "add to collection" affordance could visually echo it for consistency.
2. The **Import-to-Project docked-panel checkbox-multi-select-with-thumbnails pattern** is a close cousin of Collection Orchestration's own pass-opportunity-card list — if a later phase does connect the two, this panel is the more likely shared UI ancestor than anything currently built in Collection Orchestration.

Related memory: [[project_collection_orchestration]], [[reference_skyfi_design_process]], [[reference_skyfi_design_system]], [[project_rowan_resources_skills]], [[project_maritime_awareness_in_projects]] (the Maritime-specific AIS/vessel-detection/timeline/annotations layer built on top of this same Figma file)

## Second study pass, 2026-10-05 — the "Projects to Support MAv1 (September Demo)" canvas (`612:52040`) in full
Same Figma file, same canvas already covered by the Screens section above — this pass filled in sections not yet opened, and resolved every "not yet confirmed" item left over from the first pass.

### Autosave (Selected Aug 25) — `2136:30942`
Two header states, side by side: **in-progress** shows a small spinner next to the Project name with a "Saving project" tooltip; **done** shows a black **"Autosaved"** pill badge in the Layers-panel header (next to the `+` add button, before the layer count). This is the real, built answer to the PRD's "saving/saved/failed" sync-status requirement — confirmed, not conceptual.

Also visible here: the **Layer Properties panel for an image Layer** (as opposed to AIS/annotation, documented elsewhere) — Name, Layer Color swatch (binds to the dashed footprint-outline color drawn on the map, not just a legend color), Opacity, then read-only metadata: Sensor, Provider, Resolution (e.g. "Super High · 35 cm"), Data Type (e.g. GeoTIFF), Timestamp, Area (km²), and a deep-linked Order number (`#SKYFI-XXXXXXX`).

### Projects Shoehorn Solution — `653:39435`
Literally what it sounds like: how Projects got added to existing nav with minimal IA disruption for the first demo, not a nav redesign. Key sticky, "MVP Demo Path (Discussed Jul 22)": *"Assume minimal/no change to Welcome at the moment. Continue using existing sidebar (Shown with Lucide icons). Shoehorn Projects into second section above Orders (folder)."*

**Real full sidebar IA, confirmed via a sticky labeled "Shown here with:"** — top to bottom: Logo → Home/Welcome, Org Settings + Switcher, then a Tasking/Archive/Analytics/Cart group, then a **Projects/Orders/Areas** group, then Profile and Settings/Help. Projects sits grouped with Orders and (My) Areas, not off on its own.

**Projects-list table iterated 3 times here** (earlier/rougher than the Beta version below): sticky "Projects Tab" — *"Re-use table listing a la RESIN. Click row to open project. Exact columns TBD. New Project primary action. Search filter. Property filter. Edit and Delete shown on hover."* A later iteration has a pink/magenta "Open Q" sticky (open-question color convention, distinct from the yellow default sticky): *"Alternatively, can we consolidate some of the sidebar options to free up space for projects? [...] → Pursue separately, July 28 convo"* — i.e. a nav-consolidation idea was raised and explicitly deferred to a separate conversation, not resolved here.

**A 4th frame, world-map Project list view**: pins per project location on a world map next to the list. Sticky: *"Map View: Future addition, included as a placeholder to show we are thinking about it."* — explicitly not scoped, just a placeholder for a later global-map browse view.

**Real promo banner seen on the Welcome/Hello-SkyFi dashboard card**: "Vehicle, Vessel, and Building Detection analytics are free until October 15, 2026" — matches the in-house analytics named in [[project_maritime_awareness_in_projects]] (Optical Vessel/Building Detection) and the "SkyFi Object Detection v2.0" PRD seen in a recent Confluence scan (not yet read in full).

### Diagram from Emil — `734:86729`
An engineering architecture diagram (Emil Todorov, see [[reference_skyfi_dev_contacts]]), not a design screen — maps the order→delivery→Project pipeline:

`MDA` (top) → order-type nodes: Optical image Order, SAR image Order, AIS Order, SATIM SAR analytic order, SkyFi Optical analytic order, plus **Projects** itself as a sibling node → `MC Product definitions` / `CRUD` / `Map` → Recurring order (×2), Billing, MC dependencies → `Single order placement` → 3× `Delivery Workflow execution` → `AIS Provider integration`, `SATIM execution`, `Pythia execution` → `Get Delivery Dataset` / `Load Datasets into Projects` / `Load Layers from existing Datasets` → `Model Layers`, `Model Vector Layer`, `Model Raster Layer`, `Model AIS Layer`, `Pythia Result`, `SATIM Result`, `Visualize Layers`.

Useful real backend vocabulary this confirms: **"MC" = Mission Control** (matches `MISSION_CONTROL_URL` seen in an unrelated DevOps service-discovery proposal), **"Pythia"** is a real execution/analytics service with its own API design doc (seen, not yet read, in a recent Confluence scan — "Pythia API Design Document," SKYFIENG space), **SATIM** is confirmed as its own execution service (not just a vendor label on a layer). The `Model {Vector,Raster,AIS} Layer` nodes map directly onto the PRD's `layer_type` taxonomy (`raster`/`vector`/`ais`) — same model, engineering's-eye view of it.

### Projects Beta (Selected Sept 25) — `2928:69169`
The most current/authoritative nav-and-list state, dated right at the actual Sept 23 soft-launch. Real, shipped-looking details:
- A **"BETA" tag** sits directly next to "Projects" in both the page header and the sidebar nav-icon tooltip.
- A **"Beta feedback form"** link button plus inline text "Projects is in beta. ⤷ Share feedback" — a real Jira card is attached, **SFEC-3556 "Add Projects beta indicators and feedback form,"** status **IN REVIEW** at the time of this mock.
- **Icon-choice decision point, Ryan's own words, real quote**: a sticky shows 5 candidate "megaphone" icons for the feedback affordance — *"#1 Lucide - kind of lacking in the details, feedback is that it is unrecognizable. My 2nd preference would be #5, I think it fits more than the others with the existing Lucide icons in terms of weight and detail (-Ryan)."* Ryan's stated lean is **option 5**, with #1 called out as a bad fit. Worth checking the shipped product to see which one actually got used before assuming it's still undecided.
- Example project data here is **defense/gov-flavored** (Eastern Seaboard Tactical Assessment, Northern Frontier Surveillance Initiative, Balkans Crisis Management, tags like SIGINT/ISR/NATO/CIMIC) — a different flavor than the commercial-port "Zhoushan Port Activity" examples used in the Maritime-specific canvas. Not a contradiction, just two different mockup eras/audiences — don't assume one is more "real" than the other.

## Projects MVP is now live in beta — launch deck, 2026-10-05
Google Slides "SkyFi_Projects_MVP_Sept_2026_v2" (`1CsstIYG8tW1Lg-uc3NP_H664dvn0R1xvQft8Upt4AxI`) is the actual launch/demo deck — confirms the Figma mockups above shipped, not just explorations. **Maritime is the first use case.** Success bar: half of customers who add data return and work the same Project again within 30 days.

**Canonical three-part terminology, now confirmed ("Anatomy of a Project")**:
- **Project (P)** — one lasting place for one site/mission/customer request, owned by a user or an org.
- **Layer (L)** — one delivered dataset on the map, **linked back to its order, never copied**. Removing a Layer never touches the order (soft-delete pattern — purchased data always stays recoverable in My Orders).
- **Annotation (A)** — pins, text, shapes, measurements. Saved **with** the Project, kept separate from the data layers themselves. This is the first explicit confirmation that annotation is its own first-class concept distinct from Layers, not just a map-toolbar afterthought.

**The loop** (replaces/confirms the design-reference screen flow above): Find → Create → Add → Arrange → Return. Create requires only a name; location just centers the map and is explicitly **not an AOI**. Add happens two ways — from inside the Project (pick multiple delivered orders, import at once) or from **My Orders → Add to Project** (one click, only delivered data the user can see/render is offered) — confirms the design-reference's "Add to Project" entry-point screen is real and shipped as-is.

**Access model — "two locks," now the authoritative version** (supersedes guessing from the PRD alone):
- **Lock 1, Project permission** — a role×action grid: Owner/Admin/Individual account get full READ/CREATE/UPDATE/DELETE; **Member gets READ/CREATE/UPDATE but no DELETE**. Rollout didn't touch custom roles.
- **Lock 2, Data access** — checked **per-Layer, on every load**, independent of Project permission. A teammate shared a Project sees only the Layers they're individually cleared for; anything else shows as **unavailable, with no image or metadata**. Explicit framing: "**Project access never grants data access**." This is the exact same per-Layer access-trim behavior [[project_rowan_resources_skills]]'s one-pager describes for "Project dataset" resources (`UNAVAILABLE` Layers omitted entirely from autocomplete/context/counts) — now confirmed from the product side as the real, shipped pattern, not something Rowan invented for its own resource model.

**Roadmap, sequenced not dated** (MVP is the only "live now" row):
- V2.1A **Order in Place** — order from the Project's AOI (reuse imagery / search Archive / task new), results land back in the Project. Directly the mechanism [[project_rowan_resources_skills]] calls out as "Rowan project actions and write-backs" (PD-826).
- V2.1B **Stay Organized** — Layer groups, bulk actions.
- V2.1C **Take It With You** — export the whole Project as one package.
- V2.2 **Many AOIs** — plan one collection across every AOI in a Project. Worth checking against [[project_collection_orchestration]] if that work resumes — this is the Projects-side version of multi-AOI planning.
- V2.3 **Analytics in Projects** — order a compatible analytic directly from Project evidence, results return with source lineage. This is the other half of what [[project_rowan_resources_skills]]'s "Analytic execution" resource type needs to be fully useful inside a Project context.

**Notable aside, relevant to Jackson's own Sub-Orgs work**: the deck's "before" framing states **enterprise customers were already using sub-organizations as stand-in projects**, mixing access control with day-to-day work — i.e. before Projects existed, people overloaded org/sub-org structure to get a "workspace" they didn't otherwise have. Worth remembering as real evidence of user need when reasoning about [[project_suborgs_context]] and [[project_rbac_suborgs_figma]] — some of that original mis-use may ease off now that Projects exists as the real container.

## PRD deep-read, 2026-10-05 — facts not in the launch deck
The PRD (`2190213121`) is the authoritative requirements record; the launch deck above is a simplified external-facing version of the same release. Specifics the deck omits or simplifies:

**Scope is Web MVP only** — Mobile/ATAK explicitly later-stage. Primary persona: commercial self-serve analyst.

**Permissions are 4 discrete grants, not just the deck's role grid**: `project.read`, `project.create`, `project.update`, `project.delete`. Owner/Admin get all four; default Member gets read/create/update but **not** delete (matches the deck's grid); individual users keep full control of their own individual Projects. One nuance the deck doesn't say: **creating a Project inside an organisation does not create personal ownership** — it's scoped to the org, not to the creator.

**Layer states are 4, not 2**: Available, Unavailable (access lost — the DAVE-driven case), **Too large to display** (Layer stays listed, Project stays usable, user directed to narrow selection or use download instead), and **Load failed** (per-Layer error + retry, distinct from an access problem). Useful distinction when designing error/empty states for any Layer-list UI — "too large" and "failed" are different states from "unavailable," not variants of the same thing.

**Data model field names, exact**: `dataset_kind` (`imagery` | `non_imagery` | `analytic`) and `layer_type` (`raster` | `vector` | `ais`) are two **separate** taxonomies — provider/sensor/product/analytic-name/resolution are metadata, not additional layer types. One Dataset → exactly one Layer; the same Dataset can appear in multiple Projects but never twice in the same one. Annotations reference no Dataset and are explicitly excluded from the Layer count.

**Explicit product-boundary ownership** (useful when a design question crosses team lines): Projects owns metadata/references/Layer list/display state/annotations/persistence. Ordering owns AOI, product config, feasibility, pricing, cart, checkout, Order lifecycle — **Projects MVP does not start an Order from inside a Project** (that's V2.1A). Delivery/Drive own the actual Files/Datasets. DAVE/RBAC: Project access and Dataset access are **always evaluated separately**, enforced at both offer-time (import eligibility) and open-time (every Layer load). Map owns the shared rendering surface; Maritime extends it. **Rowan is explicitly not part of released Projects MVP** — tracked separately under Projects V2 (ticket SFEC-3005), and the PRD states the future integration **must use the same Project permissions and Dataset-access rules as a human user** — directly the same constraint [[project_rowan_resources_skills]]'s one-pager designs `load_resource`'s DAVE check around.

**Individual→Org interaction, relevant to [[project_individual_to_org_transition]]**: an existing individual Project is retained (not lost) when that user is added to an organisation. The PRD is explicit this is a narrow, already-released behavior and does **not** define the future self-service Individual-to-Org migration contract — that later transition stages Orders/Datasets/Files/Projects separately and must not infer broader Dataset visibility just because a Project came along.

**Known, tracked defects as of PRD writing** (not assumptions — confirmed real, open bugs): hidden analytics Layers can still show in the map legend (SFEC-3529, "In Review") — this resolves the "not yet confirmed" open question in this file's earlier Figma-only entry above, it's a real bug, not unimplemented. Also: a non-rendering basemap product currently appears in import when it shouldn't (SFEC-3497), and a My Orders defect currently blocks the analytics-output import path described in the eligibility table (SFEC-3451).

**Measurement honesty flag, worth remembering before citing any adoption number**: frontend page-view/search/button telemetry **stopped reaching the warehouse on 2026-09-22**, one day before the Projects launch — the PRD explicitly says adoption/activation/revisit conclusions must not be drawn from that broken window until telemetry is verified restored. The "half of users return within 30 days" bar (matches the deck) is the hypothesis being tested, not a result yet — one-in-five is framed as an "early concern threshold," not an automatic kill criterion.

## Projects V2 proposal, 2026-10-07 Design Sync: top-level Layers-vs-AOI mode switcher
New idea for V2 (not yet built, not yet signed off): split the Project toolbar into two top-level modes rather than one overwhelming multi-level toolbar — **Layers mode** (workspace: point markers, text labels, drawing tools, shape tools, measurement tools) and **AOI mode** (acquisition: squares, polygons, uploads, point — each AOI acts as a portal to imagery, existing orders, and tasking). AOI cards in the layers panel need multiple actions per card plus a real selection state (black outline or raised effect). Mapbox thumbnails proposed as AOI card backgrounds, replacing the current crude polygon icon. **Dominic has existing component work on My Areas cards that Ryan can build from** — not greenfield.

**How to apply**: this is additive to the MVP scope documented above (Layer states, permissions, product boundaries), not a replacement — treat as the next real design thread for Projects V2 once picked up, and check with Dominic for the existing My Areas card componentry before building new cards from scratch.

**Explicitly NOT in MVP** (so don't assume these exist if asked to design against them): Project-owned AOIs, ordering from Projects, pending/in-progress Order auto-association, Project recurrence, Layer Groups/nesting, multiple saved views or templates, bulk Layer management, package export, per-user (vs. shared) display state, private Projects/custom sharing/cross-org Projects, customer-facing restore after delete, full Drive browsing/file upload, customer-facing lineage UI, live collaborative editing/undo/redo, notifications, Rowan conversational actions, Global Search/Mobile/ATAK/offline.

## Ryan's "Explorations: AOI(s) and Ordering" section — found 2026-10-15, directly relevant to Collection Orchestration Phase 2
Same Figma file, section `2968:73809` (🚧, same canvas family as the V2 Layers-vs-AOI mode switcher proposal from the 2026-10-07 sync above — this section is that exploration in concrete screens, not just the sync's verbal description). Reviewed at Jackson's request while thinking through [[project_collection_orchestration]]'s Phase 2 (multi-AOI, ~dozen AOIs).

**The core pattern**: the Project's left panel gets a second top-level tab, **"Areas of Interest"** (sibling to the existing "Layers" tab, same count-badge treatment) — switching to it replaces the Layers list with a **card list of AOIs**, example project "Zhoushan Port Activity" with 3: Sabine Pass, Port of Rotterdam, Coastal wetlands near Mobile. A "New AOI:" row above the list offers Point/Rectangle/Polygon/Upload creation, same as the existing AOI toolbar vocabulary used elsewhere.

**Each AOI card** shows: thumbnail, name, "Created On" date + info icon, then **three inline action buttons — "New Image," "Existing Images," "Analytics"** — plus a hamburger overflow (Save to My Areas / Delete). This is a clean, already-designed answer to the exact problem Collection Orchestration's own rounds 8–14 and Aspeya's 2026-09-18 1:1 kept circling: how to let a user browse/select among N AOIs and launch a per-AOI action without a complex bulk-multi-select UI. One click on an AOI card's "New Image" button drops straight into the real Order New Image sidebar (Optical/SAR/Stereo/Thermal → Provider → Capture Attempts → Resolution → Add to Cart), scoped to that one AOI — i.e. **this card list is a navigational shell around the existing single-AOI tasking flow**, not a new tasking UI of its own.

**Map-side AOI toolbar extended**: each AOI square on the map carries its own small floating toolbar (4 icons + save + km² badge) labeled in a sticky as "Extended AOI Toolbar concept with task, archive, orders, and save." A **right-click context menu on an AOI** offers a second entry path to the same actions: Copy lat/long, Copy MGRS, Copy DMS, Center/Zoom view here, **Task new imagery here**, **Search existing imagery here**, Browse My Orders here, Drop marker here, Measure from here, Delete.

**Relevance to Collection Orchestration Phase 2, concretely:**
- This AOI-card-list shell is a strong candidate UI for "browse my dozen AOIs, launch/resume tasking one at a time" — matches Dominic's "bulk select, configure sequentially" daisy-chain idea (original kickoff call) and Aspeya's "copy my setup to the rest" direction (2026-09-18 1:1) far more concretely than anything built in this project's own rounds 8–14 multi-AOI experiments.
- **What it doesn't yet solve**: no tasking-status/feasibility badge per card (no way to see at a glance which AOIs are already configured, which still need review, what each one's recommended provider/feasibility score is) — Collection Orchestration's Phase 2 would need to add that layer on top, this shell is pure navigation/launch, not a cross-AOI comparison or orchestration view.
- **Scope boundary to keep in mind**: this lives inside a persistent **Project** (saved AOIs + layers across sessions), whereas Collection Orchestration's PRD is explicitly about one orchestration session, not persistence — the card-list pattern is reusable regardless, but adopting it doesn't imply adopting Projects' persistence model too.
- Worth raising with Dominic/Yordan directly as a reference when Phase 2 design starts — this may be worth asking Ryan about directly too, since it's his exploration and he may have more context/state on why it stalled as just an exploration rather than shipping.
