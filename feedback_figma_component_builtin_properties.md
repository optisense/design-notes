---
name: feedback-figma-component-builtin-properties
description: "Before building a new entry-point/CTA affordance from scratch, check whether the existing component already has a boolean/slot property for it"
metadata: 
  node_type: memory
  type: feedback
  modified: 2026-11-30T18:57:08.008Z
  originSessionId: f6d19427-f9f8-4f87-9e2d-54853b545c31
---

Before hand-building a new UI affordance (a link, an action button, an extra slot) next to an existing component instance, inspect that instance's `componentProperties` / its owning `COMPONENT_SET`'s `componentPropertyDefinitions` first — the design system often already has a boolean or SLOT property built in for exactly that need, unused/defaulted-off in current instances.

**Concrete case**: `App/Navigation Panel/Title Bar Header` (Collection Orchestration file, Constellation-sourced) looks like a plain title + text in every instance, but its real property set includes `Show Link Button` (reveals a ready-made `Buttons/Button` in `Variant=Link` pre-labeled "Upload GEOJson", correctly inset from the title via its own internal layout) and `Show Right Slot` (a real `SLOT`-type child you can `appendChild` into once revealed). Jackson wanted a lightweight "entry link" next to "Order New Image" — the correct move was flipping `Show Link Button` to `true` and relabeling it, not constructing a new button and manually positioning it next to the title.

**How to apply**: when asked to add something that reads as "a small control next to an existing header/row," before writing any construction code, create a throwaway instance of that component, dump `componentProperties`, and check the owning `COMPONENT_SET`'s `componentPropertyDefinitions` for booleans named `Show *` and any `SLOT`-typed properties. A `SLOT` property is populated by finding the actual `SLOT`-type node in the instance tree (after flipping its `Show *` boolean) and `appendChild`-ing into that node directly — `setProperties` on a slot key throws `"Slot component property values cannot be edited"`.
