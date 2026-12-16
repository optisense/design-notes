---
name: reference-skyfi-mock-testing-orders
description: "Where the SkyFi mock-provider docs live and Jackson's dev test-order setup status (12/15/2026)"
metadata:
  node_type: memory
  type: reference
  originSessionId: e5279231-e399-4eb5-be30-eae7f9b24fba
  modified: 2026-12-15T20:11:54.609Z
---

Docs for placing test orders without real providers (Confluence, optisense.atlassian.net):
- "Making Purchases Internally for Testing": https://optisense.atlassian.net/wiki/x/CQCnkQ (decision order dev / open data / demo+mock / prod)
- "How To Use The Mocks": https://optisense.atlassian.net/wiki/x/BYCmjQ (mock panel, AOIs, payment simulator, Airflow DAGs)
- Per-provider AOI files: GitHub optisense/skyfi-automation-e2e-tests, src/data (must order the provider's AOI unmodified or mock 400s)

Status 12/15/2026: Jackson asked Brent to set `is_demo_account = true` on their user plus Airflow access; Jackson said "sounds like Brent completed this" (not independently confirmed). First dev test order was a Vantor archive order via the payment simulator; Airflow login/VPN access was still unclear at last check.

Local copies: ~/Downloads/skyfi-test-images/ has three free Sentinel-2 prod images (NWT, Canada) and vantor-aoi.json.

**Why:** Jackson's dev orders weren't completing; cause is the mock needs manual Airflow triggers, simulator payment, and the demo flag.
**How to apply:** if Jackson reports a stuck dev order, check status vs. the doc's troubleshooting table (PROVIDER_PENDING = more status_check runs; Vantor archive 3, Planet tasking 5). SkyFi MCP only reaches prod, not dev.
