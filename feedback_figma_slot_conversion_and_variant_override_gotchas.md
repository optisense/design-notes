---
name: feedback-figma-slot-conversion-and-variant-override-gotchas
description: Figma gotchas from the 12/16 Item Card build: frames must be converted to slots by hand, instance children can't be added outside slots, variant swaps reset text/icon overrides, cloned variants lose property bindings
metadata:
  type: feedback
---

Learned building the Order Detail item card set ([[project_order_detail_item_card_components]]). Extends [[feedback_figma_gotchas_hub]] and [[feedback_figma_swapcomponent_and_slot_gotchas]].

- **You cannot add or remove children inside an instance unless the container is a real SLOT** ("New parent is an instance or inside of an instance"). The plugin API here has no `createSlot`, so a plain frame (e.g. History `Entries`, Progress `Steps`) must be converted by Jackson in the Figma UI. Converting renames the layer `Entries2`/`Steps2` and leaves the OLD slot property behind, so delete the stale prop and rename the new one with `editComponentProperty({name})`; instance overrides survive the conversion. A SLOT prop with no matching node (e.g. old `Actions`) is dead weight, delete it.
- **Changing a variant State on an instance resets text and icon overrides** (different variant = different node ids). Set State first, then re-set labels and swap icons; copy icon main components from a known-correct instance (`getMainComponentAsync` then `swapComponent`).
- **Cloning a variant inside a component set loses `componentPropertyReferences`** (the Cancelled step's subtext was no longer bound to Show Subtext). After cloning a variant, re-bind visibility/text refs by property key.
- **Setting `componentPropertyReferences = {}` on a node can throw** and a failed clone-based script may roll back silently; build new text nodes with the style/fill copied instead of cloning bound text.
- **Screenshots sent in the same message as a `use_figma` call can render stale** (taken before the edit lands). Take the screenshot in a later turn.
- **Stroke bug recurs after `resize()` on Lucide instances**: set vector strokeWeight to 2*size/24 right away; audit every icon instance in the section after building.
- **A lone text node containing only a space collapses to width 0** in auto-layout; use right padding on a wrapper instead.

**Why:** each cost a failed or wrong render during the Item Card build. **How to apply:** check these before scripting edits on component instances, especially anything that adds rows or switches variants.
