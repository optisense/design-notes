---
name: project-thermal-provider-designs
description: "Constellr/SatView (thermal) provider designs reviewed at 2026-09-15 CX/Design Sync — day/night terminology issue, acquisition-angle request for optical, archive-holdback scoping, capture-opportunity timing"
metadata: 
  node_type: memory
  type: project
  originSessionId: 80ef15e8-93b1-45e6-89b6-ce57c0adeae7
  modified: 2026-09-15T21:44:02.346Z
---

Reviewed 2026-09-15 in the CX/Design Sync (same attendee list as [[project_samples_page_redesign]]). Jackson walked Figma designs for **Constellr** and **SatView** (both thermal providers) — new 4-square radio-card layout (no thumbnails, mirroring the SAR flow since each provider currently has only 1-2 resolutions, not enough to justify resolution-bucket categories). Thermal is furthest along of the new providers — **already in a testing state on dev**, expected to ship to production before the cart/UI polish shown in the same meeting.

**Day/Night terminology flagged as unclear (Claire, Evelyn):** the Capture Attempts section has an optional Day/Night/Anytime segmented control, but:
- "Night" is ambiguous — could mean a fixed clock time or "whenever it's dark at that latitude," which varies a lot depending on the satellite's orbit/region.
- Day vs. Night aren't just filters — they can yield **different deliverables** (night-only thermal vs. day thermal+RGB composite for Constellr specifically).
- No time-picker exists in the PRD, just the broad day/night category. Action: Jackson to add descriptive copy (had a draft version with helper text) and get Alicia/Mikkel to sign off on final verbiage. PRD links for both Constellr and SatView were shared live in the meeting for reference.

**Acquisition angle slider (0-30°) request extended to optical:** thermal designs include a max-acquisition-angle slider (discrete stops, shown as continuous drag — same slider-affordance issue as [[project_samples_page_redesign]]). Ryan/Tyler explicitly requested this be added to **optical too**, not just thermal — Tyler specifically because he's been doing this manually for a customer. Not yet scoped/committed, just a strong ask.

**Archive holdback / withholding (30 days / 1yr / forever):** currently only in the **Constellr** PRD, not SatView's. Group agreed this should extend to all providers that support it, especially valuable for Gov customers as a likely first point of entry to paid features. No timeline/owner yet.

**"Select Capture Opportunity" (pick a specific pass):** SatView-specific in these designs; confirmed (per Mike, in a separate channel) this is **not in v1**, coming later — the design is deliberately getting ahead of it.

**Cart/advanced-options polish shown (general, not thermal-specific):** cleaner item cards, resolution/metadata reformatting for readability. Add-on upsell (e.g. sharpening, archive holdback) is being explored in **two places at once** — inside Advanced Options and as a post-add-to-cart upsell — Jackson believes both will ship but needs to confirm this isn't an either/or A/B test.

**Also raised, no action yet:** provider category-naming inconsistency (see [[project_samples_page_redesign]] for the same issue raised in the Samples-page context) — e.g. "multispectral" filter wrongly excludes Vantor.

## Day/Night Capture toggle built for real — 2026-09-15
Reviewed the live Thermal tab directly (`app.skyfi.com/tasking`, Constellr provider) rather than guessing: confirmed the Day/Night control is a single-select, nullable segmented toggle (not a checkbox pair) — clicking one segment deselects the other, both can also be unselected (default/"Any" state). Selected segment gets a white raised look (real subtle shadow), unselected is flat on a light-gray track. A "Reset" link sits right-aligned just below the track, dimmed when nothing is selected and darker once a selection is made.

No segmented-control component exists anywhere in Constellation (same gap already known from the Time Zone Display work) — built a new real component set **`Time/Day-Night Capture Toggle`** (`166:569`, ❖ Staging Constellation Explorations, Tasking page) with `None`/`Day`/`Night` variants, following the same build technique as `Time/Timezone Selector`: real semantic tokens throughout (`background/bg subtle` track, `background/bg panel` + the real `Shadows/Shadow (Light Mode)/xs (Chakra)` effect style for the selected segment, `text/fg`/`text/fg muted`/`text/fg subtle` for label/reset states), real `Icon/Lucide/sun` and `Icon/Lucide/moon-star`.

