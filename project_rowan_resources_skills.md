---
name: project-rowan-resources-skills
description: "Rowan Resources (@-mention + implicit context): Ryan's early concept now a real Stage-01 one-pager from Atanas/Nasko (PD-822, RWN-370, IN REVIEW); plus adoption data on the existing Skills feature (near-zero usage) — recognition-over-recall risk flagged for both. 2026-10-14: plus-button menu firmed up, implicit-AOI-as-resource + silent-AOI-reshaping trust issue, confirmation/follow-up components one-pager planned"
metadata:
  node_type: memory
  type: project
  originSessionId: 025744e5-d2c8-4174-b96c-0979837ee092
  modified: 2026-10-14T16:25:03.523Z
---

Surfaced 2026-09-30 Design Sync (see [[project_design_sync_20260930]]) as a Ryan-led exploration, not yet handed to Jackson for build work. **Now formalized, 2026-10-05**: Atanas Balevsky ("Nasko") published a real Stage-01 Opportunity Validation one-pager — "One-Pager: [RWN] Resources — @-mention & implicit context" (Confluence PROD space, page `2476212238`, v0.1, status IN REVIEW). This is the promised "fuller review" that was pending as of the 9/30 entry below; it's a full-scope doc now, not wireframes. See the section below for the real content.

## What it is
Ryan is working on **Rowan Resources** — folding "skills, resources, and any kind of implicit and explicit context" into one concept. He shared early wireframes plus a one-pager for the "resource tagging" lane specifically. Not concrete UX guidance yet — described by Ryan as wireframe-y, meant to push the conversation to its next level rather than a settled direction. Fuller review planned for next week (week of 2026-10-05).

**Concept:** a new **plus-menu lane** in the Rowan input/chat surface, meant to expose the ability to tag a resource (a saved AOI, an image, an order — the SkyFi platform's persistent objects) so Rowan can reference it later in conversation.

## Core design risk Ryan flagged
Tagging **anything** on the SkyFi platform risks leaning hard on the **recognition-over-recall anti-pattern** — it forces the user to remember/recall a specific naming convention or parameter from whatever object they tagged, rather than recognizing it visually from a list. Worth treating as the central design question for this whole concept before building further, not an afterthought.

## Skills adoption data — first real usage numbers pulled, and they're bad
Ryan pulled usage data on the **already-shipped Skills feature** (same underlying pattern/risk class as Resources) as supporting evidence for the recognition-over-recall concern:
- The Skills menu has been opened roughly **2 dozen times by about 12 distinct customers**.
- **Zero customers have ever actually executed a skill.**

**Ryan's read:** Skills is currently a hidden, power-user/technical feature with essentially no real usage — not for lack of the feature working, but because it's not discoverable and requires the user to already know what they want to invoke. Resources risks repeating this exact failure mode unless given real UI exposure — the plus-menu lane is meant to at least give it visual surface area, though Ryan is not confident that alone is sufficient for what remains a fairly technical, power-user-oriented capability.

## The real one-pager, 2026-10-05 (Atanas Balevsky, PD-822 / RWN-370)
Scopes the typed `@resources` item the Phase-1 MVP PRD committed (§1.4, §3.2.1, M6) but never shipped. Owner (MOCHA): Atanas Balevsky. Design: Ryan Arnaudin — explorations live in the real Figma file Jackson already works in, **"Rowan in Commercial"** (`iMCMHXCIhInH1D1DEb0bYu`), node `2122-32048` (composer entry point) and `1502-14871`. Rollout: **web only**, behind a feature flag (`web-enable-rowan-resources`, name TBD), internal + commercial cohorts first; mobile out of scope.

**Concept, now concrete**: typing `@` in the Rowan composer opens an autocomplete of the user's own resources (images, analytic executions, AOIs, orders, projects, project datasets). Picking one inserts `@Long Beach · vessel detection · Sep 12` as a single deletable pill (same interaction as today's skill pills — one Backspace removes the whole token). Tagline: "Point, don't describe."

**Explicitly answers the recognition-over-recall risk flagged below**: the entry point must be **discoverable, not hidden behind typing** — a visible `[+]` button plus a hint that `@` and `/` are active, shipping in the first slice even if that means fewer resource types at launch. This is called out as a hard requirement, directly because of the Skills-adoption failure mode below.

**Three resource states** (how much context Rowan gets, per resource):
- **Implicit** — the open project (`metadata.current_project_id`) — full context on every message while it's open.
- **Explicit** — `@`-tagged in the current message (`metadata.resources`) — full context for that turn.
- **Referenced** — was explicit earlier in the session — only a `(type, id, text)` pointer lives in that message's footer; Rowan calls a new `load_resource(type, id)` tool (DAVE-checked) to pull it back when a follow-up needs it. No decay — every message keeps its footer for the whole session.

