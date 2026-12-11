---
name: project-testing-ownership-debate-20261112
description: Org-wide QA/testing-ownership debate raised at Product Weekly 2026-11-12 — product/design absorb testing burden with no formal ownership; Mike escalating to Julian/Emil
metadata: 
  node_type: memory
  type: project
  originSessionId: 86d6895a-5442-4c92-b648-1211010d0ee1
  modified: 2026-11-12T18:30:42.147Z
---

Raised 2026-11-12 in the weekly "Product Weekly" meeting (Aspeya, Mike, Ryan, Kim, Yordan, Nasko, Jackson). Distinct from [[project_projects_feature_testing_process]] (a narrower, 2026-09-15 process decision for testing the specific Projects feature) — this is a broader, current complaint about who owns QA/testing across engineering generally.

**Core frustration, as stated:** product and design absorb most of the testing burden despite having no formal ownership of it. Features sometimes reach production without PM approval or QA sign-off. Feature-flag hygiene is inconsistent — unclear when flags actually get lifted. Recurring-orders work was returned 5 times for fixes, without engineering's own testing visibly catching the issues first.

**Positions in the room:**
- **Kim**: her workload has grown despite resource cuts, and she's spending it evaluating already-built work instead of leading roadmap decisions — a real cost of the current setup.
- **Yordan**: distributing testing outside engineering and product creates noise and low-quality results. Proposed either an on-call engineer with dedicated bug-triage time, or a QA lead per release. Engineering leads are assigned per PRD today but aren't actually acting as QA owners in practice.
- **Aspeya**: SIP work requires a full second testing pass on top of commercial testing — effectively doubling effort for anything that ships to both ([[project_socom_sip_debranding]], the SIP-to-commercial feature-flag conversions elsewhere in Aspeya's lane are the concrete source of this).
- **Mike**: existing testing procedures are outdated and need to be rewritten and re-socialized; acknowledged the SIP/commercial split was suboptimal and expects new domain-expert ownership to help. Customer-facing teams (Claire, BD) often want to test in order to learn how to sell, not to actually QA — a different need that's been conflated with real QA. Proposed shape: engineering owns testing, product does a sense-check pass, then a demo video or doc goes to sales.
- **Aspeya** surfaced an AI-generated demo-video tool that can auto-generate workflow videos from a URL — floated as a way to serve the sales-enablement need without consuming real QA cycles.

**Resolution:** Mike to raise testing ownership and process explicitly with Julian and Emil — not yet resolved as of 11/12, just escalated.

**Why this matters to Jackson:** this is the same underlying pattern [[feedback_claude_background_audits]] and [[project_screen_archive_live_parity]] keep surfacing from the design side (bugs found late because nobody upstream caught them) — if Mike's conversation with Julian/Emil produces a real process change, it should reduce how much ad hoc QA burden lands on design/product going forward.

**How to apply:** don't assume this is resolved — check with Mike/Aspeya before citing a "new testing process" as settled. If asked to help with testing-process design work, this is the context to reference.

## Jackson's own take, discussed same day
Engineering should own functional QA on their own PRs — product/design doing a sense-check against intent is a lighter, different pass, and collapsing the two (today's actual state) is why design keeps absorbing bug-hunting that isn't design work. Between Yordan's two proposed shapes, leans toward a **named QA owner per release** over an on-call rotation — rotations diffuse accountability the same way "engineering leads assigned per PRD but not acting as QA owners" already has.

Also: the **SIP-double-testing problem (Aspeya's lane) isn't a QA-process problem** — it's a consequence of the SIP/commercial split itself, and no testing-ownership policy fixes it; only a tighter feature-flag/parity strategy would. Don't let it get bundled into Mike's conversation with Julian/Emil as if a process fix will solve it.

**Tactical plan for pushing this toward the team, if/when Jackson acts on it:**
1. Don't duplicate Mike's escalation to Julian/Emil — arm it with a short one-pager of concrete evidence (recurring-orders-returned-5x, prod features shipped without PM/QA sign-off, inconsistent flag hygiene) before that conversation happens, not after.
2. Make the concrete ask a **named owner**, not an abstract "fix ownership": each PRD's assigned engineering lead becomes the named QA sign-off owner for that release, with a lightweight checklist (functional pass + confirmed flag lift) before shipping — something Julian/Emil can actually say yes/no to.
3. Send the SIP-double-testing issue to Aspeya/Mike as its own, separate flag-strategy problem, not folded into the general ask.
4. Route it through an existing channel/cadence (Ryan's running feedback list, the weekly design commit, or the biweekly CX meeting) rather than opening a new thread.
5. If drafting anything, keep it in Jackson's usual voice — short, casual, no em dashes, built-focused rather than question-focused. See [[feedback_jackson_voice_writing]].

Not yet acted on as of 2026-11-12 — this is Jackson's standing position + a ready plan, not something he's started executing.
