---
name: feedback-figma-slider-control-resize
description: "The real Forms/Slider component's handle-position frame (Control) can't be reliably resized on an instance — even with correct sizing-mode ordering, it silently ignores resize() calls"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 80ef15e8-93b1-45e6-89b6-ce57c0adeae7
  modified: 2026-09-15T21:44:35.240Z
---

The real Constellation `Forms/Slider` component (used bare, and nested inside `Forms/Slider Input`'s Stepped/Range/Single-Value variants) encodes the handle's position as the pixel width of an internal auto-layout frame named `Control (Change "Space Between" to Adjust)` — resizing that frame's width is supposed to be the intended way to move the handle to represent a real value.

**In practice, this doesn't work reliably on an instance.** Following the normal fix for the "resize before/without correct sizing mode" gotcha (set `layoutSizingHorizontal`/`primaryAxisSizingMode` to `'FIXED'` *before* calling `.resize()`) does not help here — the width silently stays at whatever the master component's default is, with no thrown error. Confirmed this isn't a min/max-width constraint (checked the master: both are `null`) and isn't a bound variable on width (checked `boundVariables`: none). The frame reports `primaryAxisSizingMode: 'FIXED'` after the fix attempt, yet `.width` still reads the old value immediately after `.resize()`.

**Not solved as of 2026-09-15** — hit twice in the same project (SAR's Number of Looks/Grazing Angle sliders, and Thermal's Maximum Acquisition Angle). Current workaround: leave the handle at the master's default position and flag it as a cosmetic gap rather than spending more time fighting it. If this needs to be pixel-accurate in the future, options worth trying: editing the **master component** directly instead of an instance (the restriction may be instance-specific, same as the `maxWidth`-on-instance error also hit in this area); or reconstructing the `Control` frame as a fresh plain (non-instance) frame with the right width instead of trying to override the real component's internals.

Related: [[project_thermal_provider_designs]], [[project_design_system_audit]]
