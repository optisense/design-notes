---
name: feedback-figma-space-between-single-child
description: "Figma auto-layout SPACE_BETWEEN centers a lone child instead of left-aligning it (unlike CSS flexbox) — caught via a 'should be left aligned' report after grouping siblings dropped a row to 1 child"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: b26429cf-ac95-491e-b32a-4ec897e61906
  modified: 2026-10-14T16:22:37.007Z
---

Figma's auto-layout `primaryAxisAlignItems = 'SPACE_BETWEEN'` **centers a single child** when it's the only child in the frame — unlike CSS `justify-content: space-between`, which places a lone flex item at flex-start (left/top), not center.

**Why this matters:** grouping sibling nodes together (e.g. wrapping two children into one wrapper frame to fix an unrelated layout bug) can silently change a space-between row's effective alignment the moment the child count drops to 1 — the wrapper jumps to the center even though none of its own properties changed. This is easy to miss because the bug only appears in the variant/state that happens to have fewer children (e.g. a row without an optional trailing icon), not the one you were actively testing.

**How to apply:** before trusting a space-between row's left-alignment, check how many direct children it actually has in every state/variant it's used in. If a row depends on left-alignment but may sometimes have only one child (e.g. a conditional trailing chevron that's absent in some states), don't rely on SPACE_BETWEEN alone — either guarantee at least 2 children always exist (e.g. always render the chevron slot, even disabled/hidden), or switch that row to `primaryAxisAlignItems = 'MIN'` with the trailing element positioned separately.

Found in [[project_individual_to_org_states]] (2026-10-14) while fixing a badge-alignment bug on the Individual→Org sidebar tiles — removing a row's "second child" by grouping it with the first caused Figma to re-center the remaining lone child, caught immediately by Jackson as "looks wrong, should be left aligned."
