---
name: feedback-figma-clone-wrong-page
description: "In a multi-page Figma file, .clone() places the new node on whatever page is currently set as figma.currentPage — NOT the source node's own page — if they differ; always derive the current-page target from the source node's own parent chain before cloning"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: a630411b-8ae7-4aa6-9567-aea8e328711c
  modified: 2026-10-07T13:39:25.872Z
---

Hit in a `use_figma` script working in "Rowan in Commercial" (`iMCMHXCIhInH1D1DEb0bYu`), a file with multiple pages. The script called `figma.setCurrentPageAsync(await figma.getNodeByIdAsync('0:1'))` out of habit (a page id that had worked in other, single-relevant-page files), then `sourceNode.clone()` where `sourceNode` actually lived on a *different* page (`151:24652`, "🗂️ Explorations and Studies"). The clone was created successfully with no error — but it landed on page `'0:1'` (a totally unrelated page, "🟢 Initial Release (Aug 18 v1) · 🔵 ESRI Milestone"), not on the source node's real page. Confirmed by checking `clone.parent.name` afterward.

**Why this is dangerous:** there's no error or warning. The clone is created, looks right in an isolated screenshot, and reports a real node id — everything looks successful. The only symptom is that the work becomes literally unreachable from where a human would look for it (the user said "I'm not seeing it" after being told the correct-sounding location). This happened **three times in one session** before being caught, because each new `use_figma` call independently re-asserted the same wrong page id.

**Root cause:** `.clone()` appends the new node as a sibling of the original *within whatever Figma considers the current page at the time of the call* when the plugin's page context doesn't match the original's real page — not necessarily as a true sibling of the original node itself. (`figma.currentPage` is a global, script-wide setting; it doesn't automatically track which page a specific node you're operating on actually belongs to.)

**Fix, and the standing rule going forward:** before calling `.clone()` (or creating any new top-level node meant to sit near an existing one) in a file that has more than one page, derive the target page from the **source node's own parent chain** — walk `node.parent` upward until you hit a node with `type === 'PAGE'` — rather than reusing a page id from memory or from a different part of the same conversation. If a clone ever turns out to be "missing," check `clone.parent.name` / `.id` first before assuming the content itself is wrong; the fix is `correctPage.appendChild(clone)` followed by resetting `x`/`y` (cross-page `appendChild` does not preserve meaningful coordinates).

**Generalizes to:** any multi-page file, not just this one. Never hardcode a page id across different scripts/sessions without re-verifying it against the specific node you're about to touch.

**Recurred, 2026-10-06, same project, despite already being logged here.** Hit it a second time while building the per-item receipts mockup in the Projects file ([[project_rowan_projects_phase2_prd]]) — called `original.clone()` without first setting the current page to the source node's own page. Confirms this isn't a one-off: the instinct to skip the explicit page-derivation step before `.clone()` keeps recurring even with the rule known. **Treat this as a mandatory pre-clone checklist item, not a "remember if it comes up" gotcha**: every single `.clone()` call on an existing node, in any file that might have more than one page, must be immediately preceded in the same script by:
```js
let page = sourceNode.parent;
while (page && page.type !== 'PAGE') page = page.parent;
await figma.setCurrentPageAsync(page);
```
Do this even when you're fairly sure the file only has one relevant page — the cost of checking is near-zero and the cost of a silently-misplaced clone is a confusing round trip for the user ("I'm not seeing it").
