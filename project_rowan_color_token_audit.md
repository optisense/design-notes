---
name: project-rowan-color-token-audit
description: "Color audit of the Rowan Cards (Project Card gray/gold, Suggestion, Message Block CTA) in Staging — 34 hardcoded hex findings categorized; open question drafted for Ryan on theme-aware vs fixed tokens for dark-only components, pending answer"
metadata: 
  node_type: memory
  type: project
  originSessionId: b809d71c-6abb-4a13-b91f-b688614724a8
  modified: 2026-10-07T22:52:28.243Z
---

Ryan flagged hardcoded hex values on the Rowan Cards section ([[project_rowan_gold_components]], Staging file `DeV14owQKvNZY4rz0tRkCo`, node `826:10067`) on 2026-10-07, asking for a full color audit since "we will need these to be proper tokens at some point."

## Audit results — 34 hardcoded paint usages, collapsing into ~9 distinct values
1. Gold gradient fill `#fedf84 → #c68238` — reused as the fill on ~13 states across Project Card (gray+gold), Suggestion, Message Block CTA.
2. Gold gradient stroke (muted) `#7e6e43 → #644321` — Default-state border.
3. Gold gradient stroke (bright) — same stops as #1, reused as border on Hover/Active/Disabled.
4. Hover highlight tint `#ffffff` @ 8% opacity — second fill layer on Hover states.
5. Hover border `#f5f5f5` solid — gray card Hover stroke.
6. Active-state text (gray card) `#ffffff` — hardcoded on purpose, see below.
7. Active-state text (gold card/chip) `#09090b` (primary) / `#664d26` (secondary) — also deliberately hardcoded, see below.
8. Message Block Hover tint `#000000` @ 15% opacity.
9. Outer section background `#1a1a1a` — just the canvas demo backdrop behind the whole row, not a real shipped component, doesn't need a token.

## Key technical constraint found: gradients can't be Variables, only Paint Styles
Figma Variables only hold scalar values (COLOR/FLOAT/STRING/BOOLEAN) — a multi-stop gradient can't be a single variable. Confirmed precedent already exists in Constellation: the Analytic gradient scales (Fire Scale, Viridis, etc., see [[reference_design_system_colors]]) are built as Paint Styles, not Variables. The two/three gold gradients above should follow that same pattern — new Paint Styles (e.g. under a `Gradients/Brand/...` grouping), not variable-bound stops.

