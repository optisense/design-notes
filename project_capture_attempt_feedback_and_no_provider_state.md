---
name: project-capture-attempt-feedback-and-no-provider-state
description: "Capture attempt feedback PRD (draft, Yordan/Ryan) + the \"no providers available\" card/footer error design in Tasking Revamp"
metadata:
  node_type: memory
  type: project
  originSessionId: cab769dc-0539-405e-9467-32bcfde434dc
  modified: 2026-12-14T16:38:45.935Z
---

**Capture attempt feedback PRD** (Confluence PROD space, page 2639265799, SFEC-4277 / PD-983): PM Yordan Vasilev, designer Ryan Arnaudin, Jackson is a Helper. Status as of 12/14/2026: DRAFT, no approvals, 15 open inline comments (mostly Ryan's 12/7 design/edge-case proposals). Ryan pushed back in #product-internal 12/14 that it is not "in grooming". Model: 5 standard states (No schedule info, Attempt scheduled, In progress, Captured, Attempt missed + reason), mapped from provider values via Mission Control config, "report, don't predict". Ryan's open concerns: overlap with Domino's tracker "Captured" step, three stacked progress panels, AOI vs UTC timezone, mobile out of scope.

**No-providers error state** (separate from the PRD, from #development-frontend thread 12/2-12/3, ticket SFEC-4369): restricted providers are now dropped by Mission Control, so some AOIs show zero providers. Wording must not hint at restrictions. Daniel liked "No providers available for this area" from Jackson's Figma. Dariel: add to cart must be impossible, so footer must show something. Ryan wanted a blocking footer error replacing the price (existing "Can't add to cart" pattern, red if blocking); Jackson was unsure, then agreed both are needed: card explains why, footer blocks.

**Figma work (Tasking Revamp, fileKey bBUEu096HKrihoFFhLKBl3):** frame 3446:16079 updated 12/14 with footer "Can't add to cart" / "No providers available for this area.", resize-links row hidden, sidebar fit to 1024px. A v2 clone (3447:11923) sits below it and can be deleted. The footer is the real Cart/Add to Cart Footer "Blocking Error" variant (token-bound red).

**Why:** Ryan's review comment on the Updated Expected Provider Card was the trigger.
**How to apply:** when touching this card/footer, keep card and footer wording identical, keep recovery links on the card only, and use the real footer variant rather than custom frames. Related: [[feedback-new-frames-for-iterations]], [[project-point-based-tasking]].
