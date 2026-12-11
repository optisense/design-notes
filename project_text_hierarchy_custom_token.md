---
name: project-text-hierarchy-custom-token
description: "Built the new mid-tier text color token Ryan asked for (text/fg muted (custom), between Secondary/fg-muted and Tertiary/fg-subtle) — real Figma variable creation gotchas hit and fixed: can't add a variable to a remote library collection, and a stale-render bug on a bound fill/stroke"
metadata: 
  node_type: memory
  type: project
  originSessionId: c20e1b0d-5e59-4c49-8f71-b6ce39b3da76
  modified: 2026-09-24T19:12:52.318Z
---

Built 2026-09-24, directly following Ryan's ask in [[project_ryan_jackson_20260924]] ("Text Color Styles" section): add a mid-point between Secondary (`text/fg muted`) and Tertiary (`text/fg subtle`) for a better contrast hierarchy, tagged "custom" since it's not yet synced with engineering.

## Real current values read directly (Rowan-in-Commercial, `iMCMHXCIhInH1D1DEb0bYu`)
- `text/fg` (Primary): Light `colors/black` (0.035), Dark `colors/gray/50` (0.980)
- `text/fg muted` (Secondary): Light `colors/gray/600` (0.322), Dark `colors/gray/400` (0.631)
- `text/fg subtle` (Tertiary): Light `colors/gray/400` (0.631), Dark `colors/gray/500` (0.443)
- `text/fg understated (custom)` (pre-existing, "Alternative secondary text"): Light `colors/gray/700` (0.247), **Dark `colors/gray/400` (0.631) — identical to Secondary in Dark mode**, i.e. it currently does nothing distinct there. Left alone rather than repurposed — description implies other consumers, unknown risk to touch it.

**Where the new midpoint sits**: in Dark mode there's no named gray step between 400 (Muted) and 500 (Subtle) — real custom value needed, computed midpoint `rgb(0.537, 0.537, 0.573)`. In Light mode there's an actual unused gap: Muted uses gray/600, Subtle jumps to gray/400, skipping gray/500 (`0.443`) entirely — so Light mode binds to the real existing `colors/gray/500` primitive, no invented color needed there.

## Gotcha #1: cannot create a new variable inside an imported/remote library collection
First attempt called `figma.variables.createVariable(name, remoteCollection, 'COLOR')` passing the **imported** Constellation "Semantic Tokens" collection object (the same one `text/fg`/`text/fg muted`/etc. live in). No error was thrown, and the variable could even be read back and applied successfully within the same session — but Jackson's Figma **Variables panel showed "No variables created in this file"**. Root cause, confirmed directly: `getLocalVariableCollectionsAsync()` returned zero collections, while `getLocalVariablesAsync()` returned the new variable with `variableCollectionId` pointing at the **remote** collection's id — an orphaned variable attached to a collection that isn't actually local to the file, which Figma's UI has no way to display. **You cannot inject a new variable into someone else's published/remote library collection from a consuming file** — full stop, even though the API doesn't error.

**Fix**: deleted the broken orphaned variable, created a real local collection first (`figma.variables.createVariableCollection(name)`, then `renameMode`/`addMode` for Light/Dark — same pattern as the pre-existing `Table Row Highlight` local collection precedent in [[project_table_primitive_build]]), and created the real variable under *that*. Resulting real local collection: **`Text Hierarchy (Custom)`** (`VariableCollectionId:1803:9438`, modes `Light`/`Dark`), variable **`text/fg muted (custom)`** (`VariableID:1803:9439`).

## Gotcha #2 (expected, already documented elsewhere, hit again): a new local collection needs its own explicit mode override
Same lesson as [[project_table_primitive_build]]'s `Table Row Highlight` collection and this project's own Correction #6 — setting explicit Dark mode on a frame for the Semantic Tokens collection does **not** cascade to a different local collection; each collection needs its own explicit override wherever it's consumed. Missed this on the first apply (text rendered using the Light-mode value, `0.443`, inside an otherwise-dark card) — fixed by adding the explicit Dark override for `Text Hierarchy (Custom)` on the relevant frames.

## Gotcha #3, new: a bound fill can be correctly bound and still render stale/wrong until force-refreshed
Applying the token to 4 stacked card copies in a "Muted Stroke" experiment frame (`1788:11418`), 3 of the 4 rendered correctly but the first (`1788:11527`) rendered the label and icon as near-black despite `topLabel.fills[0].boundVariables` correctly showing the right variable id, and despite setting the explicit Dark override both on the wrapper and directly on that card. Not a binding or mode problem at all — a genuine **stale render**. **Fix that worked**: toggle the fill off (`node.fills = []`), then to an obvious placeholder color, then to the real bound paint — forces Figma to actually recompute rather than trust a cached value. Same family as this project's other "toggle a property to force recompute" gotchas (itemSpacing/padding toggles used earlier in the session), just the first time seen specifically on a **fill/stroke binding** rather than layout. Worth trying this toggle trick first if a bound color ever visually looks wrong despite the binding itself checking out correct.

## Where it's been applied so far
Tertiary (Top Label + its icon) across **Default/Hover/Disabled** states — explicitly **not** Active, per Jackson's instruction (Active already has its own deliberate white/near-black text treatment unrelated to this hierarchy):
- Rowan-in-Commercial review wrapper (`1674:9537`): both `Project Card — Non-Rowan (Gray) States` (`1673:9544`) and `Rowan/Project Card (real variants)` (`1674:9512`).
- The "Muted Stroke" experiment frame (`1788:11418`, 4 stacked card copies) — all four.
- Suggestion and the Message Block CTA were **not** touched — neither has a tertiary-tier label (Suggestion is single-line, CTA is a single button label), so this hierarchy doesn't apply to them.
- **Not yet applied to the Staging masters** (`DeV14owQKvNZY4rz0tRkCo`) — this build only happened in Rowan-in-Commercial so far.

## Verified
Built a 4-line comparison swatch (Primary/Secondary/NEW mid-tier/Tertiary) in both Light and Dark side by side — clean, visually distinct 4-step ramp in both modes, no redundancy with either neighbor. New Dark value computed at ~5.8:1 contrast against the standard near-black Rowan background — clears WCAG AA with real margin, unlike the `fg subtle` (0.443, ~3.3:1) it replaces for this role.

## Still open
- Not yet applied to Staging's masters — Rowan-in-Commercial and Staging still have separate, independently-maintained copies of this whole card family (see [[project_gray_card_hover_pattern]] Correction #4) — same gap applies here.
- Not yet promoted to the real published Constellation Library — this is explicitly a file-local, "custom"-tagged experiment per Ryan's own framing, not meant to be treated as settled/synced with engineering yet.
- Haven't tried the alternative option Ryan floated (brightening the existing `text/fg understated (custom)` instead) — went straight with the new-token path since it was the lower-risk option (no chance of disturbing whatever else `understated` is already used for).
