---
name: project-segmented-control-stroke-debate
description: "Segmented Control contrast-fix: Ryan's stroke/radius debate resolved to option I; I (Default) + K (Inverted) now actually implemented as a Style variant on the live Constellation components, pending #design-internal heads-up + publish"
metadata: 
  node_type: memory
  type: project
  originSessionId: 4af29214-9245-414f-9677-ec607cad2f51
  modified: 2026-10-23T15:06:05.570Z
---

Ryan left feedback on a Figma comment thread questioning the Segmented Control Track's stroke: it's the exact same color as the fill, set to "inside," making it visually and functionally equivalent to no stroke — Jackson's question was why keep a stroke you can't see at all. Ryan's reply clarified the real mechanism: the measure tool reports a 2px gap, but because of the invisible same-color stroke, the actual visual gap is 3px — which throws off the corner-radius nesting (8px outer track radius → 6px inner item radius assumes a 2px gap; with the real 3px gap, 8−3=5, a 1px mismatch).

**Found the real exploration this was about**: `.Segmented Control (contrast fix comparison, 10/21)` (Figma file `DeV14owQKvNZY4rz0tRkCo`, "❖ [Staging] Constellation Explorations", node `1271:571`) — an 11-option (A through K) side-by-side comparison of Track background/stroke treatments, each rendered on both Primary and Secondary backgrounds. The specific option under debate was **F — "Emphasized bg + stroke (default)"** (`1273:1168`).

**Verified directly on the live nodes, not assumed**:
- **F's Track** (`I1273:1172;3529:5865`): fill and stroke are the *exact same RGB value* (`{0.894, 0.894, 0.906}`), `strokeAlign: INSIDE`, `strokeWeight: 1`, slot padding **3px** — confirming Ryan's "3px gap" claim precisely. Corner radius: Track 8, Item 6 → true gap 3px means 8−3=5 ≠ 6, a real 1px mismatch exactly as described.
- **Published live component** (`❖ Constellation Library`, `Wp2S9zsRL4Xkc6l0G4oqjd`, `Forms/Segmented Control` at `3529:5863`): at the time of the debate had no stroke on the Selected item, but its Track used a flat `background/bg.subtle` fill — barely distinguishable from surrounding page backgrounds. This flat-bg contrast problem is what the whole A–K comparison was actually solving (see implementation below).

**Resolution — option I, plus K as a second variant**: `I — "Emphasized bg alone, no stroke"` (`1273:1291`) has zero strokes, Track fill `background/bg.emphasized`, genuine 2px gap (8−2=6 radius math correct by construction). `K — "Fully inverted dark track, light selected pill"` (`1276:1188`) uses Track fill `background/bg.inverted` with unselected-label color `text/fg.invertedSecondary`, also no stroke. Both use tokens that already existed in the system — no new colors needed. On 2026-10-22, Jackson decided **both ship**: I replaces the broken default Track treatment, K becomes a second selectable "Inverted" style — not three options with the old broken default kept around.

## Implementation, 2026-10-22 — built directly in ❖ Constellation Library

Checked the actual process first: pulled the real "Design System Updates · Contributing to Constellation" Confluence doc (PD space, page `2053079045`) rather than trusting memory's prior summary of it — see [[feedback_constellation_publish_workflow]] for the full publishing-rules table now captured there. This change matches the **"New variant (exploratory or larger)"** row (built in Staging first, which is exactly what the A-K comparison was) — review gate is "quick peer review before it moves in," then build the real variant inside Constellation and swap Staging instances after. Jackson confirmed review was done ("we are all set go ahead") before any live-file edits.

**What got built, in `Wp2S9zsRL4Xkc6l0G4oqjd`, Forms page (`23:190`):**
- **`Forms/Segmented Control`** (was a single standalone COMPONENT, `3529:5863`, no variants at all) converted via `figma.combineAsVariants()` into a COMPONENT_SET (`4285:41547`) with a new `Style: Default | Inverted` property. The **original node ID `3529:5863` was preserved** as the Default variant — confirmed via a live consumer instance's `mainComponentId` still resolving correctly post-conversion, so nothing orphaned. Default's Track fill fixed from `background/bg.subtle` → `background/bg.emphasized` (the actual I fix). Inverted is new, Track fill → `background/bg.inverted`.
- **`Forms/Segmented Control Item`** (already a COMPONENT_SET, `3529:5823`, with `State: Default|Hover|Selected|Disabled`) got the same `Style: Default|Inverted` property crossed with State — full 8-variant matrix, no gaps. Default-style variants unchanged. Inverted-style: unselected label/icon → `text/fg.inverted secondary (custom)` (Default state) or `text/fg.inverted` (Hover state, brightens instead of the light-track's bg-lightening hover pattern, since there's no "elevated dark surface" token in the system to fabricate one from); Selected and Disabled are byte-identical to their Default-style counterparts (white pill / muted-gray-on-either-track look the same in both I and K per the actual screenshots, confirmed before building, not assumed).
- Both components got new one-sentence descriptions (no build history, per the checklist) documenting the Style property.

