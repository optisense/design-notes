---
name: feedback-figma-clone-drops-text-property-refs
description: "Figma Plugin API gotcha — node.clone() on a component variant can silently drop componentPropertyReferences on nested TEXT nodes, breaking the TEXT-property binding (characters) while the property's stored value still reports correctly"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 4af29214-9245-414f-9677-ec607cad2f51
  modified: 2026-10-23T13:56:48.179Z
---

Found while building new `Style=Inverted` variants onto `Forms/Segmented Control Item` in the ❖ Constellation Library (see [[project_segmented_control_stroke_debate]]): cloned each existing `State=X` variant component with `.clone()` to create its `Style=Inverted` sibling, then recolored text/icon fills on the clone. The clones rendered the generic placeholder text ("Segment") instead of the real override text ("Segment 1" / "Segment 2") once placed inside an instance, even though `instance.componentProperties['Label#321:15'].value` reported the correct override string the whole time — re-calling `setProperties()` with the same or a different-then-same value did not fix it.

**Root cause, confirmed by direct inspection**: the cloned Label/Secondary Label TEXT nodes had `componentPropertyReferences: {}` (empty) — `.clone()` dropped the `characters` → `Label#321:15` binding that existed on the source node (`refs: {characters: "Label#321:15"}`). The component property itself still existed at the set level and still accepted writes, but with no node wired to receive them, nothing visibly changed. Nested INSTANCE nodes (the Icon instance-swap) kept their `componentPropertyReferences` fine through the same clone — this only hit TEXT nodes in this case.

**Fix**: after cloning, explicitly copy `componentPropertyReferences` from the clone's source sibling onto each matching TEXT (and, defensively, INSTANCE) node by name:
```js
const srcTexts = sourceVariant.findAllWithCriteria({ types: ['TEXT'] });
const cloneTexts = clonedVariant.findAllWithCriteria({ types: ['TEXT'] });
for (const s of srcTexts) {
  const match = cloneTexts.find(c => c.name === s.name);
  if (match) match.componentPropertyReferences = s.componentPropertyReferences;
}
```

**How to apply**: whenever cloning a component/variant that has TEXT (or other) component properties bound via `componentPropertyReferences`, don't trust the clone to preserve those bindings — verify with a real screenshot showing actual override text, not just by reading back the property's reported value (which can look correct while the binding is silently dead). This is a different failure mode from the existing [[feedback_figma_component_property_api_limits]] notes (no nested-property pass-through, combineAsVariants mangling) — add it to the same "don't trust component-property API edits without a visual check" bucket.
