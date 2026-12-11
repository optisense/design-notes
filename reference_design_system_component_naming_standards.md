---
name: reference-design-system-component-naming-standards
description: "Constellation's ratified (rev 3, 2026-10-22) component/icon/variable/style naming rules — the authoritative naming scheme going forward for all design-system work"
metadata: 
  node_type: memory
  type: reference
  originSessionId: a5249761-853d-4721-bff3-8c8f407db832
  modified: 2026-10-23T14:38:28.774Z
---

Confluence "Component Naming Standards" (PD space, page `2489909274`, https://optisense.atlassian.net/wiki/spaces/PD/pages/2489909274/Component+Naming+Standards), authored by Ryan Arnaudin, **status: Ratified** (rev 3, amended 2026-10-22). Applies to components, icons, variables, styles, and pages in both ❖ Constellation Library and ❖ [Staging] Constellation Explorations. Chakra taxonomy pinned to v3.36.1.

**Why it exists, stated directly on the page**: names matter twice now — designers find things by them, and Figma's AI tooling reads them too (asset panel, instance swap, Dev Mode, every AI tool against the library). A predictable name is documentation that can't go stale. See [[reference-skyfi-design-system]] for the broader "How AI tools read Constellation" context this ties into.

## Component naming structure
- `Category/Component` or `Namespace/Category/Component` — one idea per path segment.
- File by **what it is**, not by the feature that first needed it (Segmented Control is a Chakra Forms component → `Forms/Segmented Control`, even though Tasking used it first).
- Parts live under their parent: `Overlays/Dialog/Header`, `Data Display/Tag/Close Button`.
- Subcomponents used only inside one other component get a leading `.` to stay unpublished.

**"Where does it go" decision order (first yes wins)**:
1. Would it exist in any Chakra-based product? → a Chakra group verbatim from the Chakra v3 docs (`Buttons`, `Forms`, `Collections`, `Overlays`, `Disclosure`, `Feedback`, `Data Display`, `Date and Time`). Don't hand-edit Chakra group names; re-check at major Chakra version bumps. Skip Chakra's code-only groups (`Layout`, `Typography`, `Internationalization`, `Utilities`, `Concepts`) — no Figma counterpart.
2. Custom component used by more than one product area? → its own top-level group (`Filters/`).
3. SkyFi-only? → a domain namespace: `AOI`, `Archive`, `Cart`, `Orders`, `Map`, `Mobile`, `Tasking`, `Rowan`, `Partner Brands`, `Logo`, `App` (web app chrome).
4. Specific to one SIP deployment? → `SIP/<Code Name>/`.
5. An icon? → `Icon/` (see below).
6. None of the above → nearest function group, reasoning in the description; propose a new group in #design-internal if genuinely needed. **A naming gap is often a misfiled component, not a missing category** — check what the component actually is before proposing a new group.

Two deliberate deviations from Chakra: `Icon/` stays top-level (≈1,600 icons would swamp Data Display), `Filters/` is top-level since shared filters belong to no single domain. `Date and Time/` deliberately also holds display-only pieces like `Date and Time/Timezone Badge` that Chakra would file under Data Display — kept together so designers find them in one place.

## SIP naming (ties to [[project_socom_sip_debranding]], [[project_blacksky_provider_integration]], [[project_peishui_rowan_i18n]])
- SIP = Sovereign Intelligence Platform, a government/sovereign-customer deployment — "like a White Label, but sovereign."
- Assets: `SIP/<Code Name>/<Asset>`. Tokens: `sip/<code name> <role>` (e.g. `sip/patrios primary`).
- **Code name only, everywhere, no exceptions** — never the sovereign entity/country/agency or an abbreviation of one, in any component, variable, collection/mode, style, description, variant value, layer name, page, file, publish note, Confluence page, or Slack message. The library and wiki are shared more widely than any single deal.
- **Current real code names: Black Bear and Patrios.** A new SIP picks its code name before the first asset/token exists, added to this list immediately.
- A design-concept name (e.g. "Six Principals") is fine to use since it doesn't identify the customer.
- **SIP ≠ Partner Brands.** `Partner Brands/` is for credited partners shown in-product (imagery providers ICEYE/Planet/SIIS/Vantor/SatVu/BlackSky, project partners like TacSRT) — a SIP is a customer deployment, not a partner.

## Filters
- `Filters/Subject`, never repeat the word "Filter" (`Filters/Provider` not `Filters/Provider Filter`) — search works on the full path anyway.
- Shared filter parts (headers, select-all rows) live with the filters.
- Single-domain filters: `Namespace/Filter, Subject` (e.g. `Archive/Filter, Cloud Cover`).
- Mobile filters: `Mobile/Archive/Filter, Subject` — namespace first.

## Word-level rules
- Title Case every word, no stray lowercase or extra spaces.
- Use Chakra's exact component name when one exists (`Dialog` not `Modal`, `Textarea` not `Text Area`, `Steps` not `Stepper`).
- No framework names (`Chakra Button` → `Buttons/Button`).
- No parentheses — move the distinction into a variant property or the name, synonyms go in the description instead (`Resolution Filter (checkbox)` → `Filters/Resolution`).
- **No status words in names**: `WIP`, `DUPLICATE`, `IMPORTED`, `SANDBOX`, `LEGACY`, `NOTUSED`, `(Avoid)`, or ALL CAPS markers — status belongs only to the lifecycle prefixes below.
- One term per concept everywhere: component name, slot names, and visible UI labels all match. If the header reads "Advanced Optical Filters," don't call the component "Advanced Options."

## Variant properties
- Never `Property 1` — name for what it controls, usually `State`.
- Keep one value order everywhere: `Collapsed | Expanded`, `Default | Hover | Disabled`.
- Keep booleans separate from states (a checkbox card gets a checked on/off boolean *plus* `State=Default|Hover|Disabled`, not `Selected=False|True|Hover`).
- Variant values name a state/option, never a version history (not `Updated with Slots`).

## Descriptions
- Every published component gets a description: what it is, then when to use it.
- Synonyms go in the description (search/AI reads them there).
- Describe the component, not its history — no build dates, requester names, review status, implementation notes.
- Deprecated components: `"Deprecated YYYY-MM-DD: use X instead. Do not use for new work."`

## Status prefixes — the only markers allowed in a name
| Prefix | Meaning |
| --- | --- |
| `.` | In progress / private subcomponent, unpublished |
| `Deprecated/` | Still works, don't use in new work |
| `.Retired/` | Removed from the library |

Matches the 3-stage lifecycle already tracked in [[feedback_constellation_publish_workflow]] and [[reference-design-system-migration-status]] — this page is now the ratified, canonical source for it.

## Icons
- `Icon/Set/name`. Sets: `Lucide`, `Lucide-style Custom`, `Custom`, `Status`, `Alert`, `Brand` — **`Status`, `Alert`, `Brand` are newly-named-as-sets here**, worth cross-checking against [[reference-design-system-icons]]'s "Custom Icons (Deprecate When Possible Then Delete)" section next time that file's touched.
- New custom icons go in `Lucide-style Custom`, drawn in Lucide's style; `Custom` holds pre-Lucide icons, being phased out (a few, like filled styles, are still preferred in places).
- Lucide icons keep upstream names verbatim, lowercase. Everything else Title Case.
- No loose icons at page root, no one-offs outside a set. Synonyms go in the description, not parentheses in the name.

## Variables
- Lowercase `group/name` paths mirroring Chakra v3 semantic tokens, no parentheses.
- Fractions use a comma, not a period (Figma disallows periods in variable names): `spacing/4,5` = 4.5.
- **Neon pink `#FF00FF` marks an intentionally-undefined mode value — never ship it.**
- `(custom)` suffix still in use for now — marks a Constellation token with no Chakra equivalent; will move to the description once tokens align with code.
- Brand ramps are being renamed to drop parentheticals (`brand primary (consumer prod)` → `brand/primary`, `brand gray (consumer prod, cool)` → `brand/gray-cool`) — **pending a code-reference check before the rename actually runs**, not done yet.
- Deprecated tokens use the same `Deprecated/` prefix + description format as components.

## Styles
- **Text styles**: today's groups are the web-app set at top level (`Weight/Size`, e.g. `Semibold/Small`), plus `Mobile/` and `Rowan/` — no further renames until the type ramp consolidates. The future consolidated ramp will use `Heading/`, `Body/`, `Label/`, no parentheses.
- **Deprecated text styles** keep a `(Deprecated)` suffix (e.g. `Deprecated/Chakra/Regular/Small (Deprecated)`) — a deliberate exception to the no-parentheses rule, so status still shows even if a picker truncates the path.
- **Effect styles**: `Light Mode Shadows/<size>` / `Dark Mode Shadows/<size>`; retired ones use `.Retired/<name>`.
- **Fill styles**: `Partner Brands/Brand/Color Name`, `Gradients/Group/Name`.

## Pages
- Library pages are component pages by category, plus dedicated `Icons`, `Filters`, `Deprecated`, `Retired (Unpublished)` pages.
- Project files typically use a local `❖ Components` page.

## Before/after examples straight from the doc (useful as quick self-checks)
`Archive Images/Results List Items/Archive Images/List Footer` → `Archive/Results/List Footer` · `Buttons/Button close` → `Buttons/Close Button` · `Chakra Modal` → `Overlays/Dialog` · `Atoms/Stepper/*` → `Disclosure/Steps` (planned) · `Provider Filter` → `Filters/Provider` · `Filters/Mobile Archive Images/ Resolution` → `Mobile/Archive/Filter, Resolution` · `Wrapper/Date and Time Pickers` → `Date and Time/Picker` · `Time/Time Badge` → `Date and Time/Timezone Badge` · `Black Bear (6 Principals)` → `SIP/Black Bear/Six Principals Emblem`.

**How to apply**: treat this page as the real checklist before naming or renaming anything in Constellation or Staging going forward — including [[project_table_primitive_build]]'s unpublished `❖ Table` components (check they land under a Chakra group like `Collections/` or `Data Display/`, not an invented one) and any audit work in [[project_design_system_audit]].
