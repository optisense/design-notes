---
name: feedback-figma-autolayout-fill-and-theme-defaults
description: "2026-10-20: figma.createAutoLayout() defaults to a visible white fill (not transparent) — bites text/icon-wrapping frames specifically; a Button/Chakra Button's text color is driven by a nested-instance 'Theme' property invisible in componentPropertyDefinitions, so a Ghost-variant button can render dark-on-dark text with no visible property to fix it; node.screenshot() on a SECTION (vs. a FRAME) pulled in unrelated distant overlapping canvas content even with contentsOnly:true"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 15989538-273c-4849-becf-d99a222064a7
  modified: 2026-10-20T15:21:24.082Z
---

Three Figma Plugin API gotchas hit building the header-bar concepts in [[project_collection_orch_projects_entry]].

## `figma.createAutoLayout()` defaults to a visible white fill, not transparent
Wrapped a back-arrow icon + title text in `figma.createAutoLayout('HORIZONTAL', {name:'Left'})` to lay them out inline. The resulting group rendered as a solid white box completely masking the white icon/text inside it (both near-white, so effectively invisible against white). This has been hit and informally noted inline across several other project files (referenced in [[feedback_figma_overlay_clipping_and_zorder]] as "the already-logged 'createAutoLayout() defaults to white fill' gotcha") but never had its own standalone entry until now.
**How to apply:** any time `figma.createAutoLayout()` is used purely as a layout wrapper (not an intentional card/panel background), explicitly set `frame.fills = []` right after creating it — don't assume a fresh auto-layout frame is transparent by default.

## A design-system button's text color can come from a nested instance's "Theme" property that never appears in the outer set's `componentPropertyDefinitions`
Built a `Button/Chakra Button` instance with `Variant=Ghost` for a dark header background. The visible `componentPropertyDefinitions` on the component SET only exposed `Label`, `leftIcon`/`rightIcon`, `Left Icon`/`Right Icon` (booleans), `Variant`, `Size` — no theme/color property. The resulting instance still rendered near-black text (invisible on the dark bg), and reading the *instance's* `componentProperties` (not the set's definitions) revealed a `Theme: "Primary"` VARIANT property that isn't exposed on the outer set at all — consistent with the already-logged nested-property-pass-through limitation in [[feedback_figma_component_property_api_limits]] (point 1), but manifesting here as "the wrong default renders with no visible property to fix it," not as a re-exposure error.
**How to apply:** if an instance's rendered color/state looks wrong and the set's own `componentPropertyDefinitions` has no property that explains it, check the *instance's* `componentProperties` directly (not the set's) for a nested property like `Theme` that isn't exposed upstream — and if found, don't chase a variant/property fix; just override the specific text/fill node's `fills` directly on that instance (remember to resolve its font via `getStyledTextSegments` before any `loadFontAsync` call, since a button label's `fontName` getter can return the mixed-value symbol even on a single-style label).

## `node.screenshot()` on a SECTION pulled in distant, unrelated overlapping canvas content even with `contentsOnly: true`; the same call on a FRAME did not
Screenshotting a newly-created `SECTION` (sized 1600x900, children correctly positioned inside it per a structural read) produced a thumbnail where the actual content was squeezed into a sliver at one edge, with the rest of the image occupied by apparently-unrelated content far away on the canvas — reproduced with and without `contentsOnly: true`. Screenshotting the individual child `FRAME`s directly (not the section) rendered cleanly in isolation every time.
**How to apply:** don't trust `node.screenshot()` on a `SECTION` node for visual validation — screenshot the actual content frames inside it instead. Treat a section-level screenshot that looks spatially "wrong" (content pinned to one edge, huge empty space) as a signal to re-shoot at the frame level, not as a sign the frames themselves are misplaced.
