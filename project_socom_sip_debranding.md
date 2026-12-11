---
name: project-socom-sip-debranding
description: "Dominic's SOCOM/Patrius no-VPN debranded surface screens (register/login/forgot-password/welcome/404) — reviewed 2026-09-14; several open security/scope questions, not Jackson's build"
metadata: 
  node_type: memory
  type: project
  originSessionId: 1c1171d7-d589-49d1-8773-95a4d4adab68
  modified: 2026-09-14T21:01:25.156Z
---

Reviewed in the 2026-09-14 design sync (same call as [[project_purchase_awareness_blackbear]]). **Dominic's design**, not Jackson's — captured for context in case related white-label/SIP debranding work (e.g. [[project_arcadia_army_sip]]) comes up.

**File:** added as a new page ("novpn blac[k] 544"-style name) inside the **existing SOCOM Figma design file** — deliberately not split into a new file, to keep SOCOM-related work clustered.

**The problem it solves:** if a SOCOM/Patrius user follows a direct/deep link into the SOCOM SIP site without the correct VPN active, they still need to see *something* — but that something must be fully stripped of SOCOM/Patrius identity. Scope of surfaces: **Register, Login, Forgot Password, Welcome, and a 404/unknown-page error state.**

**Design choices made so far:**
- **Dark, flat background** — deliberate choice over a lighter or satellite-imagery background. Reasoning given: wanted it as innocuous/generic as possible; a geospatial-looking background (even abstract satellite imagery) risks hinting this is a geospatial tool at all, which a fully debranded page shouldn't reveal.
- Instruction Dominic received was specifically **"no SOCOM, no sphere icons"** — not an instruction to remove SkyFi branding. Whether the "Powered by SkyFi" badge stays is still an **open question**, not yet decided.

**Open questions surfaced in review, none resolved yet:**
1. **Does an unauthenticated deep-link click need to hard-stop at the 404 page?** Today's commercial app lets logged-out users freely browse tasking/archive/etc. without hard blocks. If a user without the VPN lands on the debranded Welcome screen and clicks into Tasking, should that be the trigger to show the 404 instead of letting them explore further (to avoid having to debrand the entire app surface)? Dominic hadn't checked how Patrius currently handles this — flagged as something to verify, not designed against yet.
2. **Background imagery reconsidered mid-discussion.** Ryan pushed back gently on the flat-dark-only choice: if "Powered by SkyFi" does stay, some imagery cue would help logged-out users get wayfinding/recognition that they're in the right (still-SkyFi-powered) place. Suggestion: use something abstract/generic (not the same Tampa-area imagery reused elsewhere in the app) — **Umbra sample imagery** was floated specifically because SkyFi has permissive reuse rights for it. Not decided — contingent on question 3 below.
3. **Does "Powered by SkyFi" stay or go?** Directly tied to question 2 — if SkyFi branding is also getting stripped (not just SOCOM), then a plain dark/generic treatment (or even something totally unrelated, half-jokingly "cartoon characters," to throw users off entirely) makes more sense than any SkyFi-adjacent imagery.
4. **Does the platform actually leak tenant identity elsewhere regardless of UI debranding?** Ryan raised a real technical risk: on Black Bear (a different white-label), there's already a **global config value returned in the page source reading `tenant: Black Bear`** — meaning even a fully debranded UI could still leak the tenant name to anyone who checks view-source. Open question for engineering: are terms-of-service/legal links on these debranded pages going to still say SOCOM or Patrius? Is anyone actually scrubbing tenant identifiers from page source/API responses, not just the visible UI? **Not yet answered — a real risk to the whole premise of this debranding effort if unaddressed.**
5. **Does the "invite-only, can't be discovered" strategy still hold?** Dominic's original understanding was that SIP sites like this are supposed to be effectively undiscoverable without an invite/direct link. Building a debranded fallback for the "wrong VPN" case made him question out loud whether that "can't be found unless invited" premise has already proven insufficient in practice — he doesn't have an answer, hasn't had the conversation with whoever owns that call yet.
6. Whether the debranded set should also include **Forgot Password and Register** at all was apparently a later addition to scope (Dominic to double check the actual requirement rather than assume).
7. Should there be a "learn more about this image" style credit/link if background imagery is used — see [[project_welcome_screen_analytics]] for that idea, floated by Dominic in this same conversation and pulled by Ryan into the (separate) Welcome-screen rethink scope instead of this SIP work.

**Status:** design mostly complete pending answers to the open questions above (mainly 1, 3, and 4 — the tenant-leak risk in particular could be a blocker worth escalating to engineering before this ships as "safe").

Related memory: [[project_purchase_awareness_blackbear]] (reviewed same sync), [[project_arcadia_army_sip]] (a different active SIP/white-label effort), [[project_welcome_screen_analytics]].
