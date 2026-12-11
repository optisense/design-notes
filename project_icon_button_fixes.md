---
name: project-icon-button-fixes
description: "2026-10-27: fixed Ryan's 4 blocker findings on the Staging ❖ Icon Button component set (stroke scaling, invisible disabled icon, md/Button size mismatch, centering) — items 5-7 still open"
metadata:
  node_type: memory
  type: project
  originSessionId: ff1b1f76-a33a-4a62-bbe9-19ad90390e65
  modified: 2026-10-27T13:46:40.932Z
---

Ryan left a 7-point comment thread on the `Icon Button` component set in the Staging file (`DeV14owQKvNZY4rz0tRkCo`, node `266:47`, Cards/Buttons page), flagging items 1-4 as blockers. Fixed all 4, confirmed by inspecting real component data (not guessing from the screenshot) — same evidence-first approach as [[project_design_system_audit]] and [[feedback_ground_in_real_evidence]].

## What was found and fixed (all 144 variants)
1. **Icon stroke scaling** — confirmed the same bug as [[reference_design_system_icons]]'s documented stroke-scaling issue: md icon vector (15×16.67px) and sm (12×13.33px) both had `strokeWeight: 2`, un-scaled. Fixed by computing `2 × (max(vector.width, vector.height) / 24)` per vector: md → 1.389px, sm → 1.111px.
2. **Bottom-row icon invisible** — root cause: `Theme=Gray, Variant=Solid, State=Disabled` had its background fill AND icon stroke bound to the exact same gray value (`{0.847,0.847,0.847}`), so the icon disappeared into the background. This was universal to the "disabled = recolor each layer" approach, not Gray-specific.
3. **Disabled state should use transparency, not recoloring** — Ryan's suggestion, applied structurally: for all 36 Disabled variants, copied the matching Default variant's fill/icon colors onto Disabled, then set the whole component's opacity to 0.5 (matches the existing `opacity-50` disabled convention already seen live in the Pass Opportunity Settings panel). This makes the Gray/Solid collision structurally impossible going forward, not just patched for that one case.
4. **Icon Button `Size=md` (36px) didn't match `Buttons/Button` `Size=md` (40px, confirmed in Constellation node `9:1548`)** — resized all 72 `Size=md` variants to 40×40; `sm` already matched Button's 32px, left alone.
5. **Centering robustness** — per Ryan's follow-up ("shouldn't resize, but for robustness keep the icon centered... adjust to centered autolayout"), converted every component from manual/absolute icon positioning to real centered auto-layout (`HORIZONTAL`, `CENTER`/`CENTER`, child `layoutPositioning='AUTO'`) so future resizes keep the icon centered automatically.

## Left open (not blockers per Ryan's own list)
- **#5 Link vs Ghost**: Ryan assumed they render the same for an icon-only button (no text to underline) and suggested dropping Link. Checked the real data — they currently do NOT render the same: Ghost's icon is a muted secondary gray (`{0.247,0.247,0.275}`), Link's is near-black (`{0.035,0.035,0.043}`). If Link gets dropped, which color survives is an open call for Ryan, not something to silently resolve.
- **#6 Hardcoded hex**: found exactly 8, all on `Theme=Primary, Variant=Solid` — Active state fill (~`#262626`) and Disabled state fill (~`#999999`), across both shapes × both sizes. Disabled's hardcoded value is now moot (Disabled mirrors Default's bound color per the fix above), but Active's raw hex is still unbound — not fixed, since it wasn't in Ryan's blocker list.
- **#7 Primitive vs semantic tokens**: not audited — would need a per-bound-variable collection check (primitive collection vs semantic collection) that wasn't done here.

## Follow-up fixes, same session (5 & 6 resolved, regression caught and fixed)
- **#5**: checked the real `Buttons/Button` component — Ghost and Link use the identical `text/fg` color there, Link only adds underline. Icon Button's Ghost was wrongly bound to a muted secondary gray instead. Fixed Ghost's icon color to `text/fg` (Default/Hover/Active, then re-synced Disabled to match), then deleted all 16 Link variants since they're now redundant for an icon-only button.
- **#6**: the hardcoded Active-state hex (~`#262626`) was close but not equal to the real semantic token `theme/brand/button active` (`#2E2E2E`). Rebound all 4 Active variants to the real token.
- **#7**: flagged back to Ryan rather than resolved — no `theme/gray/button*` semantic family exists yet to bind the 6 raw `colors/gray/*` primitives onto.
- **Regression caught**: the earlier centered-auto-layout conversion (see "Centering robustness" above) silently collapsed every `sm` variant's width from 32px down to 16-18px — Jackson spotted it visually as "16x32" buttons. Root cause and fix detail in [[feedback_figma_layoutmode_conversion_collapse]]. Fixed by explicitly resizing all 64 `sm` variants back to 32×32; full-set scan confirmed zero remaining size anomalies.

How to apply: if Ryan comes back with a decision on #7, treat this as the next incremental pass on the same component set, not a new audit from scratch — the fill/stroke binding data above is already current as of this fix. Before touching this component set again, re-verify sizes directly (top-level component width/height, not just children) given the regression history above.
