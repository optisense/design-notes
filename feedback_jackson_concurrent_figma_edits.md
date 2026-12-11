---
name: feedback-jackson-concurrent-figma-edits
description: "Jackson edits the same Figma file live while Claude is working in it; when asked to read an edit and replicate it elsewhere, diff actual style properties (font size/weight/style/color), not just surface text, and fix obvious typos rather than mirroring them"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 336d9920-fac6-4165-8e5f-a6db68e0d1b4
  modified: 2026-11-10T18:23:33.069Z
---

In [[project_mosaic_ordering_prd]], Jackson made manual edits directly in the Figma file (a footer component) while/after I'd built it, then said "I made some text edits... please understand and apply to the other [matching footer on another screen]."

**First attempt was wrong**, twice, in the same direction: I compared `characters` (the literal text string) between the two footers and assumed that was the whole edit — missed that he'd also changed `textStyleId`/`fontSize` on several nodes (downsized "Covered"/"Overlap" rows and the title line to smaller real styles), because I only read `.characters` and didn't check `.textStyleId`/`.fontSize`/`.fontName` on every text node. Had to be corrected twice ("no you didn't get it correct... I adjusted the text style sizes").

**How to apply:** when asked to "understand an edit and apply it elsewhere," pull full style info (`fontSize`, `fontName`, `textStyleId` → resolved style name, `fills`, `letterSpacing`) for every text node in the edited region, not just `.characters` — diff on all of it against what you last built, since Jackson edits size/weight/color at least as often as wording. Also: one of his edits contained an apparent typo ("Mosiac" for "Mosaic") — I corrected the spelling when propagating rather than mirroring the typo verbatim, and flagged the correction in chat rather than silently guessing. That was the right call; a literal-mirror approach would have propagated the mistake to a second screen.
