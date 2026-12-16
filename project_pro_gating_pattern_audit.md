---
name: project-pro-gating-pattern-audit
description: "Pro tier gating pattern audit (12/16): Figma file with comparison tables + 5 design directions, proposed Usage Meter component, what the app/code gates today, open questions for Ryan"
metadata:
  node_type: memory
  type: project
  originSessionId: 64b36dd1-c971-4183-ab9f-19031244e024
  modified: 2026-12-16T18:11:04.198Z
---

Started 2026-12-16 after Ryan's 12/14 Design Sync ("Forward look": Pro pattern audit is open design work during the holiday slowdown; he said go ahead, or talk to a PM). Context: Aspeya/Mike's 4-tier proposal (Free, Pro, Team, Enterprise), limits still "Proposed", prices out of scope, Aspeya wants tier rationale before the holidays.

**Where the work lives:** Figma file `sGvX4z81eAtL2JCuTEGcWX` (SkyFi Pro), page "2027 Updates" (`58:690`). Frame `61:442` = Table A (pattern comparison) + Table B (13 gating moments from translation.json), built from Constellation Data Table. Frame `66:588` = five design directions (usage meter, limit reached, locked feature, upgrade prompt, request upgrade). Proposed `Feedback/Usage Meter` (Default / Approaching limit / At limit) is a LOCAL component on the "❖ Components" page (`65:611`), not in Constellation.

**Key findings:** the app already gates a lot (Saved AOIs cap 5, watch 1 AOI, recurring orders 1, open data 1/day, org invites, Rowan free prompts tooltip, Pro-only Automatic Ordering and Delivery Settings) but only warns AT the limit. Constellation has no usage meter (old Progress Bar deprecated, no replacement), no locked state, no upgrade prompt. Automatic Ordering and Watch AOIs are Pro-gated in code but missing from the pricing compare table. Copy drifts ("limit reached" vs "Maximum limit hit"; "Enterprise Pro" collides with new Enterprise tier). Rowan free-prompt tooltip embeds an upgrade link, which the Tooltip component forbids. Strings show copy not UI; where-it-appears is inferred from key names.

**Gotchas hit:** Data Table instance has no title layer; header fill is per cell so a row gap leaves stripes; `Semibold/XLarge` style key failed to import (Regular/Small failed once then worked); Figma screenshots can lag a change; instance fill bar override of a SCALE-constrained child is not allowed (set bar % in the component instead); canvases flip to FIXED height after changing parent layoutMode, re-set HUG.

**Not done / open:** no Free-account walk of the live app (only a Pro org account available); dark-mode and Rowan-surface versions not checked; usage meter not reviewed by Ryan; questions list for Ryan drafted in chat (what is built and where, ownership, meter vs Alert, tooltip vs popover, hide vs disable, shared AI meter, request-upgrade flow, rebrand colors).

**How to apply:** continue from these frames rather than rebuilding; follow [[reference_design_patterns]] (RBAC show/disable, no modal-on-modal, proportional confirmations), [[feedback_never_use_deprecated_design_assets]], and Ryan's rule orange = workaround, red = blocking ([[project_alerts_toasts_chakra3_alignment]]).

**Rowan in Commercial findings (12/16)** (file `iMCMHXCIhInH1D1DEb0bYu`): Rowan already has (a) `Card — Limits (Tokens/Messages/Tokens + Reset Date)` in the Customizer and Memory Settings pages: "Limits / Usage limits that apply to your plan / Current plan: PRO / Tokens this cycle 182K of 500K / Resets date", healthy state only, gold bar (node `2678:10102`); (b) `Locked / Upsell Panel` (lock + "Custom API endpoints are an Enterprise feature" + Contact Sales, node `2490:24570`) with Ryan's tier-agnostic "request access" copy options; (c) composer over-limit state (error border, counter from 90% of the char limit, Send disabled with a reason tooltip, helper line; node `3269:15246`), (d) assistant-message explanation for org-blocked memory ("Your organization turned off memory. Contact your administrator", frame `2673:35040`), (e) dark announcement banner for "free until Oct 15" promos (`812:26822`). Directions 1 and 3 were adjusted to match; direction 4 composer at-limit state not mocked yet (needs dark surface). Open: tokens vs messages as the Rowan unit, 80% (meter) vs 90% (composer counter) thresholds, gold vs neutral healthy bar.

**Alert action button fix (12/16):** `Feedback/Alert` and `Alert Inline` actions are a plain `ActionTrigger` frame (not a Buttons/Button instance), outline with a faint stroke, nearly invisible on tinted fills. In the design directions it is overridden per instance to `background/bg inverted` fill + `text/fg inverted` label, no stroke; on tall Alerts padding set to 2 (height 24, matches title line); Inline alerts set to center alignment. Worth raising with Ryan as a library fix (use a real Button instance or give the action a solid variant).

**CORRECTION (12/16, supersedes the alert action fix above):** Jackson wants alert/toast action buttons to follow the Constellation library exactly. The library's own `Feedback/Toast` (node `5321:42321` in the Constellation file) and `Feedback/Alert` both use a plain outline `ActionTrigger` frame (white-outline on solid toast colors, faint outline on Subtle alerts). My solid-black override was reverted; actions now match the library (fills/strokes/label copied from the main component, 32px on Alert, 24px on Alert Inline). Only the center alignment on Inline alerts was kept. Do not restyle the action; if visibility on Subtle tints is a problem, change the variant (Toast, or Alert Surface/Outline) or raise it with Ryan as a library issue.

**Final alert style (12/16):** Jackson rejected the Solid Warning variant. Limit-reached alerts (direction 2, direction 5 member, two Limits cards) are back on Subtle, with the action button stroke bound to `text/fg warning`. Other alert actions stay at the library default.
