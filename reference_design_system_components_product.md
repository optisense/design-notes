---
name: reference-design-system-components-product
description: "SkyFi Constellation Library product-domain components — Archive Images/satellite imagery search, tasking, mapping"
metadata: 
  node_type: memory
  type: reference
  originSessionId: b9b02b36-af15-43db-9064-4987c3f17ccf
  modified: 2026-08-20T13:55:16.676Z
---

Snapshot of the ❖ Constellation Library (Figma fileKey `Wp2S9zsRL4Xkc6l0G4oqjd`) as of 2026-08-20 — this library is edited frequently, re-verify via `search_design_system` before relying on specifics for implementation. See [[reference-skyfi-design-system]] for query instructions.

## Archive Images (satellite imagery search/browse) — actively developed, most updated 2026-08-11
This is a full component subsystem for browsing/filtering existing ("archive") satellite imagery, SkyFi's core product surface:
- `Archive Images/Archive Image Card (Fast-Add)` — result card with a quick-add-to-cart action
- `Archive Images/Sub-Components/{Fast-Add Button, Archive Image Metadata}`
- `Archive Images/{Resolution, Bands, Sensor (Image Type), Provider, Cloud Cover, Date Range}` — individual filter/metadata components, one per imagery attribute
- `Archive Images/Sort and Filter Toolbar`
- `Archive Images bottom sheet` (mobile pattern)
- `Filters/Mobile Archive Images/Resolution` — mobile-specific filter variant
- `Archive Images/Results List Items/Archive Images/List Footer`
- **Deprecated:** `DEPRECATED/Archive Images/Results List Items`, `Deprecated/Archive Images/Filter Header` — the latter's description explicitly says: *"Deprecated August 11, 2026. Use 'Navigation Panel/Title Bar Header' instead, it is the more general component that also covers this specific case."* — concrete migration guidance, use the replacement named there.

## Tasking / mission planning
- `Mobile Nav - Tasking` (component_set) — mobile nav entry for satellite tasking (ordering new/future imagery, as opposed to Archive's existing imagery)
- `Atoms/AOI/Save Button` — AOI = Area of Interest, the geographic region a user draws/selects for a search or tasking order
- `WIP Map Scale` (component_set, "WIP" in the name — treat as unfinished/in-progress, confirm status before using)

## Mapping
- `Map/Mapbox/Link and Text Attribution` (component_set, updated 2026-07-24) — required Mapbox attribution UI, keep as-is for licensing compliance rather than restyling freely
- `Icon/Lucide/satellite` — generic satellite icon (updated 2026-01-22, i.e. actively maintained/re-touched, not a stale default)

## Organization / project management
- `Projects Folders` (component_set) — user's saved projects/folders organization UI

## Time & metadata display
- `Time/Time Badge`, `Time/Time Stamp with Badge` — used across Archive Images and likely tasking to show capture/order timestamps

## Commerce
- `Add to Cart Footer` (component_set, updated 2026-08-10) — checkout-adjacent UI, pairs with `theme/brand/attention button` color token (see [[reference-design-system-colors]]) used specifically for "Checkout"-style CTAs
- `Deprecated/Button/SkyFi App/LEGACY Cart Checkout` — legacy version, see [[reference-design-system-migration-status]]

## Miscellaneous product UI
- `SkyFi Pro Badge` — subscription/tier badge
- `Image Preferences accordion` — imagery display/preference settings, uses the general accordion pattern (`Button/Accordion Button` + `Icon/Lucide-style Custom/Accordion Chevron {Up,Down}`)

How to apply: this file is the place to check first when building or reviewing any satellite-imagery search, tasking, mapping, or cart/checkout UI — it's SkyFi's core product domain, distinct from the generic UI kit in [[reference-design-system-components-core]].
