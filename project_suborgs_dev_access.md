---
name: project-suborgs-dev-access
description: Status of getting Jackson a working dev-environment org account to test the Sub-Orgs/RBAC feature
metadata: 
  node_type: memory
  type: project
  originSessionId: 4cec16cf-8db8-4684-aec0-39e0002e3806
  modified: 2026-08-25T18:19:55.280Z
---

As of 2026-08-25, Jackson cannot yet access the Sub-Orgs/RBAC feature on the dev site because his dev account isn't attached to an org. He already created a second dev profile, `jackson+1@skyfi.com`, intending it as an org account, but it's stuck in "pending"/unverified status.

Dom (eng) took the action item to reach out to **Alex** (and possibly others) to either verify/attach that `jackson+1@skyfi.com` account to an org, or clarify whether Jackson needs a fresh org-specific dev account (Dom's own pattern is `dominic+dev-sub-org@...`).

**Why:** Blocks Jackson from hands-on testing of the live sub-orgs flows (budget allocation, role assignment, etc.) while he reviews the Figma designs ([[project_rbac_suborgs_figma]], [[project_suborgs_context]]).

**How to apply:** If this hasn't been resolved by the time it comes up again, the fallback is to post directly in #dev-commercial per [[reference_skyfi_dev_contacts]]. Also separately unresolved: whether Jackson has been added to the **production** SkyFi org (Dom asked; Jackson believed so but wasn't fully certain).
