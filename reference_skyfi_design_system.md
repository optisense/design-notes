---
name: reference-skyfi-design-system
description: "Master pointer to SkyFi's Figma \"❖ Constellation Library\" design system and how to query it"
metadata: 
  node_type: memory
  type: reference
  originSessionId: b9b02b36-af15-43db-9064-4987c3f17ccf
  modified: 2026-10-23T14:54:17.205Z
---

**Standing rule (2026-12-09): never build with anything deprecated.** Anything named `Deprecated/...`, `.Retired/...`, `DEPRECATED`, `LEGACY`, or whose description starts "Deprecated YYYY-MM-DD" is off limits for new work, even if an older memory or a search hit points at it. Use the replacement named in its description. Details and a known-deprecated list: [[feedback_never_use_deprecated_design_assets]].

Snapshot of the ❖ Constellation Library (Figma fileKey `Wp2S9zsRL4Xkc6l0G4oqjd`) as of 2026-08-20 — this library is edited frequently (component `updatedAt` timestamps seen ranging into Aug 2026), re-verify via `search_design_system` before relying on specifics for implementation.

**File:** https://www.figma.com/design/Wp2S9zsRL4Xkc6l0G4oqjd/❖-Constellation-Library
**Library key:** `lk-9c09998b14494209ac6a87bcb9ccb6f8b0a9e1917f84a574fff68a3bcefeb0d42a7542ce02d641eee473dc29fe1fce03150c4294c0a919a6a26b5faed26f0690`
**Library name:** "❖ Constellation Library" (source: team library, subscribed in this file)

## How to query this design system
Use the Figma MCP's `search_design_system` tool with `fileKey: "Wp2S9zsRL4Xkc6l0G4oqjd"` and `includeLibraryKeys` scoped to the library key above (other libraries like Material 3, Apple OS kits are attached/available in this file but are NOT part of SkyFi's own system — exclude them). Each call takes exactly one query intent — no OR'ing terms together, so run multiple targeted queries for broad surveys.

`get_metadata` does NOT work for whole-file enumeration — it mirrors the Figma **desktop app's currently-open page only**, not the full file. It returned just one top-level page ("Icons") because that's what happened to be open. Don't rely on it for surveying the library; use `search_design_system` instead.

Exact hex values, pixel sizes, and font family names generally aren't exposed by `search_design_system` results — only token names/paths/descriptions. Resolving a concrete value requires `get_variable_defs` against a specific node that uses that variable (impractical for enumerating a whole palette) or opening the node directly in Figma.

## Index of design system memory files
- [[reference-design-system-colors]] — primitive color ramps, semantic color tokens, brand/partner-brand color roles
- [[reference-design-system-typography]] — font-size/line-height primitives and the Rowan-specific text styles (no general-purpose type scale found as reusable Figma TEXT styles)
- [[reference-design-system-spacing-shadow]] — spacing scale, effect/shadow styles (radius tokens: none found after multiple searches)
- [[reference-design-system-icons]] — Lucide-based icon system + legacy custom icon set marked for deletion
- [[reference-design-system-components-core]] — generic UI components (buttons, inputs, overlays, navigation, data display)
- [[reference-design-system-components-product]] — SkyFi/satellite-imagery-domain-specific components (Archive Images, AOI, tasking, mapping)
- [[reference-design-system-rowan-feature]] — the "Rowan" AI chat feature's dedicated components/styles
- [[reference-design-system-logos-partners]] — SkyFi + partner/data-provider + white-label brand logos
- [[reference-design-system-migration-status]] — Chakra UI v2→v3 migration in progress, deprecation naming conventions
- [[reference-design-patterns]] — recurring interaction-pattern guidelines (panel layout, modal-vs-drill-in, confirmations, RBAC visibility, empty states, Rowan tables)

