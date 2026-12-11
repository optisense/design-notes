---
name: reference-design-system-typography
description: SkyFi Constellation Library typography tokens — real named {Weight}/{Size} TEXT styles confirmed to exist (correcting an earlier stale "none found" claim), font-size/line-height primitives, copy-casing rules
metadata: 
  node_type: memory
  type: reference
  originSessionId: 7e61aef9-f02d-470d-8fe3-18a58e13a794
  modified: 2026-11-09T17:57:57.416Z
---

## CORRECTION, 2026-11-09: named TEXT styles DO exist — the "none found" section below is stale
During [[project_order_cart_receipt_audit]]'s text-styles audit, a live `search_design_system` query confirmed real, published, reusable TEXT styles at top level in ❖ Constellation Library, pattern **`{Weight}/{Size}`** (e.g. `Semibold/Medium`, `Bold/Large`) — exactly the "aspirational" consolidated scale the Confluence doc below describes, except using the weight-first naming the Component Naming Standards doc says is still current (not the `Heading/Body/Label` names the Confluence doc proposes — those remain unbuilt).

**Confirmed real styles (Inter family unless noted), by weight:**
- `Regular/2XSmall`(12px/lh18), `XSmall`(13px/lh110%), `Small`(14px/lh21), `Medium`(16px/lh24)
- `Medium/XSmall`(12px/lh18), `Small`(14px/lh20), `Medium`(16px/lh20), `XLarge`(20px/lh20)
- `Semibold/XSmall`(12px/lh18), `Small`(14px/lh20), `Medium`(16px/lh20), `XLarge`(20px/lh24), `2XLarge`(24px/lh24) — **no `Semibold/Large` exists**, confirmed by direct search (gap in the ramp between Medium and XLarge)
- `Bold/2XSmall`(9px/lh20), `XSmall`(12px/lh16), `Small`(14px/lh20), `Medium`(16px/lh24), `Large`(18px/lh20), `2XLarge`(24px/lh36) — **no `Bold/XLarge` exists**, same kind of gap (between Large and 2XLarge)
- Plus `Mobile/` and `Rowan/` namespaced variants, and legacy `Deprecated/Chakra/...` ones (per [[reference_design_system_component_naming_standards]]'s lifecycle rules).
- **Never use `Deprecated/Chakra/...` text styles** (deprecated 2026-10-22; their descriptions say which `{Weight}/{Size}` style replaces them, e.g. "use Medium/Small instead"). Only use the plain `{Weight}/{Size}` styles. See [[feedback_never_use_deprecated_design_assets]].
- **No mono-family named style exists** — every style resolved above is `Inter`. Text that's intentionally `IBM Plex Mono` in real code (e.g. cart timezone badges) has no named-style match; leave it on raw primitives rather than force-fitting an Inter style.

**Standing rule for any future text-style audit, per Jackson:** match the real weight+size as closely as possible; where the exact size doesn't exist in that weight (confirmed gaps like `Semibold/Large` and `Bold/XLarge` above), fall back to the next **smaller** named style in that weight, not the next bigger one.

The "No general-purpose reusable TEXT styles found" section immediately below is now known-stale (confirmed wrong, not just unverified) — kept for history, but don't act on it.

Snapshot of the ❖ Constellation Library (Figma fileKey `Wp2S9zsRL4Xkc6l0G4oqjd`) as of 2026-08-20 — this library is edited frequently, re-verify via `search_design_system` before relying on specifics for implementation. See [[reference-skyfi-design-system]] for query instructions.

## Font-size primitives (variable collection: "Primitives Tokens", path `float/font-sizes/{step}`)
A Chakra/Tailwind-style named scale: `2xs, xs, sm, md, lg, xl, 2xl, 3xl, 4xl, 5xl, 6xl, 7xl, 8xl, 9xl`. No pixel values were exposed by search — resolve via `get_variable_defs` on a node or open in Figma.

## Line-height primitives (path `float/line-heights/{name}`)
`shorter, short, moderate, tall, taller` — again a Chakra-style named scale, no raw values exposed.

## No general-purpose reusable TEXT styles found
Multiple targeted searches ("typography text style", "heading text style", "font size", "font weight line height") did NOT surface a system-wide set of reusable Figma TEXT styles (e.g. "Heading/H1", "Body/Regular") the way the color and effect layers have reusable styles. What did surface instead:
- Semantic **text color** variables (see [[reference-design-system-colors]]) — these are colors, not type styles.
- A feature-specific TEXT style set scoped to **Rowan** only (`Rowan/Header`, `Rowan/Bullet Body`, `Rowan/Bullet Title`, `Rowan/Body Regular`, `Rowan/Body Semibold`, `Rowan/Thinking Body`) — see [[reference-design-system-rowan-feature]].

This means either (a) general typography is defined at the component level via the font-size/line-height primitives directly (e.g. Chakra text presets baked into components rather than published as Figma text styles), or (b) a system-wide type scale exists but isn't indexed by `search_design_system` the way other asset types are. Don't assume it's fully absent — confirm with a design-system owner or by opening a text node in the Figma file directly before concluding there's no canonical H1/H2/Body scale.

How to apply: for non-Rowan UI work, reference the font-size/line-height primitives directly rather than assuming a named text-style equivalent to "Heading 1" exists as a reusable Figma style.

## Named type-style set now documented (but still aspirational), Confluence "Typography" page updated 2026-10-02
Ryan published/updated the "Typography" doc (Confluence PD space, page `1170505796`, point of contact Ryan Arnaudin) with a full semantic type-style table: `Display`, `Heading/xl|lg|md|sm`, `Body/lg|md|sm`, `Label/md|sm`, `Caption`, `Badge`, `Mono/md|sm` — each mapped to a size/weight/line-height combo. **This is explicitly a proposal, not yet real**: the page says "this section is aspirational," current Figma styles are still organized by weight > size (matching what the August snapshot above found), and one of the page's own "still to define" checklist items is literally "publish the styles above as Figma text styles in the ❖ Constellation Library." Don't cite these names as if they exist in Figma yet — check `search_design_system` before using one in a build. If Figma and this doc ever disagree once the styles are published, the doc says Figma wins.
- Typefaces: **Inter** for everything interface (headings are just Inter set heavier, not a second typeface), **IBM Plex Mono** only for copyable/exact-alignment values (API keys, IDs, URLs, coordinates, currency/resolution columns, chart legend values) — never for anything read as a sentence.
- Four weights only: `normal` 400, `medium` 500, `semibold` 600, `bold` 700 — Chakra defines through 900 but only these four ship.
- Accessibility specifics worth remembering: 12px minimum and only for captions/badges/legends (never `2xs`/10px in product UI), body text needs 1.5 line height minimum, contrast 4.5:1 under 24px (3:1 above), truncation always needs a full-value fallback (tooltip/title/expansion) — never truncate IDs/coordinates/filenames without one, and all-caps buttons are explicitly called out as being deprecated — ties directly into [[reference_design_system_spacing_shadow]]'s "all-caps crusade" entry, same push restated in writing now.
- **Copy/content casing rule, new and relevant to "copy" work specifically**: AP title case for buttons/titles/tabs, sentence case for everything else — sourced from a separate linked "Content Design Guidelines" page (Confluence PD space, page `2153316368`), not yet read into memory itself. Also: don't use italics for emphasis (use weight or rewrite), don't underline anything except links, don't center-align body text (left align, ragged right), keep body lines under ~75 characters by constraining the container in wide map/panel layouts.
- Text color still maps to semantic fg tokens as already tracked in [[reference-design-system-colors]]: Primary → `fg`, Secondary → `fg.muted`, Tertiary → `fg.subtle`.