**Two real bugs caught before calling it done:**
1. `.clone()` on the Item component's variant masters silently drops `componentPropertyReferences` on TEXT nodes — the cloned Label text nodes lost their binding to the `Label#321:15` TEXT property, so instances rendered the generic default "Segment" instead of the overridden "Segment 1"/"Segment 2" even though the property's *stored value* still read correctly. Caught via screenshot, not assumed fixed. See [[feedback_figma_clone_drops_text_property_refs]].
2. Setting `.description` via the Plugin API silently HTML-escapes apostrophes (`'` → `&#39;`), stored that way, not just a display artifact. Rewrote both descriptions to avoid apostrophes entirely rather than fight the escaping. See [[feedback_figma_description_apostrophe_escaping]].

**Still open, Jackson's call, not done**: per the publishing-rules table, every publish needs a **heads-up in #design-internal first** (this changes the default look of every existing Segmented Control instance in the product — not a quiet add), then **publish with a clear note**, then **swap the Staging exploration's own A-K comparison instances** to reference the new real Constellation variants rather than their one-off local builds. None of that has happened yet as of this entry.

**How to apply**: if this comes up again, the component is already built and verified correct (both variants screenshot-matched against the approved I/K explorations) — the remaining work is process (Slack heads-up, publish, Staging swap), not design or build work. Don't re-debate the stroke question or rebuild the variants from scratch.

## Real bug found and fixed, 2026-10-23: icon color missed in the Inverted style
Ryan flagged it in a Figma comment thread on `Forms/Segmented Control Item` (component_set `3529:5823`): "I think the dark version needs the inverted text color on the icon, right?" — he didn't fix it himself since he wasn't sure of the intent.

**Verified directly on the live nodes, not assumed**: the label text and icon vector stroke are bound to *different* variables on the two unselected Inverted-style variants:
- **State=Default, Style=Inverted** (`4283:382`): label correctly bound to `text/fg inverted secondary (custom)` (`#d4d4d8`); icon vector stroke still bound to `text/fg muted` (`#52525b`, the *light-style* dark-gray token) — unchanged from the Default style, clearly a miss when the Inverted style was built (see the implementation section above — the writeup there said "unselected label/icon → ..." implying both were meant to move together, but only the label actually did).
- **State=Hover, Style=Inverted** (`4283:387`): label correctly bound to `text/fg inverted` (`#fafafa`); icon vector stroke same miss, still on `text/fg muted`.
- **Selected and Disabled states confirmed NOT bugged** — those are intentionally identical between Default and Inverted styles (white pill / muted gray reads the same on either track), matching what was already verified by screenshot when the component was first built.

**Fixed**: rebound each icon vector's stroke paint to the same variable as its sibling label, using `figma.variables.setBoundVariableForPaint(oldPaint, 'color', labelVar)` then reassigning `vector.strokes = [newPaint]` — plain `node.setBoundVariable('strokes', ...)` throws (`"fills and strokes variable bindings must be set on paints directly"`); the paint object itself needs the binding, not the node. Verified by screenshot on the real assembled `Forms/Segmented Control` (`Style=Inverted` master, node `4284:386`): the unselected segment's icon now renders light/visible against the dark track, matching the label.

**How to apply**: if a future Style variant (or any new state) gets added to this component, check that *every* themed sub-element (label, icon, any other colored child) gets rebound together — a partial rebind where only the text updates is an easy, silent miss since nothing errors, it just looks subtly wrong against a dark background. The `setBoundVariableForPaint` + reassign recipe above is the correct pattern for binding a variable to an existing stroke/fill paint on a vector in this API.
