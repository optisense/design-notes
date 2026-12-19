---
name: constellation-filters-change-list
description: "12/18 Constellation change list drafted from the Archive filters rebuild: Filters/* section padding + token binding, mismatches vs live app, Pro mockup gaps; nothing applied to Constellation yet, needs Jackson/Ryan approval"
metadata:
  node_type: memory
  type: project
  originSessionId: e1863d4e-0c9c-40cb-b6e5-86c0fb93a7fb
  modified: 2026-12-18T22:00:52.143Z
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
