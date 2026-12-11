---
name: project-recurring-orders-designs
description: "Recurring orders sources (PRD, epics, Figma frames) and the Staging Orders/Order Card/Recurrence component; original June designs vs later Sept explorations, decision pending"
metadata:
  node_type: memory
  type: project
  originSessionId: 25dc1107-f031-48da-8052-58e5f5475222
  modified: 2026-12-10T22:42:59.522Z
---

**Docs (Atlassian, optisense.atlassian.net):** PRD: Recurring Orders V2 (Confluence PROD page 2095939586, PM Yordan, designer Dominic, eng lead Alex Shulman, Jun 25 2026), OnePager: Recurring Orders v2 (2052587536), original Recurring orders PRD (181436417). Jira: SFEC-4148 `[Patrios] Recurring orders enablement` (Epic, Blocked; Make This Recurring in cart, standard/custom/specific-date schedules, each recurrence = new order with its own number, Recurring filter in My Orders, cancel next or all future, schedule edit planned later, budget pays per order, ATAK view-only; links PD-976 and the PRD), RWN-428 Recurring orders in Rowan (Blocked, mirrors web flow SFEC-2458, related bugs RWN-624 to 629), RWN-581, SFEC-263 (done). SIP rule: say Patrios only, never the customer entity.

**Figma (Tasking Revamp file `bBUEu096HKrihoFFhLKBl3`, page "Recurring Orders (June 8 2026)", page id 342:8913):**
- ORIGINAL June frames: My Orders - Order Details `417:20837`, Cancelling next recurrence `443:25802` (and `427:22791`). Block shows: Recurrence period with an Edit link, Next order date (or Captured), ONE link ("View Original Tasking" or "View Latest Order"), "+$200.00 per recurrence", red "Delete Recurrence" link.
- LATER explorations (SFEC-3269, section "SFEC - 3269 : Sept 1 2026" `2900:984`, frames `2900:841`, `2900:1267`, `2900:985`; earlier version `551:446`): adds a 4-link row (Original Tasking, Previous Recurrence, Next Recurrence, Most Recent Tasking, greyed ends, sticky says make nav links persistent) and the wording "Delete Recurring Order".

**Staging component (DeV14owQKvNZY4rz0tRkCo, My Orders page):** `Orders/Order Card/Recurrence` set `2427:2528`, 724 wide, Position=Default/First/Last, Show Edit + Show Navigation booleans, text props Period/Next Order Date/Price, unmodified Buttons/Button Link instances, disabled links at 40% opacity (library button has no disabled state). Built 2026-12-10 from the Sept explorations by mistake of mixing sources: Jackson said the nav row is not in the ORIGINAL designs.

**Open decision (asked, not answered):** (1) revert to the original June version (single View Original Tasking / View Latest Order link, drop First/Last variants) or (2) keep the Sept explorations. Do not assume which; ask. Code (`OrderRecurrence.tsx`) only has period, next date, "+cost", and a Cancel Recurrence button (no Edit, no nav).

**Why:** the first build followed code, the second followed explorations without flagging that they were later than the originals. **How to apply:** when a design file has dated sections, say which version each element comes from before building, and ask which is the source of truth. See [[project_my_orders_audit]].
