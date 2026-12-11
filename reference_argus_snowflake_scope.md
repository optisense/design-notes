---
name: reference-argus-snowflake-scope
description: "Argus's skill prompt only covers 11 cleaned warehouse tables — real source data in Snowflake extends well beyond that, and Paul's tip for surfacing it"
metadata: 
  node_type: memory
  type: reference
  originSessionId: f61253e5-cf45-48c8-a955-535df2d34046
  modified: 2026-09-08T16:03:18.060Z
---

Per Paul O'Neill (owns Argus/analytics, 2026-09-08 call): every app event (button presses, signups, items ordered, orders) fires into Snowflake as raw source data. Argus's skill prompt only tells Claude about **11 cleaned tables** — transformations Paul built and curated — not the full Snowflake schema. Real tables exist outside that scope that Argus won't think to check, e.g. an **AOI-watch-email-alerts table** and a **mobile-prod AOI-upload-failure table** — both of which Paul himself didn't know existed until he went looking outside the Argus prompt. See [[project-customer-pain-points-analysis]] for what turned up once he did (84% mobile AOI upload failure rate, 100% white-label AOI-watch email failure).

Related known gap: [[reference-argus-button-presses-data]] — `BUTTON_PRESSES_CLEAN` (one of the 11 tables) doesn't preserve panel-vs-rail surface; the source table does, via `SCREEN_NAME`.

**Why:** the 11-table scope is a deliberate simplification for reliability, not a claim that it's all the data that exists — Paul treats "look outside Argus" as a routine escalation step, not an edge case.

**How to apply:** when an Argus query comes up empty, feels incomplete, or the question is about a feature area that seems too new/niche to be in the 11 cleaned tables (notifications, uploads, saved/watched AOIs, mobile-specific behavior), explicitly ask Claude to search all of `PROD_SKYFI_DWH` (not just the Argus-listed tables) for relevant tables before concluding the data doesn't exist. Pair this with [[feedback-argus-data-trust]] — anything pulled from outside the vetted 11 tables is less cleaned and needs more scrutiny before it's presented as fact.
