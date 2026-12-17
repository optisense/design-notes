---
name: project-skyfi-pro-2027-tier-plan
description: "Aspeya/Mike's SkyFi Pro 2027 tier plan (sheet updated 12/14, deck 12/10): Free/Pro/Team/Enterprise limits, what is new, add-ons, at-limit policy, what is parked (Rowan caps)"
metadata:
  node_type: memory
  type: project
  originSessionId: 64b36dd1-c971-4183-ab9f-19031244e024
  modified: 2026-12-16T19:41:16.594Z
---

Source: Google Sheet "SkyFi Pro feature list" (`11o3GybE4WtcUDVzEX8AjEgKf4u7_BYDdaupn6iowJBo`, tab "Tiers at a glance", updated 12/14) and deck "SkyFi plans for 2027" (`1rPfIjLz_OsPHAIPMgPtP7whvR9i2HRn-lsZMoQ0bmSs`, 12/10 review). The Claude summary artifact only rendered "Dashboard" via the read tool, so the sheet and deck are the usable sources. Plan is a PROPOSAL; prices were still being decided 14 Dec.

**Tiers:** Free; Pro $49/mo or $490/yr, 1 user (old $20 Pro replaced); Team $79 per user/mo, 2 to 15 users, self-serve; Enterprise rep-sold $30K to $75K/yr; Government licence separate. No free orgs: orgs start on Team with a 30-day trial, then go read-only (members keep buying on their own accounts). Current free orgs keep org features during a pilot (decided 18 Dec follow-up). Pro trial (14 days) already live.

**Free limits (proposed):** 10 saved AOIs, 1 active Watch, 1 active recurring order, cap on total Project layers (10 to 20, leaning), 10 open data orders/month (today 1/day), API+MCP 250/day, bulk upload 10 AOIs/month, AI-backed search 10/month, STAC rate-limited, small WMTS allowance later. Existing holdings are kept ("nobody loses what they hold today"). **Pro:** unlimited saved AOIs/Watches/recurring/Projects, 150 open data/month, API+MCP 10,000/day, in-app auto delivery to S3/GCS/Azure (moved from Team), WMTS, orchestration 25 AOIs, bulk upload 500, Drive 25 GB kept instant. **Team:** shared budget, per-user spend limits, roles, shared Projects and comments, pooled limits. **Enterprise:** sub-orgs, invoicing, success manager and SLA, approvals, audit export, SSO (planned).

**NOT capped at launch: Rowan messages (parked 11 Dec).** Build cap infrastructure, log messages, revisit in 8 to 12 weeks. Priority support also parked. Analytics (NDVI etc.) stay pay per order.

**At-limit policy:** warn at 80%, then Free = upgrade prompt, Pro/Team = top-up or upgrade (Team: or rep call), Enterprise = overage on invoice. Guardrails: no limit ever blocks a paid purchase; Free open data has a monthly allowance. Free accounts cannot buy add-ons. Team prompt also triggers on team signals (2+ buyers on one company domain). Self-serve add-on cap $150/mo. "Measure first: enforce only what we can count."

**Add-ons (none built yet):** unlimited open data ($400/mo, $3,990/yr), longer Drive retention ($15/mo per 250 GB), SSO, extra seats; later: open data packs, WMTS packs, success manager for Team.

**New things needing design:** Drive (inventory, Phase 2 storage/restore), shared Projects and comments, spend-by-project report, bulk AOI upload, compare captures, adjust GeoTIFF, AI-backed search, MCP for teams (shared keys, usage per member), per-user budget alerts, org usage report, audit export, order approval, org 30-day trial and read-only states.

**How to apply:** my first Pro designs used old numbers (5 saved areas, 25 Rowan prompts/month); those examples need updating to this plan. See [[project_pro_gating_pattern_audit]].
