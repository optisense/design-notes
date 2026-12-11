---
name: reference-design-system-colors
description: "SkyFi Constellation Library color tokens — primitive ramps, semantic roles, brand/partner theming, satellite-analytic gradient scales"
metadata: 
  node_type: memory
  type: reference
  originSessionId: b9b02b36-af15-43db-9064-4987c3f17ccf
  modified: 2026-11-10T18:23:20.598Z
---

Snapshot of the ❖ Constellation Library (Figma fileKey `Wp2S9zsRL4Xkc6l0G4oqjd`) as of 2026-08-20 — this library is edited frequently, re-verify via `search_design_system` before relying on specifics for implementation. See [[reference-skyfi-design-system]] for query instructions.

## Primitive color ramps (variable collection: "Primitives Tokens")
Raw numeric-scale ramps (50/100/...900 style), path `color/colors/{name}/{step}`. Confirmed present: `white`, `black`, `red` (50, 100, 800, 900 seen), `cyan` (50, 100, 200, 400, 500, 600, 800 seen), `blue/50` seen. Likely a full 50–900 ramp per hue given the pattern (teal and blue also referenced in semantic border tokens below) — not exhaustively enumerated. No hex values were exposed by search; resolve via `get_variable_defs` on a node using the token, or open in Figma.

## Semantic text color tokens (`color/text/...`)
| Token | Description |
|---|---|
| `text/fg` | Primary text |
| `text/fg muted` | Secondary text |
| `text/fg subtle` | Tertiary text |
| `text/fg info` / `fg success` / `fg warning` / `fg error` | Status text colors |
| `text/fg inverted` | Inverted text (for dark surfaces) |
| `text/fg inverted secondary (custom)` | Inverted secondary text |
| `text/fg sidebar (custom)` | Sidebar icons and text |
| `text/fg understated (custom)` | Alternative secondary text |
| `theme/red/red fg` / `red contrast` | Red-themed text variants |
| `theme/brand/brand fg` | "SkyFi and White Label brand primary text" |

## Semantic border color tokens (`color/border/...`)
`border` (default), `border muted` (secondary), `border subtle` (tertiary), `border info`/`error`/`warning`/`success`, `border inverted`, `border emphasized`, `border black (modal)` / `border white (modal)` (black/white or white/black border pairs specifically for modals), plus per-theme borders: `theme/red/red border`, `theme/teal/teal border`, `theme/blue/blue border`.

## Brand color roles — Chakra v3-style semantic role set
Full role set exists for the **primary brand** color and a **secondary brand** color, matching Chakra UI v3's semantic color-palette convention (solid/contrast/fg/muted/subtle/emphasized/focusRing) — this is a concrete signal the semantic layer has been migrated to Chakra v3 conventions even though some component instances/effect styles haven't (see [[reference-design-system-migration-status]]):
- `theme/brand/{brand solid, brand contrast, brand fg, brand subtle, brand muted, brand emphasized, brand focusRing}` — all explicitly described as "SkyFi and White Label brand ..."
- `theme/brand secondary/{brand secondary subtle, brand secondary muted, brand secondary emphasized, brand secondary solid, brand secondary contrast, brand secondary focus ring, brand secondary fg}`
- Button-specific brand tokens: `theme/brand/{button, button hover, button active}` (primary buttons/controls), `theme/brand/{secondary button, secondary button hover, secondary button active}`, `theme/brand/attention button` ("SkyFi and White Label brand attention buttons like Checkout")
- `theme/brand/bg input field` — input field background

## Modal-specific and misc tokens
`white (modal)`, `black (modal)` — raw semantic colors for modal surfaces (paired with the border/border black|white (modal) tokens above).

## SOCOM/defense theme variant
`sip/socom primary`, `sip/socom selected item`, `sip/socom primary transparent` — a dedicated `sip` token group, distinct from the generic `theme/brand` tokens, strongly suggesting a SOCOM (US Special Operations Command) or defense-sector-specific white-label color theme. Worth asking a design-system owner for confirmation of what "sip" stands for before building against it.

## Partner brand accent colors (styles, not variables)
`Partner Brands/Vantor/{Vantor Purple, Vantor Plum, Vantor Blue, Vantor Teal, Vantor Aqua}` (FILL styles). Usage guidance straight from the style descriptions:
- **Vantor Purple** — "our only secondary color and should be used thoughtfully—as an accent, not the star. It's great for buttons, highlights and moments that need emphasis, but avoid using it as the dominant color in layouts. When in doubt, keep it subtle."
- **Vantor Plum / Blue / Teal / Aqua** — tertiary colors, "should only be used in more detailed contexts, like charts, diagrams or complex data visualizations. Always use Vantor Purple before falling back to these."

