---
name: project-peishui-rowan-i18n
description: "Turning Rowan on for the PeiShui white label (Taiwanese government) — mainly an i18n exercise into Mandarin/Traditional Chinese, Jackson may get pulled in for AI-bot design experience"
metadata: 
  node_type: memory
  type: project
  originSessionId: 63e2dbfc-95f2-4616-9e80-2018b3a8aac8
  modified: 2026-09-10T20:52:05.444Z
---

Raised by Dominic Distretti on the 2026-09-10 design sync (see [[project_design_system_audit]] for the rest of that call), prompted by a reminder from "Assia." SkyFi wants to turn **Rowan** (the AI assistant — see [[reference-design-system-rowan-feature]], [[project_rowan_shipped_baseline]]) on inside **PeiShui**, the white-label app built for the Taiwanese government.

**Scope, as Dominic currently frames it:** mainly an internationalization exercise — translating Rowan's UI/copy into Mandarin (spoken) / Traditional Chinese (written script). Dominic is upfront that there are likely "unknown unknowns" he isn't anticipating yet, and is soliciting input.

**Ryan's concern, raised live:** how do you actually validate Rowan is working well in Chinese? Rowan's underlying knowledge base and platform knowledge is all in English — open question whether its Chinese output is translating accurately or hallucinating as part of that translation process. **Not yet answered** — flagged as the real risk in this project, not just a copy-swap task.

**Jackson's suggestion (given directly on the call, worth following if this gets picked up):**
- Have Claude pull real examples of how AI/chat assistants are typically displayed/designed in Traditional Chinese, and directly ask Claude what the meaningful differences are versus English-language AI product design.
- Separately, look at general product design examples in Traditional Chinese (Dominic suggested Pinterest as a starting point) — not just AI-specific — to get a feel for regional design conventions before touching Rowan's actual screens.

**Dominic's own observation, worth carrying into any actual design work:** Chinese/Japanese apps he's seen tend to pack far more UI density than SkyFi's current aesthetic — much less reliance on whitespace, sometimes "not a speck of whitespace on some of these screens." Different regional design philosophy, not a mistake to correct — don't assume SkyFi's current sparse/whitespace-heavy style should carry over unchanged to a Traditional-Chinese-localized Rowan.

**Staffing:** not yet committed — Dominic floated pulling Jackson in specifically because of his AI/bot design experience elsewhere, but this is a maybe, not a confirmed assignment as of this entry.

How to apply: if asked to help with PeiShui/Rowan localization, start with the research step above (Claude-sourced examples + differences write-up) before any screen work, and treat the hallucination/accuracy question as Ryan's top unresolved concern, not a solved problem.