**Resource catalogue (6 types), readiness varies**: Image and Analytic execution (both from STAC, need a text-filter/query-extension first), AOI (saved + map, needs text filter), Order (**already ready** — `GET /v4/orders` already supports `text_search`), Project (needs text filter), Project dataset (**ready**, reads from the released Projects MVP / `skyfi-workspace-api`, inaccessible Layers come back `UNAVAILABLE` and are omitted entirely from autocomplete/context/counts — a real DAVE-driven access-trim case worth remembering if building empty/partial states).

**Design's explicit ask in this doc**: Ryan is asked to converge the existing explorations on — the picker entry (type · title · subtitle · optional thumbnail), the pill/token look, the composer entry point, the `@`/`/` discoverability hint, and **the empty/error states**. This is the concrete design scope sitting open right now, not just a concept — if picking Rowan design work back up, this is the live item.

**Same Skills-adoption evidence cited again, numbers slightly different from the entry below** — worth flagging, not reconciling blindly: this doc says "per Argus, 20 customers opened the skill picker and none inserted a skill, and only 12 messages ever started with `/`," vs. the 9/30 entry's "~2 dozen opens by ~12 distinct customers, zero executions." Same conclusion (effectively zero real usage), different exact figures — check Argus directly before quoting a specific number externally.

**Risks worth remembering for design**: client-side resource ids are never trusted — everything re-resolves server-side against the acting user's tenant/org/sub-org (zero cross-tenant/cross-user resolution is a release gate). Stale references (deleted/changed between pick and send) resolve at send time, and Rowan "says plainly it's no longer available" — that's a real empty/error state to design for per the ask above.

## How to apply
The recognition-over-recall question Ryan originally flagged is now baked into the one-pager itself as a hard requirement (discoverable `[+]` entry point, not `@`-only). **Concrete open design task**: converge the Figma explorations per Ryan's ask above — picker entry, token/pill look, composer entry point, `@`/`/` hint, empty/error states (including the "resource no longer available" case). Treat the Skills adoption numbers as the cautionary baseline this whole feature is designed against.

**Directly feeds [[project_rowan_projects_phase2_prd]]**: that PRD's "project in context" section (implicit/explicit/referenced states, `load_resource`, `resource_used`) is explicitly built on this one-pager's resource-states model — Project is one of the 6 resource types this doc scopes, so the picker/token work here and the Projects Phase 2 confirmation-card work are the same surface area from two different PRDs.

## Design Sync, 2026-10-07: Plus-menu structure firmed up, Jackson has a direct action item
The "+" button is now framed as a catch-all menu for Rowan input affordances generally, not just resources: **Skills flyout** (the existing slash-command skills, made discoverable through this menu instead of hidden), **Resources flyout** (this project, phasing/data still TBD), and a **model selector** (demo/flag-only for now, not customer-facing yet). Confirms the plus-menu is the real discoverability fix for the near-zero-adoption problem documented below, not a separate idea.

**4 current skills confirmed**: Ask, Plan, Acquire, Archive. Two naming issues flagged (unresolved, Ryan has raised "Acquire" repeatedly with no fix yet): "Acquire" isn't used as terminology anywhere else in the product, and "Plan" ambiguously covers both generic plans and Project-specific plans.

**Jackson's direct action item**: apply Constellation's button hover styles to the Skills UI once they're ready — current state has low contrast and is missing hover states and tooltips entirely.

