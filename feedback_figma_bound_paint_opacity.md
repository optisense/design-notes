---
name: feedback-figma-bound-paint-opacity
description: A paint's own opacity field never persists once it has boundVariables.color set — confirmed via controlled test; always use the layer's node.opacity instead for any variable-bound fill that needs transparency.
metadata:
  type: feedback
  originSessionId: db192458-89bf-4e00-b0bc-0bd57c4bd4d1
  modified: 2026-11-04T21:08:57.749Z
---

Never set a custom `opacity` value on a Figma paint object that has `boundVariables.color` set — it does not reliably persist, no matter how it's set. Always control transparency via the containing **layer's own `.opacity` property** instead, never the paint's.

**Why**: confirmed with a controlled, isolated test (throwaway local variable + rectangle, zero connection to any real design asset, to rule out anything file- or component-specific): bound a color variable to a paint via `setBoundVariableForPaint`, set `.opacity = 0.3` on the returned object (confirmed correct in-memory), assigned it to `node.fills`, then re-read the node fresh — `opacity` had silently reverted to `1`. Repeated with a version that completely bypassed `setBoundVariableForPaint`, hand-constructing a single fill object with both `opacity: 0.3` and `boundVariables.color` set inline in one shot — **still reverted to `1`** on a fresh read. The color binding itself always survives intact; only the opacity silently resets. By contrast, setting the same `0.3` on the **node's own `.opacity`** (paint left at its default `1`) held correctly on every fresh read, with the color binding still fully intact and the same visual translucency achieved.

This reverts even within a single uninterrupted script — no file close, no republish, no cross-file round-trip needed to trigger it. That's what makes it so easy to mistake as "fixed": a script that sets paint-opacity will read back correctly in the very next line, look right in an immediate screenshot, and then silently fail the moment anything later re-resolves that paint (a fresh read, a reload, a library publish). This exact mechanism is the real explanation behind a bug that recurred 3+ times across [[project_rowan_gold_components]]'s hover/active/disabled overlay work before being root-caused on 2026-11-04 — every earlier "fix" was setting opacity on the paint and looking correct in the moment, without ever actually surviving past that session.

**How to apply**: whenever a design needs a token-bound color at non-full opacity (a hover tint, a translucent status overlay, a dimming fade, etc.), never try to combine both on one paint entry. Instead:
1. Give the tint/overlay its **own dedicated layer** (a rectangle sized to match whatever it's overlaying, same corner radius if relevant).
2. Bind the color variable to that layer's paint normally — leave the paint's own `opacity` at its default `1`.
3. Set the **real desired transparency on that layer's `.opacity` property**.
4. If the parent is an auto-layout frame, remember to set `layoutPositioning: 'ABSOLUTE'` on the new overlay layer (only after `appendChild`, per [[feedback_figma_autolayout_child_positioning]]) so it sits as a full overlay instead of getting pushed into the layout flow.
5. Verify with a **fresh read in a separate tool call** (not just the same script's return value) before trusting the fix — same-script reads can look correct even when the underlying value won't survive.

This generalizes beyond the Rowan card family — it was independently hit and fixed the same way in [[project_collection_orchestration]] (the restricted-zone map overlay, a success-banner background) earlier in the same session this was root-caused, confirming it's a general Figma Plugin API behavior, not something specific to one component or file.
