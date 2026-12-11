---
name: feedback-figma-screenshot-and-variable-resolution
description: "Figma API gotchas found while auditing Icon Button hover states (2026-10-13) — get_screenshot returning degenerate 1x1 images, multi-hop variable alias resolution, flaky opacity writes"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: d37e5629-943e-4f6d-8fe8-7186dabb89c2
  modified: 2026-10-13T13:38:44.022Z
---

Three Figma plugin/REST API gotchas hit while verifying hover-state color fixes on [[project_design_system_audit]]'s Icon Button build (Staging file `DeV14owQKvNZY4rz0tRkCo`).

## get_screenshot returns a degenerate 1×1 image for nodes repositioned far from the existing content bounds
Moved two component instances to an arbitrary empty spot far outside the rest of the page's content (e.g. `x:1200, y:0`, when everything else lives roughly within `x:0-850, y:0-650`) in order to screenshot them in isolation. `get_screenshot` returned `{"width":1,"height":1,"original_width":36,"original_height":36}` — node data (fills, strokes, bound variables, dimensions) was confirmed completely correct via a direct script read, but the rendered PNG was degenerate, reproducing across multiple calls, with/without `contentsOnly:true`, and across a range of `maxDimension` values.

**Fix:** reposition the node to just outside (or adjacent to) the page's *existing* occupied bounds instead of an arbitrary far-away point — e.g. `y:600` right below the last real grid row, rather than `y:700` or `x:1200`. The exact boundary wasn't isolated, but staying within roughly the same magnitude as the page's existing content bounds reliably produced a correct screenshot; going further out reliably did not.

**How to apply:** when isolating a node for a screenshot-only check, move it to a position adjacent to already-rendering content, not to a "safely out of the way" far corner — the far corner is exactly what breaks the screenshot tool. Re-verify render success before trusting a 1×1 result as "there's nothing here" — it can mean the position broke rendering, not that the node is actually empty.

## Resolving a bound color variable can require walking multiple alias hops
Attempted to read a bound variable's color by calling `figma.variables.importVariableByKeyAsync(key)` and reading `valuesByMode[mode]` directly, assuming it would be a raw `{r,g,b,a}`. For a semantic token like `theme/brand/button`, the value at that hop was itself another `{type:'VARIABLE_ALIAS', id}` pointing at a primitive (`colors/brand primary (consumer prod)/900`) in a *different* collection — passing that alias object straight into a fill's `color` field threw `Property "fills" failed validation: Required value missing at [0].color.r`.

**Fix:** walk the chain — check if `valuesByMode[mode]` is itself a `VARIABLE_ALIAS`; if so, `getVariableByIdAsync` that id and repeat, until a real `{r,g,b,a}` is reached. A small loop (cap ~6-8 hops) handles this generically:
```js
async function resolveColor(key) {
  let current = await figma.variables.importVariableByKeyAsync(key);
  for (let i = 0; i < 8; i++) {
    const modes = Object.keys(current.valuesByMode);
    const val = current.valuesByMode[modes[0]];
    if (val?.type === 'VARIABLE_ALIAS') { current = await figma.variables.getVariableByIdAsync(val.id); }
    else return { varId: (await figma.variables.importVariableByKeyAsync(key)).id, color: { r: val.r, g: val.g, b: val.b } };
  }
}
```
**How to apply:** never assume a single `importVariableByKeyAsync` call resolves straight to a usable RGB — semantic tokens routinely alias through 1-2 more hops into a primitives collection. Always walk the chain before using the value in a `fills`/`strokes` assignment.

## A freshly-set fill `opacity` can silently not persist on the first write
Set a fill's `opacity` to `0.8` as part of constructing a brand-new fill object (`{type:'SOLID', opacity:0.8, color:{...}, boundVariables:{...}}`) and assigned it via `node.fills = [fill]`. A later, independent `getNodeByIdAsync` re-fetch of the same node showed `opacity:1` — the write hadn't stuck, with no error at write time. Re-running the exact same assignment a second time (nothing else changed) and re-reading immediately afterward showed the correct `opacity: 0.800000011920929`.

**How to apply:** after setting a fill/stroke's `opacity` (as opposed to just its `color`), re-fetch the node fresh and confirm the value actually landed before relying on it — don't trust the absence of a thrown error as proof the write persisted. If a re-read shows the old value, simply re-applying the same write a second time has been sufficient to fix it (root cause not isolated — possibly related to the same live-multi-editor / stale-node-cache class of issue documented elsewhere in this project, e.g. [[feedback_figma_live_collab_edit_conflict]], rather than being opacity-specific).