## Why items #6/#7 are hardcoded on purpose, not an oversight
A real mode-aware token (`text/fg inverted`) was tried on these exact text layers earlier in this project and gave inconsistent results — it resolves ambient-mode-relative, and different frames in this file carry different explicit-mode chains, so the same binding read near-white on one component and near-black on a sibling (see [[project_rowan_gold_components]]'s "Correction #4"). Reverted to hardcoded dark/warm values as the working fix. Tokenizing these isn't a simple swap-back — needs either a genuine fix for why the token resolved inconsistently, or a new non-mode-relative (fixed-value) token.

## Open question drafted for Ryan, not yet answered
Items #4/#8 (hover/active tints) and #6/#7 (Active-state text) reduce to one real question: these Rowan card/chip/button components are dark-only — should related tokens be real theme-aware tokens (`theme/brand/button hover`/`button active` already exist but flip lightness by theme and need theme-aware text alongside them), or just fixed/non-theme-relative values since these components will never render in Light mode? Posed to Ryan 2026-10-07, waiting on his answer before building anything in Constellation.

## How to apply once Ryan answers
- If fixed values: create new Semantic tokens that resolve to the same literal value in both Light/Dark modes (not aliased per-mode) — see [[reference_design_system_colors]] for existing token-location conventions (`theme/brand/*` grouping) to decide naming.
- Either way, new tokens/styles must be created in the actual Constellation Library file (`Wp2S9zsRL4Xkc6l0G4oqjd`), not Staging — a variable created in a consuming file like Staging can't become a real shared library token (see [[feedback_constellation_publish_workflow]]). This is small/scoped enough to build directly in Constellation and batch-publish per Ryan's existing rules, rather than needing the full separate-staging-exploration path.
- After the tokens/styles exist: rebind all 34 Staging findings to them, then screenshot to confirm nothing moved visually (tokenizing shouldn't change the look, only the traceability).

## Ryan answered, 2026-10-07 — real resolution, most of the audit now fixed
Ryan's actual reply (on the Figma comment thread) answered both open questions, just compressed into one response: he didn't know what a "Paint Style" was (explained plainly — a reusable named fill/stroke, same mechanism as the analytic gradient scales, different from a Variable which only holds one scalar value). More importantly: **a real `Gradients/Rowan Gold Gradient` Paint Style already exists in Constellation** (key `ab20218cce5a60645d8eab129ec3c2390da7da76`, already used elsewhere — the Rowan bundle-suggestion cards in [[project_rowan_poi_actions_build]]) — confirmed its stops are byte-for-byte identical to the bright gold gradient hardcoded across the Rowan Cards. His "that's a good idea for supporting modes" line (initially misread by me as only about the gradient) — Jackson corrected this: it's a go-ahead on proper theme-aware tokens for the hover/active tints and Active-state text too, not just the gradient.

**What got fixed, in order:**
1. **Bright gold gradient** — bound to the real `Gradients/Rowan Gold Gradient` style everywhere (fills + strokes, ~13 spots). Single-fill/single-stroke nodes (Active states, solid button fills) got a true linked style reference; multi-fill nodes (Default/Hover/Disabled, which stack the gradient under a second overlay tint) got the same values but **aren't live-linked** — Figma can't represent "style + local overlay" as one linked reference, so those need manual re-sync if the style ever changes.
2. **Hover tints** (white 8%, black 15% overlays) — rebound to the real `theme/brand/button hover` token (key `974b36f753e32adcbb5b2155d23a31d78689f4e8`). Hit the known "paint opacity resets when a variable gets bound" bug again (see [[project_rowan_gold_components]]'s original writeup) — **new, cheaper workaround found this time**: bind the color and set the opacity in two *separate* `use_figma` calls (not the layer-opacity trick from before, which needs a separate overlay node that doesn't exist here) — persisted correctly on a fresh re-check. Worth remembering as a lighter-weight fix than the layer-opacity workaround when there's no separate overlay layer to move opacity onto.
3. **Gold card/chip Active-state text** — rebound to the real `text/fg inverted` / `text/fg inverted secondary (custom)` tokens (the exact tokens that broke before and got reverted to hardcoded values on 10/6). They resolve correctly now, **because** of this same day's earlier fix consolidating per-component explicit Dark-mode overrides onto one outer frame — the original breakage was caused by inconsistent mode chains across sibling components, which no longer exists. Resolved secondary color is a neutral dark gray now, not the old warm brown — flagged to Jackson as a minor hue difference, not reverted.
4. **Gray (non-Rowan) card's Active state — explicitly left alone initially** (per the 10/6 decision to keep it hardcoded), but then **Jackson asked to actually fix it too**, and a real, separate contrast bug turned up: the gray card's Active state has its **own background bound to `theme/brand/button active`** (a light token) — a structural fact that was already there, just masked by hardcoded white text. Binding Top Label/icon to `text/fg subtle` (correct for Default/Hover/Disabled's dark surface) made them nearly invisible against this unexpectedly light Active surface. First tried `text/fg inverted secondary (custom)` (worked, legible) — but Jackson asked for `text/fg muted (custom)` instead (key `d521625cd7ea95cc7038be296d3381878d0d64a3`, "mid-tier text color... per Ryan's ask 2026-09-24"), which also reads fine and is now applied **consistently across all 4 gray-card states** (Default/Hover/Active/Disabled), not just Active — replacing the old `text/fg subtle` everywhere for that role.
5. **Muted stroke gradient (Default-state border)** — no real style existed for this one. **Built one**: `Gradients/Rowan Gold Gradient (Muted)` in Constellation, exact live values copied from the existing hardcoded stroke, named/placed as a sibling to the real bright-gradient style. **Blocked on a real platform step**: a style's `.key` is populated immediately on creation but is NOT importable cross-file (`importStyleByKeyAsync` throws "not found") until the file owner actually **publishes** it through Figma's real Publish UI — confirmed by testing immediately after creation, not assumed. Same underlying constraint as the already-documented remote-component-publish gotcha, just not previously confirmed for Styles specifically. **Waiting on Jackson to publish it in Constellation**, then the Default-state borders (gold card `826:10108` strokes[0], chip `826:10146` strokes[0]) can be bound the same way as the bright gradient.

**Current true state of the original 34-finding audit**: fully resolved except the muted-stroke gradient (blocked on publish) and the intentional constant backdrop fill (#1a1a1a, never needed a token — it's just the demo canvas, not a shipped component).

## How to apply going forward
Once Jackson publishes `Gradients/Rowan Gold Gradient (Muted)`, bind the two remaining Default-state strokes to it (same `setStrokeStyleIdAsync` pattern already used for the bright gradient) and this audit is fully closed out. If any future token-binding on this card introduces a visible contrast problem, check whether the component's *own* background/fill is bound to something unexpected (like `theme/brand/button active`) before assuming the text token choice is wrong — that was the real root cause of the gray-card Active bug, not the text token itself.
