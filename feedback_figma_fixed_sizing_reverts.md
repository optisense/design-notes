---
name: feedback-figma-fixed-sizing-reverts
description: "A frame's primaryAxisSizingMode='FIXED' silently stops being enforced after later text/content edits elsewhere in its subtree, even when a same-script read reports it as still FIXED — always re-apply the fixed-size+clip fix as the last step of any script touching that subtree"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: a630411b-8ae7-4aa6-9567-aea8e328711c
  modified: 2026-10-06T15:31:14.276Z
---

Hit 3 times in one session building the Individual→Org "Billing Merged" card ([[project_individual_to_org_transition]]): a Body frame was deliberately set to a fixed, clipped height (`resize(560,731)`, `primaryAxisSizingMode='FIXED'`, `counterAxisSizingMode='FIXED'`, `clipsContent=true`) to simulate an internally-scrollable panel under a fixed header/footer. After later, seemingly-unrelated `use_figma` calls that only edited text content or reordered children elsewhere inside the same card (never touching the Body node's sizing properties directly), the Body's height silently ballooned back up to its full unclipped content height — in one case even though a fresh read in that same later script reported `body.primaryAxisSizingMode` as still `'FIXED'`. Root cause not identified — reads can show FIXED while the live rendered/measured height is not actually fixed.

**Why this matters:** if you trust a single read of `primaryAxisSizingMode` as proof the sizing is still locked, you'll ship a visibly broken (overflowing/uncentered) card. The symptom only shows up visually (card height grows, recentering math goes stale) — it does not throw an error.

**How to apply:** treat any `FIXED`+`clipsContent` sizing lock on an auto-layout frame as fragile to *any* later edit inside its subtree, not just edits to that frame itself. Re-apply the full fix as the unconditional last step of every subsequent script that touches content anywhere inside that card, not just the ones that look sizing-related:

```js
body.resize(560, 731);
body.primaryAxisSizingMode = 'FIXED';
body.counterAxisSizingMode = 'FIXED';
body.clipsContent = true;
card.primaryAxisSizingMode = 'AUTO'; // card hugs around the now-fixed body
card.x = 440;
card.y = Math.round((1024 - card.height) / 2); // recenter in the screen
```

Don't skip this because the edit "only changed a text node" or "only reordered children" — that's exactly the kind of edit that triggered the regression here. Always re-screenshot after, don't trust a metadata read alone to confirm the fix held.
