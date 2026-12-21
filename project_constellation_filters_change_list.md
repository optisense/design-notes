---
name: constellation-filters-change-list
description: "12/18 Constellation change list drafted from the Archive filters rebuild: Filters/* section padding + token binding, mismatches vs live app, Pro mockup gaps; nothing applied to Constellation yet, needs Jackson/Ryan approval"
metadata:
  node_type: memory
  type: project
  originSessionId: e1863d4e-0c9c-40cb-b6e5-86c0fb93a7fb
  modified: 2026-12-21T14:47:51.093Z
---

Drafted 2026-12-18 while rebuilding Screen Archive filters (frames `788:6813` Filter Controls (updated 12/18), `790:17084` Filters overlay panel, file JEIDeLGcOeibHPtYAP1vaQ). **Nothing applied to Constellation (Wp2S9zsRL4Xkc6l0G4oqjd).** Per [[feedback_ask_before_constellation_changes]] and [[feedback_constellation_publish_workflow]]: get approval, scoped change in place, publish as one stack with one comment.

**Why the Filters/* components disagree:** built in different passes. Provider/Resolution/Bands/Image Type = root `bg panel` + `border/border`, Section Header `10/12/10/12` raw numbers + content frame `0/16/16/16` raw numbers. Cloud Cover/Off-Nadir = root `bg`, `0/16/0/16` raw, no header/border, Off-Nadir height FIXED 108. Date Range = `bg panel`, only inner pickers bound to `spacing/4`, width 424 not 440, gap 8, no bottom padding. Only Date Range and Select All Links bind spacing vars.

**Code truth (skyfi-web `packages/ui/pages/shared/components/FilterSection.tsx`):** section `pt=2 (8) pb=4 (16)`, bottom border `border`, bg `bg`; title row `px=4 mb=2`; content `px=4`. No 10px. Spacing page says 5/10/15px are off-scale.

**Proposed Constellation changes (pending approval):**
1. Section Header: padding bound to tokens: 8 top (`spacing/2`), 8 gap to content, 16 left/right (`spacing/4`) instead of raw 10/12.
2. Every Filters/* section: same root fill (`bg panel`), bottom `border/border`, header + content frame, section padding 8 top / 16 bottom bound to `spacing/2`/`spacing/4`, width 440, hug height (fix Off-Nadir fixed 108, Date Range 424 wide + no bottom padding).
3. Check Tasking Pass Opportunity Settings (uses Image Type, Date Range, Provider, Resolution inside Scrollable Content gap 16) after publish; Date Range/Cloud/Off-Nadir gain padding there.
4. Content mismatches vs live: Image Type (library = Optical/SAR/Stereo checkbox cards; live = Optical/SAR/Thermal image tiles; deprecated local `Archive/Filter, Sensor` still the only match), Resolution (live = plain checkbox rows, all checked; library = cards), Max Clouds (live 0-100% ticks, default 30%; library 20-100%, 40%), Thermal thumbnail, `Archive/Filter, Capture Time` local-only, Select All style inconsistent, no pinned Apply/Reset footer component (header = `App/Navigation Panel/Title Bar Header` already exists).
5. Pro mockup gaps: Dialog leading badge slot, green Tag/status badge with label, Medium/XLarge text style, Shadows/2xl, 33px xs button, Glass/Floating Panel style unpublished.

**Open design question:** top 8 vs bottom 16 is asymmetric in code too (likely optical: title line box adds air above; no comment in code). Jackson asked 12/18 whether bottom should be 8; unresolved, ask Ryan.

**12/18 follow-up (measured live):** Capture Time title is Inter 600 16px / line-height 24; section top to text box = 8px, but cap-height top sits ~13.8px below section top (≈5.8px built-in leading above glyphs). So code's 8 top reads ~14 visible vs 16 bottom. Jackson's proposal: 12px on all sides with top reduced for the leading, e.g. top 8 (~14 visible) / bottom 12. Unconfirmed whether sides also go 16 -> 12. Pending Jackson + Ryan.

## Where we landed (end of 12/18 session)

**Archive frames (Screen Archive, 🟡 Archive page), final state:** `788:6813` and the controls copy `790:17096` inside overlay `790:17084` use the code's values: Resolution/Bands/Provider native (0/0 override, they already carry 16 bottom), Date Range 0 top / 16 bottom, Cloud Cover, Off-Nadir, Capture Time, Sensor 8 top / 16 bottom, all bound to `spacing/2`/`spacing/4`, hug height. Frame 1605 tall, panel 1734. My 10px-top experiment (`spacing/2,5`) was reverted: code and the Spacing page both say no 10px. These are instance overrides, not library changes; the overlay copy is not linked to the controls frame.

**Findings:** library Section Header = 12 sides (raw 10/12/10/12) but content under it = 16 sides; code uses 16 for title row and content (measured live too). So the 12 is a leftover and titles sit 4px left of controls. 12 on all sides would require a code change as well, not just a Figma fix.

**My recommendation (not decided):** keep 16 sides, fix Section Header to 16 sides / 8 top+bottom bound to tokens; section 8 top, bottom 16 (code) or 12 (Jackson's tighter option, ~4px/section tighter than live). Jackson's leaning: 12 everywhere with top lowered for the leading. Two questions open for Ryan: bottom 16 vs 12, sides 16 vs 12 (code change).

**Hand-off:** Note frame "Note for Ryan: Filters section padding" (`802:6124`, 400 wide, right of the overlay panel) written in Screen Archive; Jackson got a short chat message to send Ryan (Figma comments can't be posted by me, so Ryan isn't notified). Nothing edited in Constellation; waiting on Ryan's answer, then an approval from Jackson, then edit per [[feedback_constellation_publish_workflow]] and check Tasking Pass Opportunity Settings + Rebrand Sandbox consumers.

**Other open from this thread:** Archive map frame `757:7496` intentionally kept with old table sidebar; prod-parity screens (Home `784:15791`, Archive `784:15988`, My Areas `784:16407`) not visually re-checked; Pro mockup frames still to be pasted into SkyFi Pro file by Jackson (then verify, ask before deleting old container `114:1750`). See [[project_pro_gating_pattern_audit]].