Since the generic `Capture Attempts` master ([[project_design_system_audit]]) is shared with Optical and SAR — neither of which shows this control — the toggle was **not** added to that shared master. Instead cloned it into a new **`Capture Attempts (Thermal)`** symbol with the toggle inserted in its verified live position (after the timezone-helper box, before the "Select Capture Opportunity" button). Same pattern as the `Advanced Options (SAR)` split done for the SAR tab — this project now has a real precedent of per-provider-family clones of shared Tasking sections rather than overloading one master with conditional content.

**Not addressed by this build**: the day/night terminology ambiguity flagged in the CX/Design Sync (what "night" means by latitude/timezone, and that day vs. night can yield different deliverables) is a copy/wording decision, not a visual one — still open for Alicia/Mikkel sign-off.

**Round 2 fix, same day**: Jackson caught that the toggle didn't line up with the date-fields/timezone card above it. Root cause: the `Track` and `Reset Row` inside the component were built with a hardcoded 362px width instead of filling their container — fixed at the master level (all 3 variants set to `FILL`) so it now properly matches whatever width it's dropped into. Separately, placing the instance inside `Capture Attempts (Thermal)` needed a wrapping frame (not direct `x=16` on the instance) — see [[feedback_figma_autolayout_child_positioning]] for why.

## Advanced Options (Thermal): Maximum Acquisition Angle built — 2026-09-15
Closes the "acquisition angle slider" ask flagged above (Ryan/Tyler also want this for Optical — not done here, thermal-only for now). Checked the live Thermal Advanced Options panel directly, then found a **real prior-art reference already built** by [[project_thermal_provider_designs|someone]] in the separate "🟢 Provider Integration (Tasking revamp Phase 1)" file (`VE6dY211gKoGMwAK01K5Yy`, node `806:1200`) — Jackson pointed to it before any building started. Matched its exact structure rather than reinventing: plain title+info header (no step number in that reference, but this build adds one since Thermal's Advanced Options is step "4" like SAR's), then a bare real **`Forms/Slider`** instance (`Type=Single Value`, component key `bac4d293b1e253fc760a807203f4f463778e6b16` — the same slider primitive used inside `Forms/Slider Input`, but used bare/unwrapped here since the live app's title row has no boxed-input styling), then a plain tick row (0°/15°/30°, real text nodes, no dedicated tick component).

Built **`Advanced Options (Thermal)`** (`171:578`, ❖ Staging Constellation Explorations, Tasking page) — same numbered-chevron-header pattern as `Advanced Options (SAR)`, containing the real `Cloud Slider` (Max Cloud Coverage, `Has Hint Text` toggled off to remove the default placeholder line) plus the new Maximum Acquisition Angle section.

**Color mismatch found and fixed**: the bare `Forms/Slider`'s fill token (`theme/brand/button`) resolves **black** by default — doesn't match the live app's orange track for this control. The real `Cloud Slider` component (used right above it in the same panel) is bound to a different, already-vivid token, **`theme/brand/attention button`** — rebound the Acquisition Angle slider's `Control` fill to that same token so the two sibling sliders read consistently, matching live.

**Known limitation, not solved**: couldn't get the slider handle to sit at the correct position (30°/30° = full track) — resizing the `Control` frame (the sub-element whose width encodes the handle position) is silently ignored when done on an instance, even with the correct sizing-mode-before-resize ordering already established elsewhere in this project. See [[feedback_figma_slider_control_resize]] for the specific gotcha. Same class of gap already flagged for the SAR sliders (Number of Looks, Grazing Angle) — cosmetic only, the real component and tokens are correct.

Related: [[project_blacksky_provider_integration]], [[project_samples_page_redesign]], [[project_design_system_audit]], [[feedback_figma_slider_control_resize]]
