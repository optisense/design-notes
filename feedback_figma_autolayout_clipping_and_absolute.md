---
name: feedback-figma-autolayout-clipping-and-absolute
description: "Figma Plugin API gotcha discovered 2026-10-05: auto-layout flow children get clipped to their own cell regardless of clipsContent, and ABSOLUTE positioning inside a nested auto-layout often fails to render at all in this bridge"
metadata:
  node_type: memory
  type: feedback
  originSessionId: a4a25bd0-dfec-463f-b807-703748f0533e
  modified: 2026-11-02T18:59:53.422Z
---

Discovered while trying to extend a dimming scrim across a full screen mockup in the Individual-Org file (see [[project_individual_to_org_states]]) that used realistic chrome (sidenav + profile panel + map), all nested inside a **HORIZONTAL auto-layout** top-level frame.

## The core gotcha
A frame's own `clipsContent` property does **not** govern whether its content can overflow into a sibling's territory when that frame is itself a flow child of a parent auto-layout. **Each auto-layout flow child is clipped to its own allocated cell, regardless of its own `clipsContent` setting.** This means:
- A child positioned with a negative x/y (an "oversized overflow" trick that works fine inside a plain `layoutMode: NONE` frame) gets silently clipped at the cell boundary when the parent frame is itself an auto-layout flow child.
- This is **not** visible as an error — the node's reported `x`/`y`/`width`/`height` all look correct via the Plugin API, and `clipsContent: false` reads back honestly. The only sign is the render itself (confirmed both via the MCP screenshot tool AND by the actual human user's own Figma client after a hard refresh — this was a real render fact, not a stale cache).

## The second gotcha: ABSOLUTE positioning often doesn't render
The Plugin-API-documented way to escape auto-layout flow (`node.layoutPositioning = 'ABSOLUTE'`) is supposed to let a child overlap siblings freely. In this bridge, that frequently **failed to render at all** — not just failed to escape clipping, but the node became completely invisible, confirmed with multiple independent tests (brand-new rectangle, cloned-from-a-known-working instance, even moving an already-rendering node to ABSOLUTE). A plain isolated rectangle created directly on the page (no auto-layout ancestor at all) rendered fine, ruling out "node creation is broken."

**One nuance**: ABSOLUTE *did* work reliably when the auto-layout ancestor in question used `layoutMode: NONE` at the level the node was actually inserted into (i.e., escaping a `VERTICAL` auto-layout *nested one level in* from the top, where the immediate parent could be flipped to `NONE` to begin with). It was specifically ABSOLUTE positioning as an escape *from a currently-active* auto-layout parent that was unreliable.

## What actually worked
1. **For a frame whose own internal auto-layout was getting in the way** (e.g. a "Background" settings panel that stacked its own children vertically): switching that one frame's `layoutMode` to `'NONE'` preserved all existing children's current positions (Figma freezes the auto-layout-computed x/y when you disable layout mode) and let a plain overlapping child (no ABSOLUTE needed) render correctly on top — same reliable pattern as any plain `NONE`-mode frame.
2. **For true full-bleed, full-screen modal dimming**, the cleanest fix was to stop fighting the realistic chrome's auto-layout entirely: strip the screen down to a flat `layoutMode: NONE` frame containing just a plain `Scrim` rectangle (full frame size, black @ 50% opacity) and the modal card, both perfectly centered with simple arithmetic (`(frameWidth - cardWidth) / 2`). No clipping, no ABSOLUTE, no fighting — this matched an already-existing "Modal Overlay (Full Screen)" pattern elsewhere in the same file (`202:6761`, `218:1044`), so it wasn't inventing a new convention.
3. **To get realistic context back behind the scrim** (so the dimmed real screen is visible, not just flat grey) without reintroducing the clipping problem: `clone()` the *entire* real reference screen (auto-layout warts and all) as one self-contained backdrop layer, inserted as a sibling *underneath* a plain scrim + card in an otherwise `NONE`-mode wrapper frame. The clone's own internal auto-layout only governs its own children relative to each other — it doesn't matter that it's auto-layout internally, because nothing needs to escape *out* of it. This is the approach that finally satisfied "show the real entry-point screen dimmed behind the modal."

## How to apply going forward
- Before fighting clipped-overflow or invisible-ABSOLUTE symptoms, check `node.parent.layoutMode` (and its parent, up the chain) first — if anything in the ancestry is auto-layout, assume flow-cell clipping is real and don't trust `clipsContent` alone.
- Prefer switching a *specific* frame to `NONE` (freezing its children's positions) over fighting ABSOLUTE positioning, when the overlap only needs to happen within that one frame's own children.
- For "dim a whole realistic screen behind a modal," clone the whole real screen as a single inert backdrop layer rather than trying to add a scrim *inside* its existing (possibly auto-layout) structure.
- When something looks broken in a screenshot but all node properties check out, don't assume client-side cache — ask the user to zoom all the way into the frame directly (not a zoomed-out multi-frame/Section view). Figma renders Sections with a flattened low-detail preview when zoomed out, and that preview can lag behind real edits (including edits made through this Plugin API bridge) independent of a normal page refresh. Zooming into 100%+ on the specific frame forces the real vector content to render. This cost a lot of back-and-forth in [[project_individual_to_org_states]] before landing on the right diagnostic.

**Confirmed recurring, 2026-11-02** (building the Rowan Memory switch-off confirmation dialogs, [[project_rowan_admin_settings]]): hit the exact same "ABSOLUTE inside an active auto-layout parent reports correct properties but renders invisible" failure a month later, in a different file. The `NONE`-mode-wrapper-with-cloned-backdrop fix (point 3 above) worked immediately on the first retry — treat that as the default approach now, not a last resort, whenever a scrim+dialog needs to sit on top of an existing auto-layout screen.
