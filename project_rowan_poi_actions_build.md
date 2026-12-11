---
name: project-rowan-poi-actions-build
description: "Point-of-decision Rowan AI actions built beyond the home screen (AOI-anchored prompt, tasking-form suggestions, cart bundling) on real design-system components; open Power-Ups/cart conflict unresolved"
metadata: 
  node_type: memory
  type: project
  originSessionId: 5027bea0-1a6d-41f0-a906-4d5b47a26623
  modified: 2026-10-07T21:24:56.621Z
---

Started 2026-09-08, continuing [[project-rowan-home-integration]]'s inline-actions direction (keep Rowan's full-screen chat as-is, build separate point-of-decision AI actions elsewhere) out from the home screen into AOI drawing, tasking, and cart. All new work lives in "Rowan in Commercial" (fileKey `iMCMHXCIhInH1D1DEb0bYu`), page "Explorations and Studies" (`151:24652`).

## Real source files discovered this session (resolves an open question from [[project-rowan-home-integration]])
- **Tasking**: "Tasking Revamp" (fileKey `bBUEu096HKrihoFFhLKBl3`), page `0:1`, section "Main Flows" (`144:3264`) — the real, current, in-progress tasking-form redesign, verified built from live components. Real field order: Search → Current area/Custom Size → **Sensor** (Optical/SAR/Stereo/Thermal) → **Time Range** → **Fulfillment** (resolution slider) → Select Pass Opportunities (accordion) → **Specific Provider** ("Advanced," collapsed accordion — the generic bucket a PM named Yordan wants to move away from, see [[project-blacksky-provider-integration]]) → Advanced sliders → Delivery Preferences → price/Add to Cart. Base frame used for cloning: `1139:24115` ("Default").
- **Cart**: real page lives in the ❖ Constellation Library (fileKey `Wp2S9zsRL4Xkc6l0G4oqjd`), node `2095:1428` (".WIP Cart page frame") — built from real `App/Side Nav`, `Cart/Item`, `Cart/Sidebar` instances. Real confirmation-modal reference (exact copy/layout, though itself hand-drawn/unpublished) at node `2812:897` in the same library file. Real supporting components: `Overlays/Dialog`, `Icon/Status/Order Confirmed`, `Cart/Add to Cart Footer`.
- Archive/Analytics screens' real source file(s) still unidentified — same open question as before, just narrowed to those two areas now.

## What's built (all in `iMCMHXCIhInH1D1DEb0bYu` / `151:24652`)
**Section `1201:16781` "AI-Anchored AOI Prompt — Iterations"** — 3 iterations of a Figma-style AI icon anchored to a drawn AOI (persistent badge, summoned floating input, integrated into AOI controls) at `1201:16250` / `1201:16427` / `1201:16604`. Built on the file's pre-existing (hand-drawn, not real-component) AOI/map sandbox chrome — see [[project_design_system_audit]] for that finding. Real gaps confirmed: no compact/anchored Rowan input component exists (`Rowan/Immersive Input` is full-width chat-only), no horizontal AOI-toolbar component in the library.

**Section `1261:16339` "Rowan Inline Suggestions — Tasking & Ordering"**:
- `1207:16295` "Cloud-Forecast Suggestion" and `1212:16306` "Contextual Provider Options (BlackSky)" — rebuilt on real Tasking Revamp components (cloned `1139:24115`). Cloud-forecast suggestion anchors right after the real Time Range section. BlackSky iteration adds a new "BlackSky Capture Mode" card (Day/Night/Night+SWIR, real Radio Card component styling — BlackSky doesn't exist as a real provider in the source file yet, this is new) placed contextually near Time Range, with the original generic "Specific Provider" accordion left untouched further down so it reads as a **before/after comparison**, not a silent replacement — makes a concrete artifact for Yordan's contextual-placement debate.
- `1287:16871` "Order Confirmation Modal • Rowan Bundle Nudge" and `1277:17319` "My Cart • Rowan Bundle Suggestions" — rebuilt on real Cart components (`Overlays/Dialog`, `Cart/Item`, `Cart/Sidebar`, `Icon/Status/Order Confirmed`). Both show a "Rowan found N ways to get more from this order" block (Add Change Detection +$45, Standard resolution −$99).
- 3 card-style variants explored for the bundle-suggestion rows (`1307:14661` outlined row, `1311:14673` elevated card, `1311:14692` compact pill), all using the real `Gradients/Rowan Gold Gradient` token as an actual gradient stroke + `Icon/Lucide/sparkle`. **Jackson picked Variant 1 (Outlined Row)** — wired into both `1287:16871` and `1277:17319` in place of the earlier plain-text rows.

## OPEN DECISION — not yet resolved
Tasking Revamp's "Cart Explorations" section (`203:4742`) already has a **real, designed, non-AI merchandising upsell** doing almost exactly what the Rowan bundle cards do: **"Power-Ups"** (in the confirmation modal — Resolution Upgrade +$50, Commercial Media License +$200, Make This Recurring) and **"Enhance Your Purchase"** (same items, on the Cart page per-item and in the sidebar, plus "Go Pro $20/mo"). Plain checkbox/toggle rows, no AI framing, no gold stroke. This directly overlaps the Rowan bundle-suggestion work already built and wired in above. Three options on the table, **none chosen yet**:
1. **Merge** — same checkbox/toggle mechanism as Power-Ups, Rowan gold-stroke styling layered on top, framed as "Rowan recommends."
2. **Keep separate** — Power-Ups stays static/generic; Rowan block stays a distinct, personalized/dynamic second block.
3. **Replace** — Rowan version takes over, Power-Ups goes away.

**How to apply:** don't build further cart-upsell work until this is decided — the current wired-in Variant 1 cards may need to move, merge, or be reframed depending on the answer.

## Real user-harm evidence surfaced, 2026-10-07 Design Sync — confirms this is a live, ticketed problem
See [[project_rowan_resources_skills]] for the fuller write-up ("Location Grounding" proposal: a dedicated button to explicitly ground Rowan to a point/AOI, Mapbox thumbnails, defaults to recent search history). The key new fact: **real support tickets now confirm** the exact anchor-ambiguity failure this section exists to track — a user draws an AOI on screen, asks Rowan for imagery of that area in text, and Rowan silently draws its *own* AOI that doesn't overlap the one already on screen, causing misdelivered orders. Same incident Ryan separately cited in [[project_ryan_jackson_20261006]] as the rationale for pushing structured/prominent Rowan-action UI generally. Not yet reconciled with the Resources plus-menu structure (two competing "tell Rowan where you mean" surfaces) — flagged, not resolved. Nasko hasn't adopted the location-button idea yet.

## Gotchas learned this session
- Cross-file component import (`importComponentByKeyAsync`) fails for components that aren't published — this hit both the whole "My Cart" page wrapper (`2095:1428`, unpublished even though its children `Cart/Item`/`Cart/Sidebar` are published) and several Tasking Revamp components (`Tasking/Fixed Header`, `Sensor Block`, `Collapsed Panel`). Workaround: manually rebuild just those specific pieces from their visible structure, and flag them explicitly as approximations rather than passing them off as real instances.
- See [[project_design_system_audit]] and [[reference_design_system_rowan_feature]] for the broader set of design-system gaps/findings surfaced while doing this work (they're catalogued there, not duplicated here).