## Analytic gradient styles (satellite data-visualization, FILL styles)
`Gradients/Analytic/{Scale/Warm, Fire Scale, Scale/Magma, Scale/Inferno, Scale/Viridis, Scale/Rainbow (Red to Green), Yellow-to-Purple}` — a distinct token category for visualizing satellite-derived analytic data, separate from UI/brand colors:
- **Fire Scale** — explicitly for "NASA FIRMS visualization" (active fire/thermal detection)
- **Rainbow (Red to Green)** — explicitly for "NDVI visualizations and legends" (vegetation index)
- Magma/Inferno/Viridis — standard perceptually-uniform scientific colormaps (matplotlib-style), likely for other raster/analytic overlays
- Yellow-to-Purple, Scale/Warm — no description captured; purpose not confirmed

How to apply: use these only for map/analytic-layer legends and overlays (fire, vegetation, other satellite-derived rasters) — never for general UI, which should use the `theme/*` semantic tokens above.

How to apply: when building or reviewing UI for a specific brand context, use the `theme/brand/*` and `theme/brand secondary/*` semantic tokens rather than primitives directly — that's what makes white-label re-theming work. Vantor-specific styles are for Vantor-branded surfaces only, not general SkyFi UI.

## Two real gotchas found 2026-09-22, building a Non-Rowan gray card's hover/active states (see [[project_gray_card_hover_pattern]])

**`theme/brand/button hover` deliberately inverts by theme, don't reuse it blindly for a state that also needs to touch text color.** Resolved values: Dark mode → `colors/brand primary (consumer prod)/100` (light gray, ~0.85 — lightens a dark surface on hover). Light mode → `colors/brand primary (consumer prod)/700` (dark gray, ~0.27 — darkens a light surface on hover). This is correct and intentional for a *hover* wash sitting under text that doesn't change color. It breaks if reused for a heavier state (e.g. Active/pressed) without also making foreground text/icon color state-aware — in Light mode a 50%-opacity dark wash over default near-black text collapses contrast. Real fix applied: any state built on this token that meaningfully darkens the surface needs foreground content to go unconditionally white in that state, not just inherit the theme-aware default text token.

**"Selected" state real tokens, confirmed 2026-11-10 in [[project_mosaic_ordering_prd]]: `theme/brand/bg selected` (fill) + `theme/brand/border highlight` (stroke) — not `border/border warning`.** Collection Orchestration's `AOI Card` selected state uses `colors/orange/50` fill + `border/border warning` (→ `colors/orange/500`, a sharp orange ~#F97316) — that's a real, shipped pattern, but it's the *warning* semantic repurposed for selection, not a dedicated "selected" token. The actual dedicated pair is `theme/brand/bg selected` (also aliases to `colors/orange/50`, so the fill looks identical) and `theme/brand/border highlight` (resolves to a distinctly softer gold/amber, ~#FBD38D / rgb(251,211,141) — NOT the same color as border-warning despite both reading as "orange-ish" at a glance). `theme/brand/bg selected`'s own description confirms it "supersedes `theme/brand/bg highlight` (deprecated 2026-10-01)" — so `bg highlight` is the deprecated predecessor, `bg selected` is current. **How to apply:** for a genuine "this is selected" treatment (cards, map shapes, list rows), bind to `bg selected` + `border highlight`, not `border warning` — reserve `border/border warning` and `background/bg warning` for actual warning messaging. The two are easy to conflate since no obvious "selected card" example existed elsewhere to copy from at the time.

**All-caps UI labels are being actively deprecated system-wide, confirmed 2026-11-10.** Several `Deprecated/Chakra/.../Uppercase` text styles explicitly say "all-caps UI is being phased out... use [X] in sentence or title case" instead. Jackson independently hand-edited an all-caps gold "MOSAIC SELECTION" kicker label down to plain Title Case, dark `text/fg`, no letter-spacing, using the ordinary `Semibold/Medium` style — confirming this isn't just a style-guide note nobody follows. **How to apply:** don't invent new all-caps/letter-spaced "eyebrow" labels for new UI; use a real registered text style in sentence or Title Case instead, even for things that feel like they "should" be a small caps tag.

**`border/border white (modal)` is not a simple Light/Dark-aware token — don't use it as a generic "give me white" shortcut.** It resolves through a *separate* local variable collection ("white (modal)", not the main Semantic Tokens Light/Dark modes) whose own mode defaults to Light (→ white) regardless of which Semantic Tokens mode is active on the frame. It happened to give the right answer (white) when tested, but that's incidental — it depends on that inner collection's own mode never being explicitly set to Dark somewhere upstream. Scoped for actual modal surfaces; don't reach for it as a general "white border" token outside that context. For a genuine mode-safe near-white stroke, use a plain gray-ramp step (e.g. `colors/gray/50`) or a hardcoded white paint instead.