**Explicit resource tagging (`@`), new detail beyond the one-pager above**: autocomplete menu should be color-coded by resource type (images vs. orders vs. products), matching the same color pattern already used for skills. Hovering a tagged resource could surface a thumbnail + metadata. **Implicit resources** (Rowan inferring context from what's open) should display automatically near the input, side-scrolling rather than stacking vertically — open questions not yet answered: can a user remove an implicit resource, and does it persist across pages?

**Recognition-over-recall concern reaffirmed with a concrete example**: finding one specific image among many (e.g. several Las Vegas captures) needs date/location/metadata to disambiguate — floated alternative flow: go to Orders, find the image there, then "Send to Rowan" from that context instead of searching inside the composer.

**Sources expander reuse idea**: the existing "sources" expander (already built for web search results) could be reused to show resources/memories/web-sources used in a given message — either as separate accordions or combined under one header. Not yet built.

## Related thread from the same sync: Location Grounding — the real-world version of [[project_rowan_poi_actions_build]]'s AOI-anchor problem
A dedicated location button was proposed to explicitly ground Rowan to a point or AOI — defaults to recent search history, lets the user type to search, shows visual feedback in the input area of what Rowan is actually working with (Mapbox thumbnails proposed to make the grounded shape visually clear). **Real support tickets confirm the exact failure mode already tracked in [[project_rowan_poi_actions_build]]**: a user draws something on screen, but Rowan silently uses its own generated location instead — now backed by real ticket evidence, not just a design concern. Needs reconciliation with the plus-menu structure above to avoid overlapping/competing UI (two different ways to tell Rowan "here's my location"). **Nasko hasn't adopted this idea yet** — not a settled direction, just proposed.

## Rowan Context & Resources sync, 2026-10-14 (Jackson, Atanas/Nasko, Ryan)
Granola meeting `c865e3d9-6af7-4659-8ed2-89c54f6b410e`. Direct continuation of the plus-menu work above, now with Atanas in the room alongside Ryan.

**Plus button, now the agreed general-purpose entry point** (not resources-specific) — gives visual affordance to what was previously keyboard-only (slash commands, `@` mentions). Skills flyout mirrors the existing slash-command UI; **Resources flyout is still a placeholder** — final resource types and what info to surface per type remain undefined. **Sorting/ordering of recent resources in the autocomplete is unresolved** — candidate options are by creation date, usage frequency, or type; likely needs real usage analytics post-ship since patterns will probably vary by user type. Resources tagged in a message appear inline, highlighted by type (same visual treatment as skills, consistent with the 2026-10-07 color-coding idea above).

**Implicit resources, now a named concept to formalize, not just an idea:** explicit = user-tagged via `@`; implicit = auto-inferred from what's visible on screen (current AOI, open order, viewed image) and refreshes dynamically as the user navigates. **Atanas wants to elevate the on-map AOI specifically to a formal implicit resource object** — implicit orders and images (previews/highlights) are also candidates. This is the concrete next step beyond the "implicit resources display automatically, side-scrolling" idea floated 2026-10-07.

**Footer "sources" pill repurposed as a resource-transparency surface** — instead of (or in addition to) web-search sources, it would show everything Rowan actually consumed for a given response: possibly split into web sources, platform resources, Skyfi resources, and memories. Goal: give users a clear at-a-glance view of what Rowan "saw" when generating an answer. Directly extends the "sources expander reuse idea" floated 2026-10-07 above — now has a concrete split proposed, not just "reuse it somehow."

**New, higher-stakes problem surfaced: silent AOI reshaping erodes trust.** Rowan currently silently reshapes a user's AOI to fit a vendor's minimum-size constraint without telling them — traced directly to real support tickets (customers receiving imagery for an AOI they don't recognize), made worse when the user is in Big Rowan or a screen without the map visible. **This is the same AOI-immutability principle already decided for Collection Orchestration** (see [[project_collection_orchestration]] Round 25: "what the user draws on the map stays on the map, unless the user changes it themselves") — Rowan is currently violating that same principle silently. **Two remediation paths proposed, Atanas open to building both:**
- Surface the AOI change visibly in the implicit-resources footer so the update is obvious.
- Emit a confirmation button ("add to cart") instead of acting automatically, keeping the user in the loop before anything changes.

**New pattern surfaced from Jackson's question: Rowan confirmation/follow-up components.** Broader than resources — applies to any Rowan clarification exchange. Framed as a small component library: yes/no, select box, checkbox, each optionally linked to a specific resource. **Atanas to write a one-pager** on these components and how they relate to Rowan's confirmation/follow-up flows — this is a concrete new design-relevant doc to watch for.

**Geo search (Brandon's work) starting integration into Rowan this week** — service itself is ready; Brian starts integration this week, Chris picks it up next week. Currently a POC/internal demo behind a feature flag, not customer-facing. **Naming conflict flagged:** "change detection" overlaps with Kim's existing work — needs resolving before it ships more broadly. Plan is to expose Brandon's work internally first, then figure out monetization/exposure strategy later.

**PRD sequencing, relevant for Jackson's own planning:** Atanas is prioritizing **memory and customizer** next (see [[project_rowan_admin_settings]], [[project_rowan_customizer_build]]), and explicitly wants **resources and projects wrapped up first** to avoid spreading design/eng across too many parallel threads.

**Next steps:** Ryan to flesh out richer resource response cards (analytic-insight cards like vehicle counts, clearer AOI visualization in the footer). Atanas to write the confirmation/follow-up components one-pager. Follow-up sync planned for next week to continue resources/projects alignment, with memory-PRD review to follow once Atanas finalizes it.

**How to apply:** when next picking up Rowan Resources design work, the live open items are (1) defining the Resources flyout's actual resource types/info, (2) formalizing the on-map AOI as an implicit resource object, (3) designing the repurposed sources-pill split, and (4) whatever comes out of Atanas's confirmation-components one-pager — watch for that doc. Flag any future AOI-auto-reshape design discussion against the Collection Orchestration precedent: Rowan should either visibly surface the change or require confirmation, never reshape silently.
