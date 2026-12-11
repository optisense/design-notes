---
name: feedback-figma-clone-fill-axis-collapse
description: "Cloning a component instance out of a HORIZONTAL auto-layout parent into a VERTICAL one (or vice versa) can carry over a stale layoutSizingVertical/Horizontal=FILL that collapses the node to near-zero size in its new context"
metadata:
  node_type: memory
  type: feedback
  originSessionId: c60054bf-dc42-49a5-b260-d854e7305746
  modified: 2026-10-21T14:36:30.368Z
---

Hit while building an upload dropzone for the Individual-to-Organization file (2026-10-21, see [[project_individual_to_org_transition]]): cloned an existing `Buttons/Button` instance (originally a child of a `HORIZONTAL` footer auto-layout, where its `layoutSizingVertical: 'FILL'` meant "match the row's height") and appended the clone into a *new* `VERTICAL` auto-layout frame (a dropzone, hug-sized on its primary/vertical axis). The clone kept its old `layoutSizingVertical: 'FILL'` property — but `FILL` on the *primary* axis of a hug-sized `VERTICAL` parent means "grow to fill leftover space," and since there was no leftover space to fill (nothing else needed it), the button collapsed to `height: 2`, rendering as a flattened sliver with its label text overflowing above/below a barely-visible stroke (looked like a text-with-dashes/divider, not a broken button, so it was easy to misread as a totally different bug).

**Why it's sneaky**: the property values themselves (`componentProperties`, `strokes`, variant name) were all correct after the clone + `setProperties()` variant switch — only the *sizing-mode* axis was wrong, and it only matters because the new parent's layout axis differs from the old one. A clone appended back into a same-orientation parent wouldn't show this at all.

**Fix**: after cloning a component instance (or any node) out of one auto-layout parent and into a *different-axis* one, explicitly re-set `layoutSizingVertical`/`layoutSizingHorizontal` to `'HUG'` (or `'FIXED'` with an explicit size) rather than trusting whatever the clone inherited — don't assume a clean variant switch (`setProperties`) also normalizes stale layout-sizing modes left over from the old context.

**How to apply**: any time a component instance is cloned across a layout-axis boundary (HORIZONTAL→VERTICAL parent or back), audit its `layoutSizingHorizontal`/`layoutSizingVertical` immediately after reparenting — don't just check that componentProperties/variant look right and assume geometry follows.

Related: [[project_individual_to_org_transition]], [[feedback_figma_fixed_sizing_reverts]], [[feedback_figma_nested_instance_resize]]
