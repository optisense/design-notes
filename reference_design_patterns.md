---
name: reference-design-patterns
description: "SkyFi 'Patterns' Confluence doc (page 2460942337, Ryan, first draft) — fixed header/footer panels, drill-in vs. modal-on-modal, confirmation proportionality, RBAC show/disable/hide, empty states, Rowan table rules"
metadata: 
  node_type: memory
  type: reference
  originSessionId: 0c44ad4c-207a-4d22-8624-1f3c7f65d3d4
  modified: 2026-10-05T15:20:39.382Z
---

Source: "Patterns" (Confluence PD space, page `2460942337`, published 2026-09-23, point of contact Ryan Arnaudin, status "first draft for feedback" as of 2026-10-02). Short, non-exhaustive guidelines for recurring interaction patterns — explicitly defaults, not hard rules ("if you have a good reason to break one, say why in design review"). Grows into its own page per-pattern once detailed enough.

## Fixed headers/footers in panels — resolves the open task-bar-layout question
This directly answers the gap Ryan explicitly invited Jackson to help define, see [[reference_skyfi_design_process]]'s "Task-bar / panel-organism layout convention" entry (2026-09-16) — it's now written down:
- Header and footer **stay fixed** (title/context on top, primary actions on bottom) — "the panel's skeleton."
- Content **scrolls underneath**, on a lower z-level than header/footer.
- Show an edge shadow **only when content actually overflows** — this is the same dynamic overflow-reveal shadow behavior already tracked in [[reference_design_system_spacing_shadow]], now written as the official rule rather than just a Ryan/Bogdan demo. Points to a new dedicated **"Elevation"** Confluence page (`2459598852`, not yet read into memory) for the shadow mechanics.
- **Projects is the reference build** to copy this pattern from.

## Edit in a drill-in view, not a modal on a modal
Never open a modal from inside another modal. When editing something from inside a modal/review step, slide to a focused edit view (right-to-left) with a **Back** action returning to the prior state. Reasoning given: stacked modals clutter the screen and put unrelated actions close together (example given: "Save and revalidate" next to "Send invitations"), which makes mistakes more likely.

## Keep confirmations proportional
Match confirmation strength to the action's actual risk. **Don't stack confirmations** — if a later step already confirms (e.g. checkout already shows assignment + payment), don't add another confirm before it; same for toast-on-toast. **Do confirm destructive actions**, especially where the control sits close to something done often and/or has no undo (example given: removing a cart item).

## RBAC: show, disable, or hide based on permissions
- End-user features a user can't use: stay **visible but disabled**, with a short message saying why + who can help ("Contact your admin").
- Admin-only/sensitive features: **hidden** entirely from non-admins (use judgment).
- **Rowan follows the same rules** — when acting for a user, it can only do what that user can do, and explains blocked actions the same way.
This matches, word-for-word in spirit, what's already built into [[project_rowan_admin_settings]]'s Customizer (827) RBAC messaging (visible-disabled for end-users, hidden for admin-only) — this doc now makes that the house-wide default, not just a Rowan-specific call Ryan made in that 1:1.

## Empty states
- Start from the real **Feedback/Empty State** component in Constellation (node `911-174`) — don't build one-off.
- Put the next action *inside* the empty state next to the message, not relying on a button elsewhere on the screen.
- Say what's missing + what the user can do, in **sentence case** (cross-references the Content Design Guidelines page, `2153316368` — see [[reference_design_system_typography]]'s copy-casing note).
- Every new list/table/panel ships with empty **and error** states designed at handoff — engineering will ask for them, so they need to already be in the Figma file.

## Tables in Rowan responses
Rules for keeping dynamic (1-10+ column, unpredictable-content) Rowan tables readable at ~720px chat width — text styles are the `Rowan/Table` styles in [[reference_design_system_typography]]:
- Fixed, uniform column width, ~200-240px max, no resizing.
- **Wrap, don't truncate** — long content wraps down, nothing gets hidden.
- Show a partial column at the edge (~3.1-3.2 columns visible) plus a chevron, signaling the table scrolls.
- First column always semibold-emphasized — the front end enforces this and overrides any bold in Rowan's own markdown.
- Keep cell content short; if a cell needs a full sentence, it should be a list instead — explicitly "an instruction to the LLM, not just a style rule."
- **Structured/repeating tables** (e.g. collection-orchestration results with highlighted rows, add-to-cart, likelihood colors) render as real components from structured data, not markdown — this whole rule set doesn't apply to those. Relevant to [[project_table_primitive_build]] and [[project_rowan_tasking_recommendation_cards]].

## Open questions (per the doc itself, unresolved)
A simple confirmation matrix — which actions get no confirm, an inline confirm, or a full dialog — is called out as not yet defined.

How to apply: treat this as the live source for these specific interaction questions going forward (panel layout, modal-vs-drill-in, confirmation strength, RBAC visibility, empty states, Rowan tables) rather than re-deriving them ad hoc or re-asking Ryan — but since it's marked "first draft for feedback," expect it to keep moving and re-check before treating an edge case as settled.
