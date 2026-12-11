---
name: project-welcome-screen-analytics
description: "Data findings on Welcome screen panel-vs-rail navigation usage, from Paul/Argus analysis — informs any Welcome screen redesign"
metadata: 
  node_type: memory
  type: project
  originSessionId: ee16aade-3e77-4f5e-ba62-ce6cfb04ec14
  modified: 2026-09-14T21:00:36.675Z
---

Paul (data scientist) ran a click-attribution analysis on the Welcome screen's two navigation surfaces — the centered panel (`Start Page`) and the icon rail (`Main Navigation`) — after finding the panel/rail distinction wasn't cleanly tracked (see [[reference-argus-button-presses-data]]). Full report/charts: Claude artifact `92b01ba9-b33f-480e-9dff-ab5fc6bfce91`.

**Key findings (as of 2026-09-01):**
- Welcome is overwhelmingly a first-touch screen: 89% of its page views are anonymous, from 177,000 distinct visitors this year.
- **Anonymous visitors strongly prefer the panel** — it takes 6.2x the rail's clicks (118,936 vs 19,191, roughly 85/15). To a first-time visitor the rail is "a 50px strip of unlabelled icons."
- **Signed-in users are split close to 50/50**, with the rail slightly ahead (10,137 panel vs 10,840 rail, 0.94x panel/rail; 1.16x favoring rail if the root-path Welcome view is included) — returning users have learned the rail icons and reach for them.
- Journeys starting from a **"See sample images"** (2.7%) or **"Commercial data"** (2.6%) panel click produce the highest signed-in/signed-up conversion of any first click.
- Reaching tasking or existing-images flows via the **rail** correlates with ~1.4x higher purchase intent than reaching the same flows via the panel.
- **"Open data"** panel click has both the highest search follow-through (18.4%) and the highest total click volume of any control this year (39,283).
- **"Order new image"** panel tile looks like a possible leak point: lowest search follow-through (4.5%), lowest signed-in/up rate (1.2%), and one of the highest never-clicked-again rates (46.6%). Unconfirmed hypotheses: sticker shock, no immediate image preview (unlike the Commercial section), or new users not knowing where to go next.
- The **"Sign up"** panel button has a 76.4% never-clicked-again rate — Paul flagged this as needing investigation for a possible tracking/data-completeness gap once a visitor reaches the sign-up page, not necessarily a real UX bounce.

**Why:** This should drive prioritization for any Welcome-screen redesign work. Raw click volume ("loudest tile") is explicitly the wrong metric here — what a visitor does *after* the click (search, draw an AOI, sign in/up, purchase intent) is what should rank the tiles.

**How to apply:** When discussing or designing changes to the Welcome screen's panel/rail navigation, weight decisions by downstream behavior over raw click volume. Treat "Order new image" and "Sign up" panel entries as flagged risk areas — the latter pending Paul's follow-up on the sign-up tracking gap, don't treat it as confirmed UX failure yet. Pull the full chart/report from the artifact link above rather than re-deriving numbers from memory.

**Design implications (Jackson's synthesis, 2026-09-01):**
- **"Order new image" is likely the highest-value fix on the Welcome screen**, not the rail or the AI-native work — it's high-volume but low-value (lowest search follow-through, lowest sign-up conversion, near-highest abandonment). Worth a fresh-eyes pass: does it show a price before an image? Does it explain next steps to someone who's never ordered a capture before?
- **Anonymous and signed-in users likely need different defaults.** New visitors are ~6x more panel-reliant and don't register the rail; returning users split close to 50/50 or lean rail. Argues for keeping the panel primary for first-time visitors rather than trying to teach the rail up front.
- **The rail's higher purchase-intent correlation for tasking/archive needs a causal check** before acting on it: is the rail path itself lower-friction (redesign the panel flow to match), or is it just capturing already-warmer, more experienced users (self-selection, not a UX signal)?
- **"See sample images" and "Commercial data" are the best proven anonymous→signed-up bridges** — if there's room to promote entry points on the panel, prioritize these over the more prominent but weaker "Order new image" tile.
- **Hold off on redesigning the sign-up button's placement/copy** until Paul confirms whether the 76.4% never-clicked-again is a real UX bounce or a post-click tracking gap — acting on it now risks solving the wrong problem.
- **Worth flagging as a standing principle to Ryan/PM** (per [[reference-skyfi-design-process]]'s Decision Log convention): downstream behavior, not click count, should be the standard metric for ranking Welcome-screen (and similar multi-surface) changes going forward.

## "Learn more about this image" idea — 2026-09-14 design sync
Raised by Dominic while discussing background imagery for the unrelated SOCOM SIP debranded screens ([[project_socom_sip_debranding]]), but Ryan explicitly pulled it into scope for a Welcome-screen rethink (AIA has already given Ryan/Jackson latitude to rethink Welcome — see the design-implications section above). The idea: like the Windows lock-screen pattern (background photo + a small "learn more about this image" corner CTA that surfaces where/what it is), give the Welcome screen's own background imagery a similar "learn more" link — bridging to SkyFi's sample-imagery site, telling the visitor the resolution/provider/sensor that produced the image they're looking at. Framed as a potential **education/conversion opportunity** for first-time anonymous visitors (89% of Welcome traffic, per the findings above) who may not know what SkyFi imagery actually looks like or what the specs mean. Not designed yet — a mockup opportunity for whoever picks up the Welcome-screen rethink.
