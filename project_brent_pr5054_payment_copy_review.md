---
name: project-brent-pr5054-payment-copy-review
description: 12/21 Brent asked Jackson and Daniel to review copy in skyfi-web PR 5054 (sub-org default payment method status text); my feedback and open follow-ups
metadata:
  type: project
---

Brent (eng) posted PR #5054 in #dev-internal on 2026-12-21 ("fix(payments): clearer message when an inherited default does not apply", SFEC-2787, branch SFEC-2787-inherited-ineligible-copy, reviewers atanas-balevsky and dbikovski). It rewrites the `inheritedIneligible` / `inheritedIneligibleFrom` status strings in `DefaultPaymentMethodTab.tsx` into `paidFrom` and `refused` variants for a sub-org whose parent default can't pay. He tagged Daniel and Jackson for a copy and design review. Only strings, no Figma.

**My feedback given to Jackson (not posted anywhere):** "orders that do not name a payment method" is awkward (say "placed without a payment method selected"); "refused" is harsh and unclear (use "declined" or "can't be placed"); "does not apply" still gives no reason (add "no budget or shared card of its own" in the refused case); the paid-from variant has no next step; strings are about 35 words; if only these two change, the sibling "none" strings become inconsistent, so do one pass. The only failing E2E check was the project lifecycle spec, looks unrelated.

**Why:** Jackson owns design review for UI copy; keeps wording consistent with the Pro glossary ([[project_pro_gating_pattern_audit]]).
**How to apply:** if Jackson wants to reply to Brent, draft it in his casual Slack voice (see [[feedback_jackson_voice_writing]]) and let him post it. No reply sent as of 12/22.
