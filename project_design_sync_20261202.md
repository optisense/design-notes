---
name: project-design-sync-20261202
description: "Design Sync 12/2/2026 (Jackson + Ryan) — mosaic table/state review, global-change callouts, CO button, floating panels, capture attempt tracker, Rowan resources, Projects Lite"
metadata: 
  node_type: memory
  type: project
  originSessionId: 7340c45e-3db9-4e0b-943c-b4e4a3a744cc
  modified: 2026-12-02T21:11:18.045Z
---

Design Sync transcript read in full (not just notes). Key decisions and open items, by topic.

## Mosaic: table componentization — Rowan tables excluded from scope
Jackson raised the real architectural question live: since the new Table Row Default/Hover/Selected states now exist, should *every* table in the product (including Rowan's) get the same states? **Ryan's answer, resolved on the call: no — Rowan/report tables are non-interactive, display-only, so hover/selection don't apply there.** This scopes the new state-variant work to interactive tables (mosaic, archive lists) only, not a system-wide table overhaul. See [[project_table_primitive_build]].

## Mosaic: multi-row selected-state border confirmed correct
Ryan explicitly confirmed the pattern built today: touching/adjacent selected rows show the amber border only at the bookends (continuous block, no divider between them); hover always shows its own full border individually "regardless of whether it's in a set or not." Called it "a nice touch if engineering can support it." No changes needed — matches what was shipped.

## Mosaic: footer hierarchy — more tweaks requested (not yet applied)
Ryan liked the overlap-row removal and the bold/muted hierarchy pass, but flagged new follow-up polish, **not yet done**:
- The bolded/key part of a label+value row should be **right-aligned** in at least one row (he specifically mentioned "2 scenes selected for mosaic") — he felt the current left-aligned bold text makes the eye "zigzag" diagonally between rows.
- Question still open: should "Separate images: $X" and "Mosaic price $Y" sit on the same side (both right-aligned together) or split (one left, one right)? Ryan leaning toward testing it, not decided.
- Also suggested possibly dropping the word "mosaic" from "2 scenes selected for mosaic" for simplicity — his call, optional.

## Mosaic: error state needs to match the new pattern
Ryan confirmed errors should use the same secondary-info-with-interpunct pattern he showed (not Jackson's current plain red warning-state row) — **Jackson needs to update the mosaic error state to match this.** Also noted: today in prod, error info is duplicated (tacked onto the bottom AND shown in the footer) — a known existing issue, not mosaic-specific.

## Mosaic: multiple-preview visualization — Ryan's actual technique
For visualizing that multiple scenes each show their own preview (the thing Mikkel flagged as "key"): Ryan's own working method is to **duplicate the map, crop/mask it to the AOI shape, then push down brightness and push up contrast/saturation** on that duplicate so it visually reads as a distinct "preview" layer rather than just showing through the base map. Confirmed interaction rules: hover = dotted outline, shows preview if available; selected = solid orange outline, shows preview; **multiple can be shown at once, unlike every other place in the product today (single preview only).**

## Global vs. mosaic-specific changes — documentation approach confirmed
Ryan confirmed (and Mikkel independently flagged, which reinforced it to Ryan) that global changes need to be **documented directly in the designs**, not just implied — he's fine with either on-frame callouts or a dedicated section/page, doesn't feel strongly which. Jackson's plan: build a separate section specifically speccing out the hover/selected interaction rules so the design can stand alone for engineering grooming without requiring the 30-minute PRD to be read in full.

## My Orders / cart: open question from Chris Halverson, unresolved
Chris asked whether Order-page components need mosaic-specific variants. Real open question neither Ryan nor Jackson has answered yet: **is a mosaic a top-level order item with nested images underneath (like an analytic), or just a flat item?** Not yet designed. Ryan linked his existing order-confirmation mockup as the closest reference (not double-checked for exact match to current prod).

## Collection Orchestration button
Three concrete notes from Ryan (not yet all applied):
- Don't let "upload" icon replace the "My Areas" icon in the search bar — keep My Areas where it is, pull the new button out separately (so users don't lose the familiar icon).
- Change the CO button color from black to **the same gray already used in Mosaic** — team is intentionally moving away from defaulting to black buttons everywhere, saving true black/primary-highlight for after the rebrand defines a real accent color.
- Jordan confirmed: multi-AOI mode should trigger automatically when a user adds a 2nd AOI (with an undo toast), not require a manual mode switch.

## Floating panels (Bogdan's post) — context, not a Jackson action item
Angel + Ryan's 3 proposed fixes for panels overlapping Rowan's drawer: hide the panel once it starts overlapping, add a drop shadow (floating/raised elements should have one per pattern, this one currently doesn't), and swap the "back" arrow for a close "X" (conceptually it's a dismiss, not navigation). Technical constraint confirmed: **Rowan's drawer can never overlay app panels** — it always pushes the whole app narrower from the right edge, by original system-wide design (so Rowan doesn't break per-page responsive layouts). This is a hard technical constraint, not a design choice to revisit. Jackson's only ask: get Bogdan to smooth the open/close transition (ease-in/ease-out), currently jumpy with a "weird wink."

