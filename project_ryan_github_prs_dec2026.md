---
name: ryan-github-prs-dec2026
description: "Ryan's Dec 2026 GitHub PRs (Mapview styles, Constellation raw-hex audit) and the design follow-ups they imply"
metadata:
  node_type: memory
  type: project
  originSessionId: 2853a05d-41bf-4266-bff1-f1d99e5eb885
  modified: 2026-12-07T14:59:31.514Z
---

Ryan and Jackson work in GitHub under the `optisense` org. PRs below are authored by `arnaudinskyfi` (assumed to be Ryan; not confirmed in the repos). Jackson's handle is `jacksonjewett-skyfi`.

**optisense/figma-plugins PR #4: "Add five detailed map styles to Mapview"** (opened 2026-12-05)
- Adds Streets, Outdoors, Standard (3D), Day, Night to Light/Dark/Satellite in the SkyFi Mapview Figma plugin, driven by one `STYLE_PRESETS` table in `src/ui/mapbox/styles.ts`.
- Standard (3D) exports via GL canvas capture because the Static Images API rejects it. Labels/Transit disable on Standard.
- Jackson approved it on 2026-12-07 without testing. Purpose: mockups where the map is the subject read as a real map instead of a muted backdrop.

**optisense/Constellation-Audit PR #25 / issue #24: Constellation raw hex audit (2026-11-25)**
- Issue #24 is tagged `owner:design`, open in Backlog. PR #25 shows closed Dec 4 (merge not confirmed). It adds audit CSVs and scan scripts under `figma-audits/2026-11-25-raw-hex/`.
- Findings: 60 of 1,802 published components still have raw hex (1,034 occurrences, 107 unique hexes). 1,625 icon paints were already bound to `text/fg` on Nov 25.
- Design follow-up: bind the exact-match hexes first (`#E4E4E7` → `border/border`, `#09090B` → `text/fg`, `#FFFFFF` → `background/bg`), then rerun the scan.
- Held until other issues resolve: raw black `#000000` waits on #1 (primary.fg mismatch). The "muted (custom)" tokens wait on #7/#21, shadow colors on #13, and the Rowan gold gradient on #10.
- Not yet read: the PR #25 file diff, and issues #1, #7, #13.

**Why:** Ryan is adding design bits to GitHub and asking Jackson to review or approve; the audit is the design system's token-cleanup backlog.

**How to apply:** For Constellation color/token work, start from issue #24's exact-match list and check #1/#7/#13 before binding anything else. See [[project_design_system_audit]] and [[reference_design_system_colors]].
