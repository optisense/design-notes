---
name: feedback-figma-rotated-frames
description: "When editing Figma files via the Plugin API (use_figma), watch for outer frames authored in portrait and rotated 90° — local x/y axes don't map intuitively to visual position, and rescale() silently shrinks stroke/radius/padding/font-size too"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 825354be-2bef-468d-a51e-22fd93795b50
  modified: 2026-09-04T16:58:32.739Z
---

Two concrete bugs hit while editing SkyFi's [[project_atak_tak_plugin]] Figma file, worth avoiding pre-emptively in any future Figma Plugin API (`use_figma`) work.

**1. Rotated ancestor frames swap the meaning of local x/y.** Some Figma files build a "screen" in portrait and then set `rotation: 90` on the outer frame to display it in landscape (or similar rotation tricks). A plain, unrotated child's local X property then drives its *visual Y* position (inversely) and local Y drives *visual X* — the opposite of intuition. A child with its own counter-rotation (e.g. `rotation: -90`) cancels this out and behaves normally again.
**Why this matters:** hand-computing the transform matrix to predict where a move will land is slow and error-prone — I got it wrong twice on the same file before switching approach.
**How to apply:** after any `node.x =` / `node.y =` / `resize()` call in a Figma file, immediately re-read `node.absoluteBoundingBox` (not the raw `x`/`y`/`width`/`height`, which are pre-rotation local values) to confirm the actual rendered position before batching the same edit across multiple nodes/screens. If the frame you're editing has a nonzero `rotation` (or its parent does), assume axes may not map the way they look.

**2. `node.rescale(scale)` scales *everything* proportionally — including stroke weight, corner radius, padding, and font size**, not just width/height. This is correct behavior when the user explicitly wants "resize the frame and keep contents proportional," but it means every descendant's fine-grained values (a button's 1px border, 8px radius, 24px padding, 18px label) become off-scale fractional numbers (0.93px, 7.46px, 22.37px, 16.78px) that no longer match the design system's token scale.
**How to apply:** after using `rescale()` for a deliberate proportional resize, either flag to the user that a follow-up "snap back to clean token values" pass may be wanted, or proactively do it: divide each now-fractional value by the scale factor, round to the nearest integer, and treat that as ground truth — don't leave the raw scaled fractions in place if the file's design system expects round token values (4px-based spacing scale, integer corner radii, etc.).

Related: [[project_atak_tak_plugin]], [[reference-skyfi-design-system]]
