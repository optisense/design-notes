---
name: reference-design-system-spacing-shadow
description: SkyFi Constellation Library spacing/sizes/radius scales and shadow/effect styles — now documented on Confluence's "Spacing and Shape" and "Elevation" pages (ratified 2026-10-22)
metadata: 
  node_type: memory
  type: reference
  originSessionId: b9b02b36-af15-43db-9064-4987c3f17ccf
  modified: 2026-10-23T14:37:52.410Z
---

Snapshot of the ❖ Constellation Library (Figma fileKey `Wp2S9zsRL4Xkc6l0G4oqjd`) as of 2026-08-20 — this library is edited frequently, re-verify via `search_design_system` before relying on specifics for implementation. See [[reference-skyfi-design-system]] for query instructions.

## Spacing scale (variable collection: "Primitives Tokens", path `float/spacing/{step}`)
Numeric scale confirmed: `1, 2, 3, 4, 4.5 (stored as "4_5"), 5, 6, 7, 8, 9, 10, ... 48, 52, 56` (gaps between 10 and 48 not enumerated — likely continues at regular steps, e.g. Chakra's default spacing scale). No raw px/rem values exposed by search.

## Sizes primitive scale (variable collection: "Primitives Tokens", path `float/sizes/{step}`)
A separate numeric scale from spacing, confirmed: `0.5 ("0_5"), 1, 2, 2.5 ("2_5"), 3, 4, 5, 6, 7, 8, 9, 10, 11, 20, 44, 52` plus named steps `sm, lg`. Likely used for component/icon dimensions (widths/heights) rather than gaps/padding — Chakra UI keeps a separate `sizes` scale from `spacing` for exactly this reason. No raw px/rem values exposed by search.

## Radius / corner-radius tokens — now documented (Confluence "Spacing and Shape", page `2549415938`, first draft, published/updated 2026-10-22, status: first draft for feedback)
The earlier "none found" conclusion below is superseded — Ryan's new page names real `radii/*` tokens (values still live only in Figma/code, not on the page, per the wiki's own "names things, doesn't store values" rule):

| Token | Use it for |
| --- | --- |
| `radii/none` | Full-bleed surfaces |
| `radii/2xs` | Rare |
| `radii/xs` | Badges, the smallest inputs |
| `radii/sm` | Small controls, tags |
| `radii/md` | Inputs, buttons, tooltips |
| `radii/lg` | Buttons, dialogs, cards |
| `radii/xl` | Large cards |
| `radii/2xl` | The largest container radius — **don't go above this on a container unless it's a pill** |
| `radii/3xl`, `radii/4xl` | Not for product UI containers |
| `radii/full` | Pills, switches, avatars |

**Do's/don'ts on the page**: bind padding/gaps/radius to variables; don't use off-scale px values (5, 10, 15px); don't mix radius sizes on sibling components (e.g. two cards side by side); gently rounded, never bubbly. **Open question on the page itself**: whether these per-use mappings should become hard per-component rules.

**Spacing scale, now with real pixel math**: 4px scale, token number × 4 = px (`spacing/4` = 16px), fractions use a comma not a period since Figma disallows periods in variable names (`spacing/4,5` = 18px). Full scale `spacing/0,5` through `spacing/96`, half-steps `0,5`–`4,5`. Common-use table: `0,5` hairline gaps in small controls, `1` icon-to-label/tight groups, `2` inside controls/between related items, `3` between rows in dense lists, `4` default panel/card padding, `6` between sections in a panel, `8` between major sections, `12` page-level separation, `16` large layout gaps. **Density leans compact — this is a working tool for people reading maps and data**, stated explicitly as a design principle, not just a token note.

**Sizes scale confirmed as same 4px math**: `sizes/1`–`sizes/96` plus named container widths `sizes/3xs` through `sizes/8xl` — use the named widths for panels/dialogs/page containers, not the numeric steps.

**Breakpoints: still not defined** — explicitly called out as an open question on the new page too (use Chakra v3 defaults until a grid/column model is decided). Also still unconfirmed/unmentioned: **opacity**, **z-index/elevation-index**, **motion/duration/easing**, **border-width** tokens as reusable variables — don't assume these exist; check per-component.

## Shadow / effect styles (styleType: EFFECT)
Two full modes: **Light Mode** and **Dark Mode**, path `styles/effect/Shadows/Shadow ({Mode})/{size}`.
- **Dark Mode:** `xs, sm, md, lg, xl, 2xl, inner, inset` — full clean set, no deprecation markers.
- **Light Mode:** `inner, inset` (current/clean) plus a set of Chakra-suffixed sizes still in use: `sm (Chakra), md (Chakra), lg (Chakra), xl (Chakra)`, and a `DEPRECATED base (Chakra)` style explicitly described as "Chakra v2 style that wasn't migrated to v3".

This split (clean Dark Mode set vs. Chakra-suffixed + deprecated Light Mode entries) is itself a signal of the Chakra v2→v3 migration in progress — see [[reference-design-system-migration-status]]. When building new Light Mode UI, prefer the non-"(Chakra)"-suffixed shadow styles where they exist and treat the "(Chakra)" and "DEPRECATED" ones as legacy.