## Rebrand scope confirmed larger than hoped
Milkshake (external brand agency) expected to deliver final brand guideline proposal imminently. Ryan now expects light scale + dark scale + 2 brand accent colors + a neon highlight, plus Rowan not yet considered by the agency at all. Ryan's estimate: **several full dedicated days** of work (variable swaps, gap-filling, semantic reassignment of selected/accent/hover since today those are all "orangey" and undifferentiated). See [[project_skyfi_rebrand_2026]].

## Capture Attempt tracker (Domino's Tracker file) — early exploration
Ryan's first pass, from Mindef's ask for more visibility into tasking order status between accept and delivery. Open structural question (3 options Ryan will sketch): standalone "Capture Attempt" section, fold into existing **Item History** (Jackson's preference — "it does belong in item history, I don't know if it needs its own spot"), or fold into the progress-tracker dots (which may need to become scrollable, since attempts can be open-ended). Real states coming from Jordan's wiki (attempt scheduled, missed, retrying, rescheduled, etc.) — abstracted/bucketed per-provider in the SkyFi UI vs. Claire's team seeing raw provider messages in Vista (the internal ops tool that replaced Retool).

## Rowan Resources — engineering built ahead of settled design
Kim flagged that Chris (engineering) already demoed a resources implementation that deviates from design, pulling from 4 different design explorations without the team having settled on a direction. Reconciliation meeting with Chris pending. Partially aligned: the web-resources expander (memory-adjacent, matches reviewed PRD) and the resources list (closer to "concept B," simple list). Not aligned / discarded: a location-grounding "pin" button combined with the plus-button idea — Ryan found the interaction unclear even to himself live. **Priority per support tickets (per Kim): AOI visibility in the chat** — likely reviving the Welcome Experience concept of a visible/interactive AOI card, or pinning the AOI to the chat box, rather than hiding it behind a button.

## Projects Lite — Increment 1 vs 2 confirmed
Increment 1: cart card shows assigned project **display-only** (not editable); footer/grouping treatment still TBD. Increment 2: becomes editable. Jackson's feedback: the "Add to Project" affordance (currently muted text, hover-darkens) isn't obvious enough as a clickable action — Ryan agreed, will explore a real button treatment (e.g. Surface button variant) instead. Multi-project assignment (one item in several projects, each its own tab) acknowledged as "the ultimate direction" but deliberately deferred — Increment 1/2 stay single-project for now.

**How to apply**: the mosaic footer alignment tweaks, the error-state pattern match, and the My Orders nesting question are real open follow-ups from this session not yet designed/built — don't assume the mosaic flow is fully done. The Rowan-tables-excluded decision closes the open question from earlier in the day's work.
