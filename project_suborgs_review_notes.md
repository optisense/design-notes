---
name: project-suborgs-review-notes
description: "Jackson's own design-review notes doc (Confluence, 'Orgs + SubOrgs') — opportunities & edge cases from reviewing the RBAC v1 Figma + Dom walkthrough; source for the quick-wins build list"
metadata: 
  node_type: memory
  type: project
  originSessionId: 4cec16cf-8db8-4684-aec0-39e0002e3806
  modified: 2026-08-31T18:26:07.804Z
---

Jackson's own working notes at [Orgs + SubOrgs](https://optisense.atlassian.net/wiki/x/BQDRjQ) (Confluence, in his personal space) — "SubOrgs RBAC — Design Review: Opportunities & Edge Cases," written from reviewing the Sub-Organizations Figma file (RBAC v1) plus the walkthrough with Dominic (eng). Explicitly framed as design-review input, not a finalized spec. Read into this session 2026-08-31 when Jackson asked "did you review these as well?" while scoping quick wins.

**Why:** This is the master list of flagged opportunities/edge cases across the RBAC + Sub-Orgs surface — the source Jackson is pulling "quick win" build candidates from. See [[project_rbac_suborgs_figma]] for the build log as items get picked off this list.

## Full list of flagged items, by section

**Role creation & editing clarity**
- Inherited-role editing is ambiguous: does a child org editing an inherited role **fork** it (that sub-org only) or **mutate** it for everyone using it? More important than the still-open helper-text question on the "allow child orgs to edit role permissions" checkbox — that copy question doesn't matter until fork-vs-mutate is resolved. *(Product question, not a quick build — needs Asya/eng.)*
- Role cards show what's granted ("3 of 8"), not what's missing — a "compare to another role" / diff view when creating a new role would reduce redundant re-toggling. *(Medium lift, new UI concept, not quick.)*

**Assignment at scale + exceptions**
- Bulk Assignment is uniform-only — no path for "apply to most, adjust 2 outliers" without leaving the flow. *(Bigger — new interaction model, not quick.)*
- **Confirm-step transparency** — does the bulk-role confirm show the actual per-user change or just a count? A plain count risks silently downgrading someone. **✅ Built as a quick win 2026-08-31** — see [[project_rbac_suborgs_figma]].

**Inherit Parent Permissions (SFEC-1854)**
- Live vs. one-time inheritance is unclear — does a child's inherited permissions track the parent going forward, or copy once at invite time? The explanatory callout needs to answer this unambiguously. *(Product question, needs Asya/eng before design.)*
- Mild privilege-escalation edge case: the old guardrail (admin can't grant permissions they don't hold) was removed, now just inherent to `org.users.update` — a lesser admin could technically grant permissions above their own. Proposed: a confirmation/warning when granted permissions exceed the grantor's own. *(Real gap, medium lift — needs a warning-dialog design.)*

**Deactivate / Remove / Revoke (SFEC-2686 — already an active ticket)**
- Three destructive paths with similar names (Remove from Sub-Org / Deactivate / Remove & Deactivate) create cognitive load — good candidate for direct feedback since it's already being reworked.
- Last-admin/last-budget-holder gap: is anything stopping removal/deactivation of the last user with budget-management permission in a sub-org? Could leave a sub-org with no one able to manage spend. *(Real gap, not yet checked against the actual flows.)*

**Budget allocation (least design coverage)**
- Cascading allocation risk: what happens on overspend, or when a parent claws back an allocation mid-cycle, from a sub-org that already re-allocated to its own children?
- No rollup view — no screen shows an owner, at a glance, how the parent budget is distributed across the entire sub-org tree.
- *(Both bigger, not yet designed — see [[project_suborgs_flows_page]] for what budget UI does exist.)*

**Other structural notes**
- Org switcher at scale: no stated limit on sub-org count/nesting depth — a NATO-scale deep tree may need search/filter in the switcher rather than a flat flyout list.
- Default Invitation Role (org settings) vs. "Inherit Parent Permissions" (invite flow) both affect a new user's starting permissions — is it clear which wins if both apply?
- Delete Role requires manual reassignment first, blocked otherwise — no combined "reassign all affected users, then delete" guided flow, today it's two separate trips. **Quick-win candidate, in progress.**

## Comparable patterns cited (for design inspiration, not just this doc)
Google Cloud IAM (inherited policy shown explicitly, not silent), Okta/Entra ID (role-to-group assignment, not individual), Entra PIM (justification/approval for elevated grants), Ramp/Brex/Divvy (parent→department→individual budget with rollup + clawback — strongest reference for budget gaps), Snowflake resource monitors (credit caps suspending usage), AWS Organizations/IAM (OU nesting + SCP cascade/override — closest analog for fork-vs-mutate), Palantir Foundry/Gotham (nearest NATO-scale multi-tenant reference, hard to get UX detail on).

## Quick-wins build tracker (picked from this list, 2026-08-31)
1. ✅ Bulk Assignment confirm-step transparency — done, see [[project_rbac_suborgs_figma]].
2. ✅ Delete Role guided reassign-then-delete flow — done, see [[project_rbac_suborgs_figma]].
3. ~~Tri-state header checkbox for partial multi-select~~ — **checked 2026-08-31, already correct, no fix needed.** See [[project_rbac_suborgs_figma]].
4. ✅ Duplicate org-switcher affordance into Org Profile header — done, see [[project_rbac_suborgs_figma]].
5. ✅ Child-org permission checkbox helper text — reviewed 2026-08-31, both versions already existed as an A/B (no new build needed). Recommended the with-helper-text version, but flagged that its copy commits to an unconfirmed fork-vs-mutate answer — see [[project_rbac_suborgs_figma]].

Related memory: [[project_rbac_suborgs_figma]], [[project_suborgs_context]], [[project_suborgs_flows_page]], [[reference_suborgs_docs]]
