---
name: reference-design-system-logos-partners
description: "SkyFi Constellation Library logo components — own brand, satellite data-provider partners, white-label/defense partners"
metadata: 
  node_type: memory
  type: reference
  originSessionId: b9b02b36-af15-43db-9064-4987c3f17ccf
  modified: 2026-08-20T13:55:44.187Z
---

Snapshot of the ❖ Constellation Library (Figma fileKey `Wp2S9zsRL4Xkc6l0G4oqjd`) as of 2026-08-20 — this library is edited frequently, re-verify via `search_design_system` before relying on specifics for implementation. See [[reference-skyfi-design-system]] for query instructions.

## SkyFi's own brand marks
`Logos/SkyFi Logo (R)`, `Logos/SkyFi Logo Circle`, `Side Nav Bar Logo`, `SkyFi Pro Badge` (subscription tier badge, not a logo but brand-adjacent)

## Satellite imagery data-provider partners
These are companies whose satellite imagery SkyFi resells/aggregates through its marketplace — their logos are needed wherever imagery is attributed to its source provider (e.g. in Archive Images result cards, see [[reference-design-system-components-product]]):
- `Logos/Planet/{Planet Wordmark, Planet Select, Planet Select (Cropped)}`
- `Logos/ICEYE`, `Logos/ICEYE US Direct` (separate US-specific entity mark)
- `Logos/SatVu` — description notes: "Dark logo ripped as SVG from their support site. Light logo recreated based on their PNGs. White is unverified, but used in our filters." — flag the white variant as unverified if precision matters
- `Logos/BlackSky B` (updated 2026-08-14), `Logos/BlackSky Full` (updated 2026-08-18 — most recently touched logo in the whole library, active work)
- `Logos/DEPRECATED Maxar Logo` — Maxar was presumably a former/removed data provider

## White-label / reseller / defense-sector partners
- `Logos/Vantor`, `Logos/Vantor Orb` (current); `Logos/DEPRECATED Vantor Wordmark-black 1` (description: "originally stripped from website before having the official assets" — a placeholder that's since been superseded)
- `Logos/TacSRT`
- `Logos/SIIS` (updated 2026-08-13, active)
- `Black Bear (6 Principals)` (updated 2026-06-30) — name suggests a partner/program identity, not a typical company wordmark; worth confirming context with a design-system owner
- Vantor also has its own accent color palette (Vantor Purple/Plum/Blue/Teal/Aqua) and a `sip/socom` color token group exists separately — see [[reference-design-system-colors]] for usage rules. Given TacSRT, SIIS, and the SOCOM-named tokens, at least some of these partners are defense/government-sector white-label deployments.

## Third-party store badges
`Button/App Store Buttons (Google Play, App Store)` (component_set) — standard app-store badge buttons, listed here since they're logo-adjacent rather than typical UI buttons.

How to apply: when building imagery-provider attribution UI, pull from the data-provider group above (Planet/ICEYE/SatVu/BlackSky); never use Maxar (deprecated). When building white-label/partner-branded surfaces, confirm which partner and pull matching logo + [[reference-design-system-colors]] brand tokens together.
