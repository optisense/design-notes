---
name: constellation-audit-20261222
description: "12/22 session on optisense/Constellation-Audit issues: what was done, what is waiting on Ryan, and what needs a Figma publish"
metadata:
  node_type: memory
  type: project
  originSessionId: 8f48e921-9dbf-4e6d-bad0-f64351c76d1e
  modified: 2026-12-22T17:17:10.761Z
---

Worked through Constellation-Audit issues on 2026-12-22 (GitHub comments posted under jacksonjewett-skyfi; Figma edits in Constellation file `Wp2S9zsRL4Xkc6l0G4oqjd`, all UNPUBLISHED). Related: [[project_data_table_page_variant_review_20261222]], [[feedback_ask_before_constellation_changes]].

**Done**
- #61 closed (not planned), #16 closed (completed, two leftover Alert drifts noted in the comment: size lg vs code md, no `promoteProvider` variant).
- #52: fixed 12 icon strokes (8 in Cart/Item Mosaic, 4 stuck ones: breadcrumb minus/chevron-right to 1, Mobile Tasking clocks to 1.5). Versions "Before/Icon stroke fix round 2". Still open: outline-strokes decision (C/A/E) and Iconography docs.
- #59 batch 1: exact-name relinks (Overlays/Menu text/fg, text/fg error; Orders/Item Card/Mosaic green fg + text/fg; Native Select Regular/Medium text style; 4 Intersection icons in Cart/Item). IONIcon bindings look fixed. Batch 2 (Dialog family rebuild, ICEYE WL, Rowan/Header, Heatmap steps) needs decisions.
- #37: toast shadow decided `md` (Jackson). Figma + Elevation page (v10, stale open question removed) agree. Code still `xl` (Chakra default, ToastTheme.ts does not override); suggested fix posted on #30.
- Data Table: deleted hidden `Header/Title` from Embedded and Page (Ryan agreed). Jackson had to post the Figma thread reply himself (no Figma comment-post tool).

**Waiting on Ryan (asked on GitHub 12/22; paused until he replies)**
- #63: rename `colors/classificationUse/U` (code syntax is `classificationUse.U`, 0 bindings) options 1/2/3. Held edits: scopes on gold 250/550 + description on `spacing/0` (reworded: "Zero spacing. Use to explicitly remove a gap or padding.").
- #59: yes to relink 3 old (WebApp)/(SkyFi) text styles (values identical to Weight/Size twins); scope Overlays/Dialog family rebuild.
- #34: recommendation posted. Input (Chakra) -> Forms/Input and SkyFi Input Field -> Forms/Field are layered, not duplicates; `tabs` survives (Disclosure/Tabs); Atoms/Stepper basis for Disclosure/Steps, retire Chakra imports. Jackson: disregard anything in Sandbox.
- #13: proposed Light `shadow/*` key/ring color #000000 -> #18181b (12 variables, alphas kept); affects all Shadows/* styles incl. Data Table Page (md) and toasts. Waiting on Ryan go.

**Needs a Figma publish (Jackson or Ryan):** #52 strokes, #59 batch 1 and the earlier 12/16 + 12/21 relinks, Data Table Header/Title deletion.

**Other:** PR #64 (docs drift, closes #60) open and mergeable. #24 raw hex: mostly gated by #1/#7/#10/#13/#28; little unblocked left (Orders/Item Card white surfaces to `bg panel` was the only candidate, skipped as low value).
