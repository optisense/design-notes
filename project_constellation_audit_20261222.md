---
name: constellation-audit-20261222
description: "12/22 session on optisense/Constellation-Audit issues: what was done, what is waiting on Ryan, and what needs a Figma publish"
metadata:
  node_type: memory
  type: project
  originSessionId: 8f48e921-9dbf-4e6d-bad0-f64351c76d1e
  modified: 2026-12-28T15:55:16.139Z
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

**Ryan replied 12/22 ~18:29 and Jackson said start the edits (done 12/22 PM, all UNPUBLISHED; Figma versions "Before: Audit #63/#59/#13 approved edits" and "Audit #63/#59/#13 approved edits (unpublished)"):**
- #63 (Ryan: option 2 now, then 1 when eng ready): renamed `colors/classificationUse/U` to `colors/classification/unclassified`, code syntax kept `classificationUse.U`; gold 250/550 scopes set to ALL_FILLS + STROKE_COLOR; `spacing/0` description added. Later: eng renames code token (only `colors.ts`, `ClassificationBanner.tsx`; leave translation keys), then update code syntax.
- #59 (Ryan: relink all three old styles, same rule for `(Skyfi)` and `Bold (WebApp)/2XLarge` only if values match exactly, scope Dialog family together first): relinked 5 overrides on Filters, 18 on Date and Time, 1 AOI/Widget to local `Weight/Size` styles (values matched). The sources (`Disclosure/Section Header`, `Forms/Segmented Control Item`) already used local styles; the old ones were instance overrides. `Bold (WebApp)/2XLarge` not found on Filters/Date and Time/Map/Rowan/Settings/Data and Analytics/Cart/Archive, so not relinked (may be in Sandbox/Quarantine/Chakra imports). Dialog family scoping still to do.
- #13 (Ryan: go on 12 Light values, leave unpublished, he will look): set Light key/ring color of shadow xs to 2xl to `#18181b`, alphas kept. `shadow/2xl key color` was an alias to `colors/blackAlpha/300` (shared with two other tokens), so it was de-aliased to raw 16%; primitive untouched.
- #34: (superseded 12/22 20:38 UTC, see 12/23 section.) PR #64 still waiting on Jackson's approval.
- #65 (Ryan, 12/22): Order Icon Archive is gray, teal now means Mosaic only (`theme/teal/teal muted`). Correction: Mosaic is teal, not blue. Order list row for Mosaic still open.

**12/23 follow-up (Ryan = GitHub `arnaudinskyfi`; Jackson = `jacksonjewett-skyfi`):**
- Ryan replied 12/22 20:38 UTC on #34: go with all three recommendations (keep Input+Field, `tabs` survives, Atoms/Stepper basis), **the Steps rebuild is Jackson's**, and check usage in OTHER files before deprecating anything (library counts only cover the library).
- Ryan reviewed #63 and found one leftover: `colors/classification/unclassified` was still all scopes. Fixed 12/23: set to `ALL_FILLS` + `STROKE_COLOR` (matches gold 250/550), code syntax unchanged, unpublished. Figma versions "Before: Audit #63 unclassified scope fix" / "Audit #63 unclassified scope fix (unpublished)". Comment posted on #63. Needs Ryan's publish.
- No Ryan reply yet on #37 toast `md` / code `xl` (see #30), #52 round 2, #59 since 12/16.
- #34 cross-file usage check: NOT doable via Figma API (reads one file at a time). Figma Library Analytics is the real source, but Jackson has no analytics icon (plan or role). Options were: ask Ryan, or give me consumer file links to scan. **Jackson chose to skip #34 for now** (no Steps rebuild, no deprecations started). Do not deprecate `Chakra Tabs`/`Chakra Tab`/`horizontal nav tabs`/`Steps Wizard` sets until the cross-file check is done.
