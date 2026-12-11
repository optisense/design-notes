---
name: project-cart-assign-to-project
description: "Design exploration for assigning cart items to a Project at checkout — 3 concepts reviewed 2026-11-04, Jackson+Ryan converged on a hybrid of per-item inline assignment and a cart-level 'add all to project' shortcut"
metadata:
  node_type: memory
  type: project
  originSessionId: design-sync-20261104
  modified: 2026-11-23T21:40:04.123Z
---

Ryan sketched 3 first-pass concepts for how a user assigns items in their cart to a [[reference_workspace_projects_design]] project before/at checkout, in the same Figma file (fileKey `cb5IOR2lKvPIB7IJ1PKGWu`). Reviewed with Jackson at Design Sync, 2026-11-04.

**Concept 1 — per-item inline:** next to the existing "add name" affordance on each cart item, add an "add to project" control that opens the existing project-picker modal (already built for "My Orders" — create new / pick recent / browse all). Downside Ryan flagged: subtle, easy to miss, and one-by-one doesn't fit how people actually check out (rarely assigning a large cart item-by-item).

**Concept 2 — cart-level widget:** a project-picker widget embedded in the cart's right-hand column — no project / existing project / new project, limited to one project (TBD on multi-select within it). Switching to "new" shows the project-creation form (name/location/description) embedded inline. Ryan's own assessment: "a little clunky."

**Concept 3 — cart-level button, preferred starting point:** a dedicated "add to project" button in its own section of the cart, opening the same existing modal as Concept 1 (create new / recent / browse all). Selecting a project shows it applied to the cart. Possibly supports multi-select/add-remove.

**Converged direction (Jackson's proposal, Ryan agreed):** a **hybrid of Concepts 1 and 3** — keep Concept 1's per-item control for anyone who wants to assign individually, and add Concept 3 as a cart-level **"Add all to project"** shortcut that applies to everything at once. Language should make clear it's a bulk shortcut ("add all to project"), not a replacement for the individual option. Open implementation question Ryan raised: should selecting a project at the cart level gray out/disable the individual per-item controls, or leave them active alongside it? Jackson's answer: leave them active — it's purely a shortcut, not a lock.

**How to apply:** next design pass should build the hybrid (hide/disable nothing, cart-level "Add all to project" alongside the existing per-item option) rather than picking one of the 3 original concepts outright. Related: multi-select handling for items with mixed project-assignment state is covered separately in [[project_projects_multiselect_and_spatial_search]].

## Real V1 scope confirmed by Ryan (relaying Asya/Yordan), Design Sync 2026-11-23 1pm MST

Read in full via Granola transcript, meeting id `28e32381-f9ac-4e40-90ec-f7af6ea08dcb`. This is Ryan's "Projects Lite" work — the real engineering-bound V1 of the project-at-checkout mechanic this file has been exploring. Note: the transcript auto-captions Yordan as "Jorgen" in this section — same person, not a new stakeholder.

**Real V1 mechanic, confirmed**: a persistent project-bar affordance appears somewhere up top when ordering a new tasking or exploring archive imagery (several entry options exist in "the first lane" for this). As long as that bar stays visible/attached (i.e. the user doesn't close it or navigate somewhere that drops it), it persists through the whole flow into checkout. At add-to-cart time, if that project bar is active, the item gets grouped into that project automatically; items added without it stay ungrouped, and the two can coexist in the same cart. **The cart UI reflects this by accordion-grouping items under their project** when one or more project bars were active during that session — directly matches and extends this file's earlier hybrid-concept thinking, now with real scope attached.

**Confirmed, genuinely new constraint for V1 — no per-item edit/remove-from-project in the cart.** If a user wants an item added without its project association, the only path is: remove the item, then re-add it without the project bar active. This is narrower than the "leave per-item controls active alongside the bulk shortcut" stance Jackson and Ryan converged on above — worth flagging if that richer interaction is still wanted, since V1 as scoped doesn't support it.

**No in-progress/delivery-status UI in V1.** Per Asya/Yordan's stated philosophy (Ryan relaying): "build the flow, then we'll enhance it" — there's deliberately no UI for an order's in-progress or delivering status anywhere in this flow. Items simply appear as layers in the project once the imagery actually delivers (and only if the project still exists at that point) — nothing shown before that moment.

**Recurring orders**: new instances/occurrences stemming from a recurring order keep flowing into the same project automatically for as long as the recurrence stays live. No grouping UI for these recurrence-driven additions in V1 either — they're added as flat layers, not visually nested/indented (an indent-based grouping concept had been sketched into Ryan's mocks but is being removed as not in scope for this pass).

**Container/layout decision, separate thread same meeting**: Ryan + Asya landed on a **right-side, single-column, mobile-style drawer layout** for this (and the related Drive asset-preview panel, see [[project_skyfi_drive_asset_preview]]) as the most flexible container — partly driven by a new requirement Asya surfaced that this same panel needs to support 3D content and base-map contexts too, not just flat 2D previews.

**Scope framing**: this V1 (bare-bones project-bar + grouping + no edit/no status-UI) is explicitly what's targeted by end of year; Asya is separately writing up additional V2/nice-to-have stories for everything beyond it. Ryan's stated motivation for prioritizing even this minimal version: "getting the flow built, like being able to order from a project, will be pretty big and it'll solidify Project's future hopefully a little bit more."

**How to apply**: this is Ryan/Asya/Yordan's build, not a Jackson design task as of this sync — no action item assigned to Jackson here, logged for context since it directly confirms and narrows the hybrid direction this file proposed on 11/4. If Jackson picks up related design work, the real constraint to design around is the no-edit/remove-in-cart limitation and the complete absence of status UI — both narrower than what might otherwise be assumed from the 11/4 concepts alone.
