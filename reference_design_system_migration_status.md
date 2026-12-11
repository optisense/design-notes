---
name: reference-design-system-migration-status
description: Chakra UI v2→v3 migration in progress across the SkyFi Constellation Library; deprecated-naming conventions
metadata: 
  node_type: memory
  type: reference
  originSessionId: b9b02b36-af15-43db-9064-4987c3f17ccf
  modified: 2026-10-05T15:22:54.385Z
---

Snapshot of the ❖ Constellation Library (Figma fileKey `Wp2S9zsRL4Xkc6l0G4oqjd`) as of 2026-08-20 — this library is edited frequently, re-verify via `search_design_system` before relying on specifics for implementation. See [[reference-skyfi-design-system]] for query instructions.

## The migration
SkyFi's product UI is built on Chakra UI, and the design system shows clear evidence of an in-progress **Chakra v2 → v3** migration:
- Several effect (shadow) styles are explicitly named/described as Chakra v2 leftovers not yet migrated — e.g. `Shadows/Shadow (Light Mode)/DEPRECATED base (Chakra)`, description: *"Chakra v2 style that wasn't migrated to v3"*. Several Light Mode shadow sizes still carry a `(Chakra)` suffix (`sm/md/lg/xl (Chakra)`) while Dark Mode shadows are a clean, unsuffixed set — suggesting Dark Mode was rebuilt post-migration and Light Mode hasn't fully caught up. See [[reference-design-system-spacing-shadow]].
- `DEPRECATED Progress Bar` description: *"Poorly built Chakra v2 import."*
- The semantic brand color tokens (`theme/brand/{solid, contrast, fg, muted, subtle, emphasized, focusRing}`) match Chakra v3's semantic color-palette role naming exactly — the color/token layer looks migrated even where component instances/effects lag. See [[reference-design-system-colors]].
- A cluster of button components were rebuilt/componentized on 2026-08-17: the `Deprecated/Button/SkyFi App/LEGACY {Primary, Secondary, Tertiary Link} Button` + `LEGACY Cart Checkout` are explicitly the *old* SkyFi app buttons, with description noting the replacement is "a rebuild of the legacy SkyFi app button, componentized with icons, variants, updated font, etc." Several `Deprecated/Button/Chakra Button ({Destructive, Gray, RESIN, Inverted})` variants were also touched the same day (2026-08-17), consistent with a coordinated Chakra-button migration pass.
- Modal components (`Chakra Modal`, `Modals/Modal header`, `Modals/Modal actions`, `EULA modal (small/Large)`) were all updated together on 2026-08-17 — another coordinated migration pass.
- `Tooltip` was rebuilt 2026-08-17, superseding `Icon/DEPRECATED Info Tooltip`.

**Takeaway:** 2026-08-17 in particular looks like a concentrated migration/cleanup day touching buttons, modals, and tooltips simultaneously. If doing design-system archaeology or asking engineering about Chakra v3 rollout status, that date is a good anchor point.

## Deprecated-item naming conventions (three observed patterns — all mean "don't build new work against this")
1. **`Deprecated/{Category}/{Name}`** — deprecated item nested under its category path, e.g. `Deprecated/Button/SkyFi App/LEGACY Primary Button`, `Deprecated/Archive Images/Filter Header`
2. **`DEPRECATED {Name}`** or **`DEPRECATED/{Category}/{Name}`** — all-caps prefix, e.g. `DEPRECATED Progress Bar`, `DEPRECATED/Archive Images/Results List Items`, `DEPRECATED/Chakra Menu Button`
3. **`LEGACY {Name}`** — used specifically within the `Deprecated/Button/SkyFi App/` group for the pre-rebuild SkyFi app buttons

These aren't interchangeable synonyms for the same team convention — they look like they accumulated from different eras/contributors. When searching or grepping component names, check for all three patterns, not just one.

**Canonical standard changed again, 2026-10-02**: Ryan rewrote the authoritative "Contributing to Constellation" Confluence doc (page `2053079045`) and simplified the lifecycle from the 5-stage `WIP → (live) → DEPRECATED → LEGACY → ARCHIVED` convention down to **3 stages**: `Deprecated/` prefix (still works, discouraged) → `.Retired/` prefix (dot unpublishes it, existing instances keep working but stop updating) → delete. See [[feedback_constellation_publish_workflow]] and [[reference_skyfi_design_process]] for the full writeup. Practical effect on this file's 3 observed patterns: all of them (plus `LEGACY` and any bare `WIP`/`ARCHIVED` markers found in the wild) now read as **pre-convention debt accumulated against two different superseded standards**, not just one — don't introduce new `WIP`/`LEGACY`/`ARCHIVED` naming going forward, and when deprecating something new, use `Deprecated/` → `.Retired/` only.

