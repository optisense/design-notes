---
name: project-provider-radio-card-strategy
description: "Tasking/Provider Radio Card (Staging 2394:12200) vs Forms/Radio Card: current 32-variant state, colors decisions, code refs, open Qs and talking points for Jackson's 12/14 chat with Ryan, graduation steps"
metadata:
  node_type: memory
  type: project
  originSessionId: 6872faef-a3fe-4411-b5d5-56aeb814f69a
  modified: 2026-12-14T18:42:37.298Z
---

Ryan's 12/11 Figma comment on the point-based tasking file: the Provider card is "essentially another version of" Constellation `Forms/Radio Card` (node 64:830). Jackson's 12/14 view: it should share Radio Card's elements, colors and variants. Related: [[project_point_based_tasking]], [[project_screen_archive_completion_priorities]]. Jackson is discussing this with Ryan on 12/14.

## Where the Provider card is now (Staging file `DeV14owQKvNZY4rz0tRkCo`, Tasking page, set `2394:12200`, unpublished)
32 variants: `Selected` False|True x `Style` Button Left SkyFi|Button Left Legacy x `State` Default|Hover x Area Warning Off|On x Likelihood Warning Off|On. All 414x67. Selected capitalized True/False to match `Forms/Radio Card`. Warnings stay variants (they only change text color, a boolean can't drive error vs warning color).
- **Style=Button Left SkyFi (top 4 rows), colors copied from Constellation `Tasking/Sensor Selector` (3178:45220, which nests Radio Card Button Left SkyFi):** unselected default 1px `border/border` (228), no fill; selected default 2px `border/border inverted` (39,39,42) + `background/bg panel`; hover = 1px (2px when selected) `colors/brand primary (consumer prod)/500` (116 grey, the code's `brand.500`), matching what prod does today (selected hover also goes grey, Jackson chose to leave it matching prod). Stroke OUTSIDE aligned. Radio dot = same `Forms/Radio Control` as Sensor Selector (md, SkyFi Back).
- **Style=Button Left Legacy (bottom 4 rows), mirrors Radio Card Legacy/Hover:** selected = fill `theme/brand/bg selected` (255,247,237) + 1px `theme/brand/border highlight` (251,211,141); unselected hover = 1px border highlight; unselected default = same 1px `border/border`. Selected/hover are 1px here vs 2px in SkyFi, so the stroke "steps down"; open Q whether Legacy selected should be 2px.
- Shell padding/gap (4/8, gap 12) bound to `spacing/1,2,3`; description trimmed to 165 chars (1-2 sentences + synonyms per Ryan); audit clean (nested Radio Control + Lucide info/scan all remote, 0 raw fills/strokes/text/radii); no name collision on Constellation's Tasking page.
- Gotchas hit: `clone()` of a variant lands on the page, not in the set (appendChild it in); a paint bound with a placeholder base color reads back wrong rgb, so set the real base rgb before `setBoundVariableForPaint`; stale set screenshots hid a border, re-render the single node to verify.
- Not changed: layout. The live/Figma Sensor Selector cards are single-line (radio, label, info icon) with 13/12 padding and 47px height; the Provider card keeps its 3-row layout with 4/8 padding.

## Facts about Constellation `Forms/Radio Card`
Props: Show thumbnail, Show tooltip, `Selected` True|False, `Style` Chakra|Button Left SkyFi|Button Left Legacy|Button Left Hover (hover and legacy baked into Style, off-standard). No grey hover exists. Default stroke is `border/border` 228 but live sensor cards render 191 (`theme/brand/brand emphasized`), so Constellation and prod already disagree. Sibling radio components: `Forms/Radio`, `Forms/Radio Control` (no hover states), `Cart/Payments Radio Card` (State Selected|Unselected|Disabled), `Forms/Checkbox Card`. Constellation `Tasking/Resolution` uses 5 Radio Card instances and `Tasking/Provider` uses 2; those are the future swap targets.

## Code and prod references
Repo `optisense/skyfi-web`, `packages/ui/theme/constellation/recipes/RadioTheme.ts`. Live styles: `sensorType` (Optical/SAR/Stereo/Thermal cards via `SensorTypeRadioGroup`: default `brand.emphasized` 191, hover `brand.500` 116, checked `colorPalette.solid` + 1px inset ring so ~2px, disabled `brand.subtle`) and `providerOption` (provider rows in `ProviderRadioGroup.tsx`: transparent border at rest, hover `brand.500`, checked `border.inverted` 1px + `bg.panel`). `card`/`horizontalCard` (brandSecondary orange hover, `#fff` border) are the older variants that Radio Card's Legacy/Hover styles mirror. Circle indicator is always `colorPalette.solid` black, never changes on hover. Measured live 12/14 on app.skyfi.com/tasking.
- The Provider card (selected 2px, resting border) now intentionally differs from live provider rows (1px selected, transparent at rest); eng would need to update `providerOption` to match.
- Correction: I once told Jackson Ryan is "retiring" the legacy Radio Card styles; no source backs that, don't repeat it.

## Talking points for Jackson + Ryan (12/14)
1. Ryan already approved (12/11): bring the Provider card over as its own component, flag a possible slotted-shell update.
2. Long-term idea: shared radio card shell with a content slot (Radio Card, Provider, Payments, Sensor as thin layouts). Touches Sensor Selector + Payments, so propose separately.
3. Radio Card update to propose: add a grey `brand.500` hover as a proper `State` instead of the orange Style=Button Left Hover; move default stroke from 228 to `theme/brand/brand emphasized` (191) to match prod; legacy orange styles' future is undecided.
4. Need a semantic hover token: only the primitive `colors/brand primary (consumer prod)/500` matches 116 (no semantic border token does).
5. Open: Show thumbnail/tooltip parity props on the Provider card (Jackson's answer was blank), Legacy selected 2px vs 1px, whether the live provider rows should be updated to the 2px/resting-border look.

## Next steps
- Graduate (Jackson does it, UI only): cut (not copy) the set in Staging, paste on Constellation Tasking page, publish with "Move to this file", accept update in Staging/consumer files; then delete `.Retired/Tasking/Provider Radio Card` in Staging (older duplicate set 2393:1692, 0 instances in Staging/Screen Archive/CO/Tasking Revamp).
- Point-based tasking file never scanned (key unknown): its instances using old `State=Default|Selected` must re-set `Selected`.
- Then the Radio Card update (heads-up in #design-internal first, it is a published component), then swap Radio Card instances in `Tasking/Resolution`.

**How to apply:** before graduating or reshaping this card, re-check what Ryan decided on 12/14 (shell+slot, Radio Card update, legacy styles) and re-verify the Staging set state; if the shared shell is chosen, the content frames and warning variants carry over while the outer shell and state model get rebuilt.

## Graduated 2026-12-21
Jackson published `Tasking/Provider Radio Card` to Constellation (Tasking page, set `5974:1116`, key `94a085ac...`, 32 variants, nested Radio Control/scan/info all native). Audit clean. Deleted in Staging: `.Retired/Tasking/Provider Radio Card` (2393:1692) and the leftover local copy `2394:12200` (publish had copied, not moved; 0 instances). Slot/shared-shell idea stays long-term and separate (reasoning from the 12/14 session: different content model, Radio Card is published so blast radius, would block point tasking).
POI file (`qNzCudZNeBbMJ3axUXaiBM`, First Pass Flow): all 16 hand-built provider rows (Area Based Provider Options/Recommended, Point Entry All/Recommended) replaced by Provider Radio Card instances (Style=SkyFi, Default state; area warning red / likelihood warning orange mapped to variants). Originals hidden and renamed "(replaced by Provider Radio Card)" where the host allowed it; the 8 rows inside the Tasking/Resolution Tiers slot were swapped in place (originals gone). Archive page rows (Uploaded AOI, Provider Fit) left alone. CO Phase 2 page has no provider-card rows (provider lists there are Data Table cells), so nothing to swap.
**Gotcha:** `children.indexOf` is unreliable for nodes inside instances (use findIndex by id); insertChild into slot frames works but errors can fire after the insert succeeds, so re-check state before retrying.

## 2026-12-21 follow-ups (same day as graduation)
- **Side strokes cut off:** card has OUTSIDE stroke (2px selected, 1px otherwise) and `clipsContent=true` on the card clipped the straight left/right edges (only corners drew). Fixed on all 16 POI instances (clip off, plus the 3 row-holder frames), and in Constellation clip content turned off on all 32 variants of `5974:1116` (UNPUBLISHED; needs #design-internal heads-up + publish note, then accept update in POI file).
- **POI copy:** "scene" -> "image" in 8 text nodes (summary sticky, cart option notes, My Orders). 2 layer names still contain "scene", left alone.
- **Screen Archive (`JEIDeLGcOeibHPtYAP1vaQ`) audit:** no scene text, no provider rows, no radio controls. Swapped 5 `Deprecated/Tasking/Advanced Options` instances on the Tasking page to `Tasking/Advanced Options` (key 6984a566..., Sensor SAR|Thermal|Optical x State). Stereo screen mapped to Optical (no Stereo variant, Jackson to confirm). Thermal expanded grew 271 -> 338px. Rebrand Sandbox, Agency Web Design and Components pages not audited; Home still hand-built (deferred 12/11). Pending library updates can't be seen via API.
