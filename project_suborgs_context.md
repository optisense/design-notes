---
name: project-suborgs-context
description: "Business/product context behind Sub-Orgs & RBAC — v2 focus (budget mgmt), target customers, review lens Ozzy wants, monetization backdrop, dev's UI philosophy"
metadata: 
  node_type: memory
  type: project
  originSessionId: 4cec16cf-8db8-4684-aec0-39e0002e3806
  modified: 2026-10-05T15:34:51.728Z
---

From a 2026-08-25 walkthrough call with Dominic (eng) about the Sub-Organizations / RBAC feature ([[project_rbac_suborgs_figma]]). PM is Aspeya Aleksieva ("Asya"); Product Designer on the feature is Ryan Arnaudin. Docs/links: [[reference_suborgs_docs]]. Active CSV bulk-invite sub-project: [[project_sfec3117_csv_bulk_invite]].

## What sub-orgs is actually for
Org accounts create organizational "bubbles" for sharing assets, with a parent org and arbitrarily deep/wide sub-orgs beneath it (no stated limit on count or nesting depth). Target use cases Dom named: internal team splits (finance/marketing-style), and larger government/military customers — e.g. state agencies splitting by department, or a NATO-style structure sharing intel/imagery across member countries. Onboarding a new parent org today is a white-glove process — SkyFi sets up the initial owner, who then builds out sub-orgs and delegates further.

**Why:** Explains why the permission/role model needs to support deep customization (custom roles, per-category permission toggles) rather than a fixed small set — enterprise/government orgs have idiosyncratic structures SkyFi won't know about until onboarding surfaces them.

## v2 focus: budget management
The main thrust of sub-orgs v2 is budgetary management, not just permissions: a parent org has an overall budget, individual user budgets, and shared credit cards; the org owner can allocate portions of the parent budget down to specific sub-orgs.

**How to apply:** When reviewing budget/spending-limit screens (e.g. "Individual Spending Limits" frame in the Figma file), treat this as core v2 scope, not a side feature.

## Review lens Ozzy actually wants (per Dom)
Ozzy's ask ("go through this, find opportunities/confusing things") is **not** expecting deep organizational/enterprise domain expertise from Jackson — Dom was explicit that assuming a NATO- or MoD-level org-structure perspective is an unfair ask without that background. Instead, focus on:
- Role creation/editing clarity — is it obvious to an admin what capabilities a role grants when they create/edit it?
- Assigning roles to many people, and handling exceptions cleanly (e.g. "Analyst 1 & 2 get tasking permissions, Analyst 3 only gets archive orders" — is that painful to configure or not?)
- Budget allocation flow, once test orgs exist to try it with.

**Why:** Keeps review scoped to UX clarity/configuration friction rather than speculative org-structure redesign.

## Monetization backdrop (useful context, not yet decided)
SkyFi rolled back "Pro" paid accounts recently and is rethinking premium strategy — open questions include whether Rowan (AI assistant) should be a paid feature (weakened by the new MCP connector letting users just wire SkyFi into Claude/Gemini directly), and whether asset storage in a "SkyFi Drive"-style workspace should be a paid tier as the product shifts from linear one-off workflows (task → order → analytic) toward a persistent workspace model. Sub-orgs/RBAC is viewed as targeting the larger, likely-paid enterprise customers, so ideas tying org/sub-org structure to paid tiers or project-based permissions are considered fair game for Jackson to raise.

## Dev's UI philosophy for this product (Dom's take)
Stick to tried-and-true UI/interaction patterns for org/role management rather than inventing new ones — geospatial imagery/analytics is already a dense, unfamiliar topic for users, so the surrounding UI shouldn't add novelty on top of that. The map should stay "the star of the show." Dom floated a possible future direction of a glass-pane/depth treatment for menus sitting over the map (evoking a "view from space" feel) as a polish layer to explore later with Jackson and Ryan — explicitly not a near-term priority.

**How to apply:** When proposing UI changes to org/role screens, default to established Constellation patterns; save novel visual-language ideas for a separate future conversation rather than folding them into RBAC review feedback.

## Real evidence of the underlying need — Projects MVP launch deck, 2026-10-05
The Projects launch deck (see [[reference_workspace_projects_design]]) states directly: **enterprise customers were already using sub-organizations as stand-in projects**, mixing access control with day-to-day work, before Projects existed as a real container. That's independent confirmation of the workspace-model shift mentioned in the monetization-backdrop note above — worth revisiting whether some of that sub-org mis-use eases off now that Projects is live in beta (Maritime first use case), rather than assuming it's a permanent Sub-Orgs use case to design around.
