---
name: project-projects-unresolved-layer-state
description: "Ryan's new error/retry state for a Projects layer whose dataset fails to resolve/import after cart checkout — open questions on retry behavior and warning-color treatment, raised 2026-11-04"
metadata:
  node_type: memory
  type: project
  originSessionId: design-sync-20261104
  modified: 2026-11-04T21:21:02.188Z
---

Ryan designed a new state in [[reference_workspace_projects_design]]'s Figma file (fileKey `cb5IOR2lKvPIB7IJ1PKGWu`) for when an order placed from a project (or from the cart and assigned to a project — see [[project_cart_assign_to_project]]) creates a dataset that **fails to resolve/import** as a layer. Raised at Design Sync, 2026-11-04.

**Precedent it extends:** Projects V1 already has a similar pattern — a non-resolving dataset becomes invisible, the user can try to make it visible, and if it still fails, they get a toast and it reverts. This new state is meant to replace/improve on that silent-revert behavior with a real in-panel error + retry.

**What's designed:** the layer row's "go to location" action is replaced with a warning (since the dataset's location is unknown if it never resolved). When the row is selected, a retry affordance should appear (not yet fully built — Ryan's own mockup is missing the "selected" state screenshot).

**Open questions, explicitly unresolved (Ryan's own, not yet answered):**
1. What does clicking "retry" actually trigger/prompt the user to do?
2. Are layer properties like color/opacity cached/settable even while unresolved, and reapplied once the dataset resolves — or are they tied to the dataset itself?
3. Is layer metadata stored in a separate database that could let the layer still resolve even if something else about the dataset failed?

Jackson doesn't have enough context on the underlying layer-resolution mechanics to answer these from a design perspective yet — flagged as something to dig into (ask engineering) rather than guess.

**Visual treatment debated, not settled:**
- An earlier version made the entire unresolved layer row orange/warning-colored — **rejected by Asya and Bogdan** for looking too close to the existing selection-orange color, so Ryan reverted to a plain white row with just the title indicating the warning.
- Jackson's pushback: using *no* fill/warning color at all is inconsistent with how the rest of the design system signals warning/error states (toasts, card states generally use some fill) — wants to make sure this has a deliberate reason, not just "we tried orange once and it looked bad."
- Alternative floated by Ryan: a strikethrough treatment on the row text, conveying "this isn't here" without introducing a competing color.
- Ryan is adding a side-by-side (white vs. color-fill) comparison to bring to Asya for the actual sign-off call — not done as of this sync.

**How to apply:** don't treat the white/no-fill version as final — it's a workaround for a specific selection-orange collision, not a confirmed design-system-consistent answer. Flagged yellow by Ryan for discussion with Asya next week (week of 2026-11-09).