## Wiki documentation hub
Confluence home page, **renamed "Constellation Design System"** by Ryan on 2026-10-22 (PD space, id `1170833437`, https://optisense.atlassian.net/wiki/spaces/PD/pages/1170833437/Constellation+Design+System) is the doc-side index — **Figma is canonical, these pages describe it and don't define it; if they disagree, Figma wins and the page needs updating.** Status: Constellation is explicitly **alpha** — token layer solid, some foundations still consolidating, a handful of common components not yet built; where the system is silent or missing a component, use themed Chakra v3 defaults rather than a one-off.

**Source-of-truth table, now explicit on the home page**: design intent (components/variables/text styles/icons) lives in Figma; **shipped implementation lives in SkyFi Storybook (https://storybook.skyfi.com/)** — new concrete pointer, not previously captured; documentation lives in this Confluence space. When Figma and production differ, anyone who spots it logs it, design+eng decide together whether to fix code/update Figma/accept the gap, and agreed fixes get logged as tickets (even low-priority ones) so they're tracked. **This wiki names things; it doesn't store values** — hex/px/shadow values live only in Figma and code, never copied into a wiki page, so a value change can't leave a page stale.

**New, 2026-10-22: "How AI tools read Constellation."** The Figma library carries a short set of guideline files that Figma's own AI tooling reads whenever someone uses it against Constellation (naming, components, tokens, content, what to avoid) — condensed from this wiki space. This space is the source; the guideline files follow it. **Whenever a wiki page changes in a way that affects how something is built or named, the matching Figma guideline file needs updating too.** Component names/descriptions matter doubly now — designers search by them, and so does AI tooling.

**Confirmed via Ryan's own Slack announcement** (#design-internal-ish channel `C0A8MQAMU3W`, 2026-10-22 4:52pm MDT, https://skyfi-workspace.slack.com/archives/C0A8MQAMU3W/p1792709550318129): same-day Figma changes alongside the wiki rewrite — text styles regrouped (web app set now top-level `Weight/Size`, `Mobile/` and `Rowan/` in their own folders), old Chakra text styles moved to `Deprecated/Chakra/*` (nothing in the library still references them), shadows renamed to `Light Mode Shadows/*` / `Dark Mode Shadows/*` at top level. **"Next Up" per Ryan: he's already generated the Figma guideline MD files from these wiki pages, pending final review before publishing to the library** — this is the mechanism the "How AI tools read Constellation" section above describes, actively in progress, not hypothetical.

**Important nuance from the same message, easy to miss**: Ryan explicitly flags that **Spacing/Shape and Elevation are proposed target state, not current reality** — "aren't in wide use yet." Typography got more guidance layered in but still has known gaps in the web-app ramp. **Treat those specific pages as where the system is headed, not a description of what's already built** — use the new tokens in new work, push back or propose fixes where they don't fit, and the gap closes over time. Component Naming Standards, by contrast, is marked Ratified — that one's not aspirational.

Sub-pages (as of 2026-10-22): Color (`1171062816`), Typography (`1170505796`, see [[reference-design-system-typography]]), Elevation (`2459598852` — first draft, published 2026-09-23, updated 2026-10-22, now read — see [[reference-design-system-spacing-shadow]]), **Spacing and Shape** (`2549415938` — brand-new page, first draft, published 2026-10-22, now read — see [[reference-design-system-spacing-shadow]]), Iconography (`1170669598`), Component Library (`2011103233`), Patterns (`2460942337`, see [[reference-design-patterns]]), Content Design Guidelines (`2153316368`), "Figma for Designers: Process and Practices" (`1341652995`, referenced but not yet read in [[reference-skyfi-design-process]]), **Component Naming Standards** (`2489909274` — brand-new page, **status Ratified**, rev 3 amended 2026-10-22, now read — see [[reference_design_system_component_naming_standards]]), "Design System Updates / Contributing to Constellation" (`2053079045`, see [[feedback_constellation_publish_workflow]]).

Contributing: report gaps/bugs/inconsistencies in #design-internal, Figma, or the wiki. New component proposals start in the staging library (https://www.figma.com/design/DeV14owQKvNZY4rz0tRkCo/❖--Staging--Constellation-Explorations), on a `.`-prefixed suppressed page, or a separate file — then need review by another designer before merging into the main library.

## Notable structural findings
- There are actually **two Figma libraries**: the main ❖ Constellation Library (above) and a separate **staging library** (see wiki hub above) used for exploratory/unreviewed work before it graduates into Constellation. (Per Ryan, 2026-08-21 Design System Review.)
- Publish-prevention convention: prefixing a component or page name with `.` prevents it from publishing to the library. A `.`-prefixed page makes everything under it inherit that non-publishing behavior — useful for WIP work living inside the main file without leaking into consumers.
- Deprecation → retirement pipeline (confirmed by Ryan, 2026-08-21; formalized in writing 2026-10-02): rename with a `Deprecated/` prefix → move to a dedicated Deprecated page → rename `Deprecated/` to `.Retired/` and move to a Retired (Unpublished) page once consumers migrate (target within two quarters) → delete only once nothing depends on it, noted in the publish comment. This 3-stage version supersedes an earlier, more elaborate 5-stage naming scheme (`WIP`/`LEGACY`/`ARCHIVED` included) — see [[reference-design-system-migration-status]] for the naming patterns actually observed in the file (now read as debt against two superseded standards) and [[feedback_constellation_publish_workflow]] for the full mechanical writeup (including the Staging→Constellation cut-and-paste recipe).
- Organisms/composites currently live inside Constellation alongside base components, but the team is considering splitting them into their own library — cascade-publishing a huge organism graph on every Constellation publish is a pain point.
- Figma **Slots** (newer feature) are being adopted for composite components — a menu item/menu prototype already uses them. Rule of thumb: any component built without slots or auto-layout is probably old and a good upgrade candidate.
- Two variable collections: **"Primitives Tokens"** (raw scalar values — color ramps, spacing, font-sizes, line-heights) and **"Semantic Tokens"** (role-based, referencing primitives — text/border/background/theme colors). Standard two-tier token architecture.
- "White Label" appears repeatedly in semantic token descriptions (e.g. "SkyFi and White Label brand primary text") — this system is built to theme multiple white-label partner deployments, not just SkyFi's own brand.
- A `sip/socom` token group (`socom primary`, `socom selected item`, `socom primary transparent`) suggests a dedicated theme variant for a SOCOM (US Special Operations Command) or defense-sector white-label deployment — [[reference-design-system-colors]] has details.
