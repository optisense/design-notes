---
name: project-robinhood-collab-favicon
description: "SkyFi's 'Satellite Intelligence' integration inside Robinhood's AI agent, and the light/dark favicon pair built for it in Constellation"
metadata: 
  node_type: memory
  type: project
  originSessionId: 775f764f-08e2-4ab9-9068-f925aeb58678
  modified: 2026-09-25T15:24:08.244Z
---

SkyFi's satellite data is surfaced inside a Robinhood AI-agent product (seen in an internal test build called "AgentTest", model "GPT-5.6 Luna") as a tool call labeled "Used · Satellite Intelligence — Powered by SkyFi." It answers finance-oriented questions inline in chat (e.g. factory vehicle counts at Tesla plants from satellite imagery, ticker-linked signals), with a small SkyFi icon/avatar next to the tool-call chip.

**The ask (2026-09-25):** build two round favicon/icon variants for this integration — a light and dark pair — because the existing single asset (dark bg/white mark) was reported as "the white background breaking and looking invisible" in Robinhood's app.

**Root cause, found by comparing Jackson's light-mode and dark-mode screenshots of the same "Used · Satellite Intelligence" icon:** not an export or PNG bug. The icon renders fine on Robinhood's light UI (dark bg has contrast there) but the *same static dark-bg asset* is also being used on their dark-mode UI, where it blends into their near-black background and reads as invisible. Robinhood is reusing one static icon across both themes instead of swapping assets — the same problem [[project_arcadia_army_sip]] already solved for the Arcadia SIP favicon (Chris implemented `prefers-color-scheme`-based asset swapping there).

**Build (in ❖ Constellation Library, fileKey `Wp2S9zsRL4Xkc6l0G4oqjd`, "Logos and Brand" page):** duplicated the existing "Circle Crop (Safe Area)" reference frame (node `3445:319`, which the user pointed to directly) as two actual round (cornerRadius-clipped circle, not square-with-safe-area) frames, using the same primitive-token-bound colors as the original — `colors/black` `#09090b` and `colors/white` `#ffffff` — not raw hex, so they track token updates:
- `Robinhood Favicon — Dark` (node `3448:9`): black bg, white mark — for use on Robinhood's light-themed UI.
- `Robinhood Favicon — Light` (node `3448:14`): white bg, dark mark — for use on Robinhood's dark-themed UI.

**Status as of 2026-09-25:** both variants built and screenshotted; Jackson drafted a Slack note to confirm the theme-swap diagnosis with Ryan before handing off. Actual fix needs Robinhood's (or SkyFi's integration) engineering to wire up theme-aware swapping, not just a new static PNG export.

How to apply: when this resumes, don't just re-export a PNG — confirm whether theme-aware swapping actually got implemented on the consuming side; that's the real fix, not the asset itself. Link back to [[project_arcadia_army_sip]] for the proven implementation pattern, and see [[feedback_favicon_theme_contrast_diagnosis]] for how this was diagnosed.
