---
name: project-separator-punctuation-convention
description: "Ryan's open Slack ask to codify inline text separator punctuation (interpunct vs vertical bar) — not yet decided in the wiki"
metadata: 
  node_type: memory
  type: project
  originSessionId: a5249761-853d-4721-bff3-8c8f407db832
  modified: 2026-10-23T18:46:00.190Z
---

Ryan opened a thread in Slack (channel `C0A8MQAMU3W`, 2026-10-23 11:20 MDT, https://skyfi-workspace.slack.com/archives/C0A8MQAMU3W/p1792776043796029) asking the team to help codify a pattern for inline text separators — legacy pattern is the vertical bar `|`, his own preference is the interpunct `·` (middle dot, opt+shift+9). His reasoning: the bar is harder to read/scan/parse and doesn't flow well horizontally with text; the dot plus whitespace gives enough separation on its own.

**Dom replied agreeing**, same thread: the vertical bar can look like a lowercase L or capital I and run together with the text.

**My analysis, given when Jackson asked for thoughts**: strongly agree with interpunct, and it's not just aesthetic — it's already the de facto pattern across multiple real, already-built screens Jackson has personally audited:
- `Planet, 50cm · 81-88%` and `25 km² · Planet, 50cm · 81-88%` (AOI Bulk Manage rows, [[project_aoi_layers_bulk_manage_gap]])
- `NYC Port Activity · 2 AOIs` (Phase 2 Tabs header)
- `Vantor · Optical Image` (Tasking/Screen Archive card titles, [[project_design_system_audit]])

So codifying interpunct would just be making official what's already happening organically, not introducing something new. Typographically: interpunct sits centered at x-height, reads as a soft pause appropriate for loosely-related metadata fragments (resolution, confidence score, count); the bar carries more visual weight than the surrounding x-height text and fights baseline rhythm, on top of the lowercase-L/capital-I ambiguity Dom flagged.

**Scoping nuance worth keeping if this gets written up formally**: this should apply to *inline text* separators only (metadata strings, titles, counts) — not the real `.Divider` component (the 1px rule already used to separate button groups in toolbars, e.g. the AOI toolbar sections or the flyout menu rows from [[project_nav_bar_restructure_exploration]]). Those are a structural UI separator, a different job than a punctuation character inside a string — worth keeping that distinction explicit so nobody tries to replace an actual divider element with a `·` character.

**Status**: open thread, not yet codified anywhere (not in the Content Design Guidelines wiki page as of this entry). Jackson has not yet posted a reply in the thread. **How to apply**: if/when this gets written up as an actual rule, it belongs in the "Content Design Guidelines" Confluence page (PD space, id `2153316368`) per [[reference-skyfi-design-system]] — check whether it's been codified there before assuming this is still an open question.
