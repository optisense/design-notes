---
name: feedback-dont-extrapolate-ui-conventions-across-contexts
description: "Jackson's correction when a visual/interaction convention from one UI context (map footprints) was wrongly assumed to apply to a different context (list cards) without checking a real reference first"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 7340c45e-3db9-4e0b-943c-b4e4a3a744cc
  modified: 2026-12-04T02:20:14.604Z
---

While building Hover/Selected states for `Archive/Image Card` (see [[project_mosaic_nesting_and_interaction_spec]]), I assumed the just-finalized Mosaic map-footprint convention (hover = dotted outline, selected = solid outline, different stroke styles) would carry over to this card component. Built a dotted-gray-border Hover state and got firmly corrected: "everything you did was wrong... use the examples we built in the screens for stroke weights and styles." The real grounded examples (`561:5778`, `561:5737`, already built and labeled in the file) showed a completely different pattern: Hover and Selected share the *identical* solid border (same token, same weight) — only the background fill differs (light wash vs. peach). No dotted stroke anywhere on cards.

**Why**: a convention that's correct for one UI element (rotated map shapes, where dotted-vs-solid is the only way to read two overlapping outlines) doesn't automatically transfer to a different element (rectangular list rows, where fill color already does the differentiating job). Treating "we just agreed on X for component A" as a license to apply X to component B without checking is the same mistake as inventing from scratch — it just feels more justified because a recent decision is doing the rationalizing.

**How to apply**: when asked to extend a just-established pattern to a new, structurally different component, actively search the file for any existing real reference specific to *that* component before building anything — don't assume the prior component's recipe (stroke style, dash pattern, which property differs) generalizes. If a real reference is found, read its exact token bindings and property values directly rather than eyeballing a screenshot. This is the same discipline as [[feedback_ground_in_real_evidence]], specialized to the case where the fabrication is "copy a decision from elsewhere" rather than "invent from nothing."
