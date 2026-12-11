---
name: feedback-figma-instance-append-and-font-load
description: "Figma plugin-API gotchas: you cannot appendChild anything into a node nested inside a component instance at any depth, getRangeFontName can throw 'Cannot unwrap symbol' where getStyledTextSegments works fine, and even loadFontAsync(node.fontName) itself can throw the same error even when segments look uniform — fix is hardcoding the known family/style"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: a630411b-8ae7-4aa6-9567-aea8e328711c
  modified: 2026-11-04T14:57:46.786Z
---

Hit both while building per-item receipt overlays on a real library card component ([[project_rowan_projects_phase2_prd]]).

## Cannot append into anything inside an instance, at any depth
Tried `someDeeplyNestedFrame.appendChild(newBadge)` where `someDeeplyNestedFrame` (e.g. an "Info" frame several levels down) was itself a descendant of a component INSTANCE, not the instance's own root. Threw:

```
Cannot move node. New parent is an instance or is inside of an instance
```

This is broader than the already-known rule "you can't edit a remote component's structure" — it applies to **any** instance (even a fully local, non-remote one you created yourself), and to **any depth** of nesting inside it, not just the instance's direct children.

**Fix:** never try to inject a new node anywhere inside an instance's tree. Instead, create the new content (badge, label, overlay, whatever) as a sibling at the nearest ancestor that is *not* an instance and *not* inside one — often the containing list/stack frame — then position it with `layoutPositioning = 'ABSOLUTE'` and manually-computed coordinates (derived from the target instance's own `x`/`y`/`width`/`height`) to visually sit where you want. This is the same technique already used for corner-badge overlays elsewhere in this project; the difference here is realizing it's not optional when the target lives inside *any* instance, local or remote.

## `getRangeFontName` can throw where `getStyledTextSegments` works fine
`textNode.getRangeFontName(0, 1)` threw `"Cannot unwrap symbol"` on a text node that was otherwise completely normal — non-empty characters, not mixed, no unusual properties. The exact same node immediately answered correctly via:

```js
textNode.getStyledTextSegments(['fontName'])[0].fontName
```

Root cause not identified — possibly some internal representation edge case `getRangeFontName` doesn't handle that the segments API does.

**Fix, as a standing default:** prefer `node.getStyledTextSegments(['fontName'])[0].fontName` over `node.getRangeFontName(0, 1)` whenever loading a text node's current font before editing it (the canonical load-font-before-mutating-text recipe). No observed downside to always using the segments form instead.

## Update 2026-11-04: even `node.fontName` itself (the plain property, not `getRangeFontName`) can throw "Cannot unwrap symbol" in `loadFontAsync`
Hit several times building [[project_collection_orchestration]]'s button labels ("Apply to All (12)", "Use Vantor — $950.00", etc.) — `figma.loadFontAsync(textNode.fontName)` threw `Cannot unwrap symbol` on nodes where `textNode.fontName === figma.mixed` returned `true`, **even though `getStyledTextSegments(['fontName'])` showed only one segment with a uniform font** (i.e. the text wasn't actually visually mixed-font, just internally flagged as mixed for some other reason — possibly stray zero-width/invisible characters or a property other than fontName itself varying).

**Fix that reliably worked**: don't read the font from the node at all before loading it. Instead hardcode the known family/style explicitly, e.g. `await figma.loadFontAsync({ family: 'Inter', style: 'Semi Bold' })`, using whatever `getStyledTextSegments` reported as the (uniform) font for that text style elsewhere in the file. Once loaded this way, `.characters =` writes and `setProperties` calls on the same node succeed normally. This is a stronger fix than the segments-API fix above — use it whenever `getStyledTextSegments` and `node.fontName` disagree, or whenever `loadFontAsync(node.fontName)` throws even after trying the segments form.

Also compounds with [[feedback_figma_script_atomic_rollback]]: a thrown font-load error doesn't just fail that one line, it rolls back the entire script's other changes too — always re-check state after hitting this error, don't assume the rest of a multi-step script applied.
