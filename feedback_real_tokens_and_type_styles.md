---
name: feedback-real-tokens-and-type-styles
description: "Standing rule: always build using real Constellation color tokens/variables and real type styles, never hardcoded hex/RGB or ad-hoc font sizing, even in sandbox/exploration work"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 276e4f3e-d052-4084-a36b-f3e8d4c13f57
  modified: 2026-10-30T19:05:34.195Z
---

Said directly while building the new "AOI Card" component's Selected/Status-bar properties (2026-10-30): "please make sure you are always building using correct color tokens and type styles."

**Rule**: every fill/stroke color must be a real bound Constellation Library variable (`figma.variables.importVariableByKeyAsync` + `setBoundVariableForPaint`), resolved via `search_design_system` or by inspecting a real existing instance — never a hardcoded hex/RGB literal, even for "just exploration" work in the Sandbox. Same for text: use real text styles / the established type scale, not ad-hoc `fontName`/`fontSize` pairs picked by eye.

**Why**: keeps anything built — even quick sandbox prototypes — already consistent with the design system and ready to promote without a rework pass, and keeps it in sync automatically if a token's value changes later. Matches the project's existing standing rule to always use real component instances rather than detached/hand-drawn approximations (see [[feedback_ground_in_real_evidence]] and the cart-screen precedent earlier this project).

**How to apply**: before adding any new color to a Figma build, search for the matching semantic token first (e.g. `border/border error`, `theme/green/green solid`) rather than eyeballing an RGB value — even a one-off literal gray used as a placeholder should be swapped for the nearest real muted/neutral token once one is confirmed. When a real token genuinely doesn't exist yet for a needed state (happened with the gray "default" status-bar color, where `border/border muted` rendered too close to white), say so explicitly and flag it as a gap rather than silently inventing a hex value. For text, check what type style an adjacent/similar real component already uses and reuse it rather than setting fontName/fontSize directly from scratch.
