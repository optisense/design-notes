---
name: project-tasking-text-style-audit
description: "Text-style audit of the Tasking/Archive-filter componentry against the live SkyFi webapp (2026-10-01) — real font-weight bugs found and fixed in Forms/Checkbox Card and Section Header"
metadata:
  node_type: memory
  type: project
  originSessionId: a4a25bd0-dfec-463f-b807-703748f0533e
  modified: 2026-10-01T21:02:40.204Z
---

Jackson asked to audit text styles across the Tasking-page componentry and align to the real SkyFi webapp. Method: opened `app.skyfi.com/tasking` (real order flow) and `app.skyfi.com/explore/commercial` → Filters overlay panel (the real home of `Forms/Checkbox Card`/`Image Type Filter`/`Resolution Filter`/etc. — these are Archive-filter components, NOT Tasking-flow components, even though they were built on the Tasking page in Figma for convenience), and read `getComputedStyle` via injected JS rather than eyeballing screenshots. See [[reference_design_system_typography]] for the general "no single reusable type scale" finding this continues, and [[project_rowan_customizer_build]] for the earlier precedent that text styles must be matched per real analogous component, not assumed uniform.

## Ground-truth values captured (Inter family throughout)
**Archive Filters overlay panel** (`Filters` button in the Explore/Archive results list):
- Panel title "Filters": 20px/600 (Semi Bold)/30 line-height, `#09090B`
- Filter-family section titles ("Date Range", "Capture Time", "Maximum Clouds on Image", "Sensor", "Resolution", "Bands", "Provider"): **16px/600 (Semi Bold)/24**, `#09090B` — this is `Filter Header`'s real spec, already correct in Figma.
- "Select All"/"Deselect All" links: 12px/700 (Bold)/20, `#464646`
- Checkbox-card label (e.g. "Optical", "Ultra High ≤ 15 cm per pixel"): **14px/500 (Medium)/20**, `#09090B` — confirmed identical whether the card is checked or unchecked (tested by unchecking one). This is `Forms/Checkbox Card`'s `Label` text.
- "Apply Filters" button: 14px/700/20, white-on-black. "Reset All Filters": 14px/700/20, `#464646`.

**Tasking order flow** (`app.skyfi.com/tasking`, real AOI drawn):
- Page title "Order New Image": 20px/600/24, `#4D4D4D` (notably dimmer gray than the Filters panel title, which is near-black).
- **True accordion-toggle titles** (the literal clickable row that expands/collapses, e.g. "Advanced Options"): 16px/600 (Semi Bold)/24, `#000000`.
- **Static (non-toggle) section labels** — "Resolution", "Capture Attempts", "Time of Capture", and nested sub-headers inside an already-expanded accordion like "Select Provider"/"Maximum Clouds on Image": **16px/500 (Medium)/24**, `#09090B`. Same visual component family as the toggle titles, genuinely different weight.
- Radio-card label ("Super High >15 cm..."): 14px/500/20, `#09090B`. Radio-card subtext ("Area size..."): 12px/400/14.4, `#747474`.
- "Select Capture Opportunity" button: 14px/700/18, `#18181B`. "Hide Options" link: 14px/500/16.

## Real bugs found and fixed (2026-10-01), in both Constellation (`Wp2S9zsRL4Xkc6l0G4oqjd`) and Staging (`DeV14owQKvNZY4rz0tRkCo`)
1. **`Forms/Checkbox Card`'s `Label` text weight was inconsistent across variants**: `Selected=False`/`Selected=Hover` were Regular (400), `Selected=True` was Medium (500). Live evidence shows weight never changes with selection — fixed all three variants to Medium (500).
2. **`Section Header`'s `Title` is one shared master always bound to the 600-weight text style** — correct for true toggle usages (`Advanced Options` ×4 providers, `Tasking Preferences`, `Advanced Options (Optical)`'s new Collapsed/Expanded pair — these matched a `Property 1=Collapsed/Expanded` or `State=Collapsed/Expanded` variant pairing in Figma, a decent proxy for "this is a real accordion toggle"), but **wrong for static non-toggle usages** that happen to reuse the same master: `Resolution`, `Capture Attempts`, and the SAR/Thermal sub-headers `Polarization`, `Azimuth angle`, `Product type`, `Maximum Acquisition Angle`. Fixed those 6 instances' `Title` text to Medium (500) via per-instance override (the shared master itself stays 600, correctly serving the toggle cases).
3. **`Filter Header`'s `Title` was already correct** (bound to the real 16/600 text style) — no change needed there.

**How to apply**: when auditing any other Tasking/Archive text node, classify it first — is it a literal clickable accordion-expand control, or a static label that merely looks similar? Figma's `Section Header` component conflates both roles under one master; don't assume every instance should match the master's bound style. A decent heuristic: check whether the instance's component sits inside a `COMPONENT_SET` with `Collapsed`/`Expanded` (or `Property 1=...`) variants — if yes, it's a real toggle (600); if the component is a lone standalone `COMPONENT` with no such pairing, it's very likely a static label (500) — but verify against the live app's `getComputedStyle` directly rather than trusting the heuristic alone, since Jackson may not have built every true toggle's Collapsed variant in Figma yet.

**Not yet audited**: Provider Filter, Date Range Filter, Bands Filter's own internal row/label text (only their `Filter Header` title was confirmed); Advanced Options (Umbra)'s sub-headers (never screenshotted this session); the Day/Night and Time-of-Capture segmented-control label styling; whether `Tasking Preferences`/`Image Preferences accordion` are genuinely interactive toggles live (inferred by analogy to `Advanced Options`, not independently confirmed via direct `getComputedStyle` sampling).