## Related overlay component
`Scrim (Background Overlay)` component_set — the background-dimming layer used behind modals/overlays (distinct from the shadow/effect styles above, which are drop shadows on the elevated surface itself).

## Dynamic "overflow-reveal" shadow pattern — real precedent, not yet universal (Ryan, 2026-09-16 design sync)
Ryan showed a real example (in the Projects file, work he did with **Bogdan**) of panel edge-shadows that are **scroll-state-aware**, not static: a panel shows no top/bottom shadow at rest, gains a shadow at whichever edge currently has hidden overflowing content once you scroll, and loses it again once that edge is fully visible (top and bottom shadows can appear independently depending on scroll position) — Ryan's framing: "like a magic surface... it snaps to the content," or think of it as a curved surface with content rolling underneath. This is explicitly a **dynamic/implementation-level behavior**, not something fully expressible as a static Figma style — the effect styles cataloged above are the base shadow tokens this pattern still uses, just applied conditionally at the scroll edges rather than as a fixed drop-shadow on the whole panel.

**Contrast case flagged live**: a different panel (unrelated to this pattern) had a shadow sitting in a fixed position that didn't match actual scroll state — Ryan called this "physically confusing" since it implies overflow that isn't there. **Guidance for any panel that can't yet get the dynamic treatment: prefer no shadow at all over a static shadow in the wrong place** — a wrong-but-present shadow reads as a bug, an absent one just reads as flat.

**Broader shadow-vs-border philosophy shift, same conversation:** the team has been moving away from single-pixel border strokes toward leaning on shadows for depth — light shadow as a card's resting state, escalating to medium/large on hover — a shift enabled by Chakra v3's shadow revamp (v2's shadows were "crude and janky," per Ryan). This was being formalized with the **front-end guild** before that group disbanded, so **application is currently inconsistent across the live product** — don't assume every card/panel already follows this; check per-surface. Asya has also asked before whether **input fields** specifically should get a subtle depth treatment (a small/extra-small shadow) instead of a plain border stroke, to read as more interactive — floated again this session, not yet standardized.

**Adjacent, more speculative direction (not decided, explicitly "open discussion"):** Ryan and Dominic have discussed adding a bit more visual depth/skeuomorphism generally, tying into the product's "always looking down at the map like a satellite" framing — but both cautioned against overdoing it; Asya has pushed back on excess depth before. Treat as a background consideration for future shadow/elevation work, not a mandate.

## Dynamic shadow pattern now written down, 2026-10-02
Ryan's new "Patterns" Confluence doc (page `2460942337`) codifies the overflow-reveal behavior above as the official rule for panel headers/footers: show an edge shadow only when content actually overflows, "Projects is the reference build." Full cross-reference in [[reference_design_patterns]].

## Elevation page now read (page `2459598852`, first draft for feedback, published 2026-09-23, updated 2026-10-22)
Formalizes and extends everything above into a real spec:
- **Guiding idea, stated explicitly**: "subtle depth, not heavy skeuomorphism" — ties to the top-down/satellite framing noted below, but lands on restraint as the actual rule. Depth should signal interactivity, never be purely decorative.
- **Cards**: prefer a light resting shadow over a 1px border alone (legacy-border instances still expected from the v2→v3 migration); keep the 1px border only where it helps on a busy/similar-toned surface, and prefer white cards on gray backgrounds instead of stacking border+shadow (reads "fuzzy"); escalate shadow medium→large on hover to signal interactivity; disabled cards use reduced opacity, not a different shadow.
- **Inputs**: don't use a border just to visually group things — a border or shadow should mean "you can act on this"; group instead with spacing, a section header, or a filled background. (Open question on the page: whether an `xs` shadow should mark inputs as interactive — a few mocks do this, not yet standardized — ties to Asya's same open question logged above.)
- **Scroll edges**: show an edge shadow only when content actually overflows; if that can't be built dynamically, leave the shadow off entirely rather than showing it always — matches the "wrong-but-present shadow reads as a bug" guidance already captured above.
- **Shadow level table**: `xs` inputs/resting cards needing a hint of separation, `sm` resting cards + dropdown/select menus + tooltips, `md` hovered cards/popovers/menus/toasts, `lg` dialogs/drawers, `xl`/`2xl` rare — large floating surfaces over the map, `inner` pressed/active states (being tried, not adopted).
- **Light vs. Dark mode shadows differ structurally, not just in color**: light pairs a soft drop shadow with a thin edge line; dark uses a stronger drop shadow plus a faint light inner edge, because a dark shadow alone disappears on a dark surface.
- **Do/don't**: always use the effect styles, never hand-build a shadow; match the style set to the mode you're designing in; don't stack a heavy shadow and a border on the same card; don't use `.Retired/base` (Chakra v2 leftover).
- **Open questions on the page itself**: inner-shadow-for-pressed-state adoption, input `xs` shadow adoption, whether both `inner` and `inset` are needed per mode.

## All-caps text — Ryan's standing "crusade" against it (2026-09-16, reaffirmed)
Ryan continues to actively want all-caps text styling removed from the product wherever found (echoes the existing DEPRECATED-all-caps-button-label guidance already tracked in [[reference_design_system_migration_status]] — this is the same push, restated live). Jackson is already squashing these as he builds new components. Treat any new all-caps text as something to flag/fix by default rather than something to preserve for consistency with older screens.
