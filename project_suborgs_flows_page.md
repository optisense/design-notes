---
name: project-suborgs-flows-page
description: "Design understanding of the Sub-Orgs product/UX flow page (org creation, switching, budget, invites, orders-on-behalf) — distinct from the RBAC permissions page in the same file"
metadata: 
  node_type: memory
  type: project
  originSessionId: 4cec16cf-8db8-4684-aec0-39e0002e3806
  modified: 2026-08-31T17:17:25.031Z
---

Figma file `NI6O4PqZLJfqHnGRgcpVSD` ("Sub-Organizations"), page `1:2` ("🟢 👉 Selected v1 Sub-Orgs Designs") — this is the **product/UX flow layer** for Sub-Orgs: org creation, switching, budget mechanics, invites-as-flows, orders-on-behalf. Distinct from the **permissions layer** on page `2608:21663` ("Selected RBAC v1 Designs" — see [[project_rbac_suborgs_figma]]), though they share the same "Invite New User ⌄" dropdown and User Management screen as a common anchor point. Read/synthesized 2026-08-31 at Jackson's request ("I want to learn more about the sub orgs flows").

**Why:** Gives full context for any future work touching org creation, switching, budgeting, or invite flows — this is the layer SFEC-3117 ([[project_sfec3117_csv_bulk_invite]]) plugs into.

