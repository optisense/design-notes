---
name: reference-design-system-components-core
description: "SkyFi Constellation Library generic UI components — buttons, inputs, overlays, navigation, data display"
metadata: 
  node_type: memory
  type: reference
  originSessionId: b9b02b36-af15-43db-9064-4987c3f17ccf
  modified: 2026-10-07T18:47:27.979Z
---

Snapshot of the ❖ Constellation Library (Figma fileKey `Wp2S9zsRL4Xkc6l0G4oqjd`) as of 2026-08-20 — this library is edited frequently, re-verify via `search_design_system` before relying on specifics for implementation. See [[reference-skyfi-design-system]] for query instructions. Deprecated/legacy items are listed for context but full replace-with guidance lives in [[reference-design-system-migration-status]].

## Buttons
- **Current:** `Button/Chakra Button` (component_set, updated 2026-07-23), `Buttons/Button close`, `Button/Accordion Button`, `Button/App Store Buttons (Google Play, App Store)`, `Atoms/AOI/Save Button`, `TagCloseButton`, `Social sign ins`
- **Legacy (rebuilt Aug 2026, componentized with icons/variants/updated font):** `Deprecated/Button/SkyFi App/LEGACY {Primary Button, Secondary Button, Tertiary Link Button, Cart Checkout}`
- **Deprecated Chakra v2 variants:** `Deprecated/Button/Chakra Button ({Destructive}, {Gray}, {RESIN}, {Inverted})`, `DEPRECATED/Chakra Menu Button`

## Form inputs
- `Input/SkyFi Input Field` (component_set) — the current general-purpose text input
- `Input/Chakra Number Input` (component_set) — "Number input stepper spinner"
- `Chakra/Chakra Select Menu` — dropdown/select
- Checkbox/Radio/Switch (component_sets): `Checkbox`, `Checkbox Control`, `Radio Option`, `Radio Control`, `Switch`
- `Color Picker` (component)

## Overlays & feedback
- **Alerts and toasts (replaced 2026-12-09):** use `Feedback/Alert` (Chakra 3: Status Info/Success/Warning/Error/Neutral x Variant Subtle/Solid), `Feedback/Toast` (Type Info/Success/Warning/Error/Loading) and `Feedback/Alert Inline` (5 statuses x Subtle/Surface/Outline/Solid). The old `Feedback/Alert` (Type/Subtype/Lines) and `Feedback/Inline Alert` now live on the Deprecated page and must not be used. See [[project_alerts_toasts_chakra3_alignment]].
- **Modals:** `Chakra Modal` (component), `Modals/Modal header`, `Modals/Modal actions`, `Modal icon` (component_set), `EULA modal (small)`, `EULA modal (Large)` — modals appear to be a decomposed system (header/actions/icon as separate reusable parts) rather than one monolithic modal component, all updated together 2026-08-17
- **Overlay backdrop:** `Scrim (Background Overlay)`
- `Overlays/Tooltip` (component_set, updated 2026-09-24) — current; supersedes `Icon/DEPRECATED Info Tooltip`. **Scope-restricted by its own component description: "a brief hint... never put an action or essential information in it."** Not the right component for a content-heavy explanatory popover with a close button — that pattern (seen live in product, e.g. the Tasking sensor-type "SAR"/"Optical" info popovers) is white/light, has a title + close X + body paragraph, and isn't captured as a reusable Figma component anywhere found so far (confirmed 2026-10-07, see [[project_individual_to_org_transition]]) — hand-build it from a real screenshot reference rather than forcing this Tooltip component to fit.
- `Notification Bell` (component_set)
- `Inline Progress Spinner` (updated 2026-08-17); `DEPRECATED Progress Bar` marked "Poorly built Chakra v2 import" — do not use
- `Feedback/Empty State` (node `911-174`) — the canonical empty-state component, confirmed current via Ryan's "Patterns" Confluence doc (page `2460942337`, 2026-10-02): don't build a one-off empty state, start from this. Pattern rules that go with it (next-action placement, sentence-case copy, shipping error states alongside empty states) are in [[reference_design_patterns]].

## Navigation
- `horizontal nav tabs` (component_set, updated 2026-07-17)
- `navigation-bar-dark` — "4 segment Next navigation bar with icon & label" (mobile-style bottom nav)
- `Mobile Nav - My Profile`, `Mobile Nav - Tasking` (component_sets, both updated 2026-08-17 — active mobile nav work)
- `Side Nav Bar Logo` — see [[reference-design-system-logos-partners]]
- Sidebar text/icon color: `text/fg sidebar (custom)` semantic token, see [[reference-design-system-colors]]

## Data display
- `basic table` (component_set)
- `Chakra Tag` (component_set) — tag/chip component; token `theme/brand/brand solid` etc. back its color roles
- `Chakra Tabs` (component_set)
- `Image Type` / `Mobile/Image Type` (component_sets)
- `Time/Time Badge`, `Time/Time Stamp with Badge` (component_sets)
- `Projects Folders` (component_set)
- `DEPRECATED Progress Bar` — see above, avoid

## Helper / annotation components
- `Helper/Sticky Note (Post It)`, `Helper/Annotation` (component_sets) — used for internal Figma documentation/annotation, not shipped product UI (worth confirming before treating as product-facing)

How to apply: prefer the "current" items above for new work; anything prefixed `Deprecated/`, `DEPRECATED`, or `LEGACY` should be treated as migration debt, not a pattern to copy — see [[reference-design-system-migration-status]] for the full naming-convention breakdown.
