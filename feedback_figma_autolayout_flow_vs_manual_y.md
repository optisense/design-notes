---
name: feedback-figma-autolayout-flow-vs-manual-y
description: A frame that looks like plain absolute positioning may actually be auto-layout — manual .y edits silently get overridden by the flow engine; bottom-pinned ABSOLUTE children inside it can also drift after repeated parent resizes
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 998f489a-96a0-44a0-9143-fd81bd8c4588
  modified: 2026-10-22T14:14:39.491Z
---

Two related Figma Plugin API gotchas hit while inserting new content into an existing screen's sidebar frame ([[project_collection_orchestration]] Round 69), both stemming from the same wrong assumption: that a frame with children scattered at irregular-looking y values must be plain `layoutMode: 'NONE'` with manual positions. Always check `.layoutMode` before deciding how to position a new child — don't infer it from how the existing y-values look.

**1. Auto-layout flow silently overrides manual `.y` assignments.** If a frame turns out to be `VERTICAL`/`HORIZONTAL` auto-layout, setting `node.y = someValue` on a child has no lasting effect — Figma recomputes every `AUTO`-positioned child's position from list order plus each sibling's visible/hidden height on every subsequent mutation. Symptoms that reveal this after the fact: hiding one child (`visible = false`) auto-compacts everything after it by exactly that child's height even though you never touched their `.y`; `parent.appendChild(newNode)` places the new node at the *end* of the visual flow (e.g., after a tall content block) regardless of what `.y` you'd already set on it, since appendChild on an auto-layout parent appends to the END of the layout order, not wherever its coordinates say.
- **Fix**: use `parent.insertChild(index, node)` to control where a node lands in an auto-layout frame — never rely on setting `.y` to position an `AUTO`-positioned child. Reserve `.y`/`.x` assignment for children explicitly set to `layoutPositioning = 'ABSOLUTE'`.

**2. ABSOLUTE + bottom-pinned children can drift across repeated parent resizes.** A child can be `layoutPositioning: 'ABSOLUTE'` with a bottom-pin constraint (`constraints.vertical: 'MAX'`) specifically so it ignores the auto-layout flow (e.g., a footer that should always hug the bottom regardless of how much content is above it) — but its constraint-recomputed margin was observed drifting further off the intended position with each successive `parent.resize()` call in the same session (three resizes in a row produced three different, each-more-wrong `.y` values), eventually pushing the child past the frame's bottom edge where `clipsContent: true` silently clipped it.
- **Fix**: don't trust the constraint to recompute correctly across multiple resizes mid-script. After all parent resizing for a build is finished, explicitly force the child flush: `child.y = parent.height - child.height` as a final step.

**Why this matters**: both gotchas are invisible in `get_metadata` output alone if you don't also check `layoutMode`/`layoutPositioning`/`constraints` — the symptom (content in the wrong place, or clipped at the bottom) only shows up in a screenshot, by which point it's easy to misdiagnose as a sizing-math error rather than an auto-layout/constraint interaction. When a build produces an unexpected position, check these three properties on the parent and the node before re-deriving the math by hand.

**How to apply**: before writing any manual `.y`/`.x` positioning logic for a node going into an existing frame in any Figma file (not just this project), run a one-line read-only check (`node.layoutMode`, and for the specific child: `.layoutPositioning`, `.constraints`) rather than assuming from the look of existing coordinates. See also [[feedback_figma_autolayout_child_positioning]], [[feedback_figma_autolayout_reorder_gotcha]], and [[feedback_figma_clone_fill_axis_collapse]] for adjacent auto-layout surprises in this same family.
