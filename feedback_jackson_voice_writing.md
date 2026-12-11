---
name: feedback-jackson-voice-writing
description: "When drafting Slack messages/notes in Jackson's voice: casual first-person tone, no em dashes, plain punctuation"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 025744e5-d2c8-4174-b96c-0979837ee092
  modified: 2026-11-10T21:33:33.352Z
---

From drafting a #product-internal message to Jordan about Collection Orchestration blockers (2026-09-30, see [[project_design_sync_20260930]] / [[project_collection_orchestration]]). First draft came back too polished/corporate; Jackson asked for it to "sound like my voice and no dashes."

**Rule: no em dashes (or en dashes) in anything written in Jackson's voice.** Use commas, periods, or parentheses instead of the em-dash habit. This applies to Slack messages, notes, and anything else meant to read as something he'd actually type, not just formal docs.

**Voice notes, drawn from how he actually talks in meeting transcripts:** casual and first-person, contractions throughout (don't, isn't, we're), "honestly" / "kind of" / "genuinely" as natural qualifiers, short direct sentences over long compound ones, softens asks rather than stating them bluntly ("would love to get..." rather than "we need..."), ends collaboratively (offers a call, asks if it lands right) rather than closing with a hard demand.

**How to apply:** whenever drafting something Jackson will send under his own name (Slack, email, comments), default to this looser, comma-and-period style instead of the more structured em-dash-heavy default. Worth checking early in a draft rather than after the fact, since the polished version is the wrong first pass, not just a style pass to fix at the end.

**Length split confirmed, 2026-10-27/28** (see [[project_advanced_options_filter_finishing_touch]]): when a write-up needs both a quick heads-up and real substance, Jackson wants **two separate artifacts, not one message sized for both** — a short, succinct Slack message (a few lines: what changed, the one open ask, a link) plus a longer, more complete version posted to the PRD/doc for anyone who wants the full context. Don't try to compress the long version into Slack or pad the Slack version out: default to drafting the long version first for the doc, then write a genuinely short Slack message from scratch (not a trim) that just points to it.

**Status-update framing, 2026-11-10** (see [[project_mosaic_ordering_prd]]): drafting a status-update Slack message to a PM (Yordan), first pass led with an open design question ("here are two directions, which do you like?") with bullets describing the question/options. Jackson corrected twice: first "lets make the intro and bullets about what was built" (reframe from question-first to built-first — lead with the accomplishment, let the ask-for-input come after, as a soft line near the end, not the headline), then "no i mean about the whole project so far" (don't scope the built-summary to just the most recent piece of work — cover everything shipped across the whole effort, not only whatever's top-of-mind from the last few turns). **How to apply:** for a PM/stakeholder status update, default to leading with a concrete "built X, Y, Z" list covering the full scope of work to date, put any open question or ask-for-review near the end as a soft line, and don't assume "the project" means only the most recent sub-task being discussed.