## Sub-org creation: one wizard, two entity types
"Create a Sub-Organization" (`53:19130` Team path, `53:23518` Subsidiary path, `1499:47756` final page) opens with a Team-vs-Subsidiary toggle:
- **Team** (`53:19130`) — members work for the parent company, email at company domain. Light form: name, Domain dropdown (single-level = parent's own domain; subdomain = multi-level e.g. `team.company.com`), Business Unit, Sub-Org Admins, description. No legal fields, no review step — resolves instantly.
- **Subsidiary** (`53:23518`) — members work for a legally distinct subsidiary, different domain. Heavier form: adds **Subsidiary Domain**, **Certificate of Incorporation upload**, **Organization Scale** (employee count). This is *why* subsidiaries need review — they're a new legal entity.

**Subsidiary → Under Review → Locked**: after creation, shows a "Your Sub-Organization Is Under Review" modal (`383:596961`) — can add users but not purchase — then a persistent orange banner + **all fields disabled** on the profile screen (`383:596995`) until review clears. Team-type sub-orgs skip this since there's no new entity to vet.

**Two entry paths**: direct creation (Super Admin, "available to any org on a Pro plan" per sticky `132:34890`) vs. **request-approval** ("My Profile · Request a SubOrg", `24:158026` etc.) — a regular user submits business justification + team size for Super Admin approval.

**Named-customer asks** (sticky `24:153005`): Point72/Rio Tinto/NextEra want direct Super Admin creation; TotalEnergies/Royal Golden Eagle want naming+domain+payment; **Royal Golden Eagle specifically wants nested sub-orgs** — confirmed supported (see below).

## Org Switcher & breadcrumb — 4 states, unlimited nesting
`942:73612` shows the full matrix: (1) `SkyFi 42` no switcher (no sub-org access), (2) `SkyFi 42 ⌄` parent active, (3) `SkyFi42 › Product Team ⌄` sub-org active/bold + parent grayed, (4) `SkyFi42 › Product Team` no chevron — user only has access to this one sub-org, nothing to switch to (confirmed by sticky `1171:82720`).

**Multi-level flyout** (`313:91811`): black flyout, Org → Sub-Orgs list → hovering a sub-org with children cascades a nested flyout (unlimited nesting supported in the design). **Unresolved** (sticky `941:73610`): for deep chains, should the breadcrumb middle-truncate or just show top+bottom levels? Not decided — relevant if this session's SFEC-3117 breadcrumb-truncation work ever needs to handle org paths deeper than 3 segments.

**Data isolation is architectural, not just UI** (sticky `87:18803`): switching context filters dashboard/orders/roster via API-level filtering. Exception: Root Admins are visible in every sub-org's roster; Super Admins only in sub-orgs they personally created — neither occupies a billable seat there.

## User Management & invites
Real "Invite New User ⌄" dropdown (`311:49017`) = **Invite New User** + **Bulk Invite Users** (SFEC-1854, comma-separated emails + one shared "Assign to Sub-Organization" dropdown, defaults to the active org per sticky `1010:61190`). This is the sibling feature SFEC-3117's CSV bulk invite sits alongside (see [[project_sfec3117_csv_bulk_invite]] entry-point work — the "Bulk Invite via CSV" option was added as a third item in this exact dropdown).

Two parallel assignment stories:
- **New user invite**: name/email/title → target sub-org → role (**5-tier hierarchy: Root Admin, Super Admin, Master Admin, Sub-Org Admin, Regular User** — richer than the "3 shipped base roles" noted on the RBAC page, see discrepancy note below) → spending limits (hard/soft threshold + period) → optional geo-restrictions (flagged for Singapore MINDEF specifically) → pre-configured invite email.
- **Existing user → new sub-org** ("Manage Membership", `311:52853`): pick existing user → assign role/permissions for the new context → "You now belong to [Sub-Org]" email → context switching becomes available. Simplest variant (assigning an otherwise-unassigned user, no advanced options) still **TBD** per the sticky.
- **Root Admin invite** — its own variant, framed explicitly as org-wide **backup access**.

**Deactivate User** (`359:71925`): confirm dialog, "cannot be undone... assets acquired as part of a sub-organization will remain with that unit," red Deactivate button. **Revoke Invitation** (`359:68014`) is the pending-invite counterpart. General sticky `533:82793` tags this whole area as "nice-to-have refresh" — not all committed/urgent.

## Budget & credits — prepaid model, two independent balances
Not just a spending-limit governance layer — actual **prepaid credits**: Super Admin buys credits for a target sub-org (bulk discount vs. individual), charged to the master org's payment method; sub-org orders auto-deduct from that balance, no separate payment step.

**Two balances can coexist, independently selectable at checkout** (`132:35164`): cart's payment-method list shows "Organization Budget" *and* "'Product Team' Budget" as separate line items alongside Shared/Personal Card.

**Real edge case already designed** (`98:46696`): if cart total exceeds remaining org budget, that option disables itself inline: *"We're unable to process this transaction using organization budget because the total amount exceeds your remaining budget. Please get in touch with your organization's administrator for an increase, or opt for an alternative payment method to proceed."*

**Open, not designed** (`133:34977`): what the Transactions table shows for sub-orgs — team/sub-org column, sort/filter, paid-vs-awaiting status, invoice download.

### Deeper budget mechanics — page `2049:21320` ("↳ Ongoing Explorations")
Reviewed 2026-08-31. **Note the page name** — this is explicitly the *in-flux* exploration space, one step less final than the "Selected v1 Sub-Orgs Designs" page above; treat details here as more likely to still shift.

**Billing and Payments screen has 3 tabs**, contextual to what level you're viewing from: at the parent-org level they read **"SkyFi Budget" / "User Budgets" / "Shared Credit Card"**; scoped inside a sub-org, the first tab becomes **"[Sub-Org Name] Budget"** (e.g. "Product Team Budget") — same screen shape, same 4-stat-card + progress-bar + action-row + change-log structure, just contextual to whichever org level you're in (`2052:23159`, `2056:25365`, `2056:24012`).

**Stat row** (4 cards + one proportional stacked bar visualizing all of them together): **Available to Spend** (green), **Sub-Org Allocations** (padlock icon — money already pushed down to sub-orgs, locked from this level's own spending), **Spent** (red), **Total Budgeted** (gray, has an info tooltip).

**Four core budget actions**: **Add Funds** (bring money in, e.g. via credit card), **Allocate Funds** (push budget down to a sub-org), **Request Funds** (a sub-org asking its parent for more — inferred from the "Request" activity type in the log), **Return/Recall Funds** (pull unspent budget back up). Button labels/positions shift slightly by level (sub-org view: "Request Funds"/"Return Funds"; parent view: "Allocate Funds"/"Recall Funds") — same 4-action concept, framed from each side of the parent↔child relationship.

**Allocate Funds is multi-target at the parent level** (`2084:100446`/`2084:101337`/`2084:99579`, "Org Budget Multi-allocate"): one modal, multiple rows — each row is an "Allocate to" org dropdown + a `$` amount, with **"+ Add an allocation"** to add more rows and a trash icon to remove one — lets an admin fund several sub-orgs in a single action instead of one at a time. The single-target version (`1840:26357`, "Allocate Budget" — one org dropdown, one amount) is what you get *inside* a specific sub-org's own budget page, allocating further down to *its* children only.

**Budget Change Log** (full audit trail on every budget screen): Created (timestamp), Initiated By (email), **Status** (In Progress / Completed — some movements aren't instant, e.g. an invoice payment), **Activity Details** (Invoice / Return / Adjustment / Allocation / Credit Card / Request — transfers show From→To org), **Amount** (red for outflow, black for inflow).

**Per-user spending limits — separate axis from sub-org allocation.** "User Spending Limit" modal (from the Users table's kebab menu): toggle on/off, "How much can they spend?" (single amount), "How often should this limit reset?" (Never/Weekly/Monthly/Quarterly/Yearly). Backed by a dedicated **"Spending"** table screen (`1788:36542`, sits as its own nav item alongside Orders/Completed Items/Transaction Logs) listing every user: Name, Email, Role, Orders (count, linked), Remaining, Limit, Spent, plus an Export button.

**Real competitor reference pulled directly into the file** (`2496:37290`, "Brex Example" — ties back to the Ramp/Brex/Divvy comparables already noted in [[project_sfec3117_csv_bulk_invite]]): Brex's own spend-limit UI has a control SkyFi's current "User Spending Limit" modal **does not** — *"How much can they exceed this limit?"* as a segmented choice (Hard limit / 5% / 10% / 25% / MAX), i.e. a **soft-overage allowance**, not just a binary on/off hard cap. Worth flagging as a real gap/opportunity: the reference sitting right next to the shipped design is richer than what's built.

**Superseded concept**: "Drop menu allocate budget concept" (`2080:27699`) — an earlier idea that put live per-org allocation amounts inline inside the org-picker dropdown itself (e.g. "Organisation 2 · +$300" shown right in the list). Appears abandoned in favor of the separate dropdown + amount-field pattern that actually shipped in the multi-allocate modal.

## Order on behalf of a sub-org
Admin picks "Order on behalf of" at placement → selects target sub-org → order assigned + charged there. Default rule: if admin is currently in a specific sub-org context, defaults to that; otherwise **no default, forced explicit choice** (same never-silently-guess principle SFEC-3117 follows for Org/Role fields — sticky `1171:82723`).

Has its own **confirm-before-placing dialog** (`208:62072`, "Confirm Assignment": *"These assets will be assigned to [Product Team]."* Cancel/Checkout) — directly analogous to the Confirm & Send dialog built for SFEC-3117.

## Orders table — two competing layouts, undecided
Both live for comparison: **sub-orgs as subtext** (`413:599231`, small gray pills under the user's email, "+2 More" truncation — called "the more scalable solution") vs. **sub-orgs as column** (`313:95388`, dedicated right-hand column, wraps for many memberships). Subtext framed as the safer default; not formally decided.

## Onboarding emails
Three paths: new user (invite → account created pre-configured → lands in assigned sub-org), existing user added to new sub-org (assignment email → acknowledge → "Floating Panel · Welcome" `314:107088` on first landing), Root Admin invite (accept → full org-wide backup access).

## Discrepancy worth reconciling
This page's role list is **5-tier** (Root Admin / Super Admin / Master Admin / Sub-Org Admin / Regular User), while the RBAC page's walkthrough note from Dom says the **live/current build ships only 3 base roles** (Owner, Admin, Member) — see [[project_rbac_suborgs_figma]] "Correction from Dom." Worth asking Dom/Ryan directly whether this 5-tier list here is aspirational/pre-simplification or still live — a real discrepancy between the two pages, not yet resolved.

## Open items worth carrying forward
- Deep-nesting breadcrumb truncation (middle-truncate vs. top+bottom only) — undecided.
- Orders table: subtext vs. column for sub-org tags — undecided.
- Transactions table shape for sub-org billing — open discussion, not designed.
- Simplest "assign existing unassigned user" flow — explicitly TBD.
- 5-tier role list here vs. 3-role RBAC baseline — needs reconciling.
- **Soft-overage spending limit** — Brex's reference UI (segmented Hard limit/5%/10%/25%/MAX) has a control the shipped "User Spending Limit" modal lacks (binary on/off only). Worth raising as a possible gap.

Related memory: [[project_rbac_suborgs_figma]], [[project_suborgs_context]], [[reference_suborgs_docs]], [[project_sfec3117_csv_bulk_invite]]