## Known replace-with guidance (explicit in descriptions, not inferred)
- `Deprecated/Archive Images/Filter Header` (deprecated 2026-08-11) → use **`Navigation Panel/Title Bar Header`** instead ("the more general component that also covers this specific case")
- `Icon/DEPRECATED Info Tooltip` → use the standalone **`Tooltip`** component
- `Logos/DEPRECATED Maxar Logo` → Maxar is a removed/former data provider; use current provider logos in [[reference-design-system-logos-partners]]
- `Logos/DEPRECATED Vantor Wordmark-black 1` → use **`Logos/Vantor`** / **`Logos/Vantor Orb`**
- Legacy SkyFi app buttons (`Deprecated/Button/SkyFi App/LEGACY *`) → use the rebuilt **`Button/Chakra Button`** family and related current button components in [[reference-design-system-components-core]]

Where no explicit replacement is named in the component description, don't guess — ask a design-system owner or check for a same-named component without the deprecated prefix.

## Additional context from Ryan Arnaudin (Design System Review, 2026-08-21)
- Chakra v2/v3 component imports into Figma tend to come in "janky" — best practice for new work is to **detach and rebuild** the component in Figma rather than reuse the raw Chakra import directly.
- All-caps button labels are deprecated as a style — avoid using all-caps unless there's a real case for critical emphasis.
- There's significant drift between Figma and the actual codebase: Chakra themes vs. variants get confused, there are duplicate buttons in code, and semantic color variables aren't always applied correctly on the code side. The front-end guild owns a Storybook instance (VPN-accessible) with most components imported — worth cross-checking there when a Figma component and its coded counterpart seem to disagree. Ryan was going to share the Storybook link and confirm VPN access works.
- Opportunity floated (not yet built): connect Storybook to Figma via MCP/API so drift between design and code surfaces automatically, rather than being caught ad hoc.
- Ryan's earlier Claude-based design-system audit already has component descriptions drafted; Ryan intended to turn that into a markdown context file Jackson could use as a Claude memory file for AI-assisted component placement.

## theme/brand/bg highlight → theme/brand/bg selected (2026-10-01)
`theme/brand/bg highlight` is deprecated as of 2026-10-01, replaced by `theme/brand/bg selected` (description: "Selected-background state color, aliased to colors/orange/50. Supersedes theme/brand/bg highlight (deprecated 2026-10-01)"). **Gotcha: `bg selected` is still a local/unpublished variable** — `search_design_system` (which only indexes published library assets) does NOT surface it and still returns the old `bg highlight` as if it were current. Don't trust that search tool alone for this one; use `figma.variables.getLocalVariablesAsync()` directly and filter by name, or ask Jackson, when binding any "selected state background" fill. `theme/brand/border highlight` (the stroke-side sibling token, same peach/orange family) is NOT part of this deprecation — it's still current and fine to use for orange-accent strokes (e.g. Resolution Filter's selected-card border, Forms/Radio Card's LEGACYOrange variant).

## Dark mode contrast flagged as too flat — Ryan, 2026-09-14 design sync
While reviewing Jackson's Rowan componentization work ([[project-rowan-v2-exploration]]), Ryan raised a broader, platform-wide concern: the current dark mode (mostly Chakra-derived defaults) has **too little contrast on surfaces and borders** — the muted/subtle/primary surface tokens read as too visually similar to each other by default. His stated intent: boost contrast specifically on those surface/border tokens. Not yet actioned as of this note — flag if doing dark-mode design-system work, since the semantic tokens involved may get revised values.
- Context: Rowan/RESIN was built dark-mode-first and is the closest thing to a maintained dark-mode reference; most of the rest of the commercial app is light-mode-first with dark mode applied inconsistently (see [[project-rowan-v2-exploration]]'s "light-mode Rowan neglected" finding for the mirror-image version of this same light/dark-parity gap).
