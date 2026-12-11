---
name: project-arcadia-army-sip
description: "Ryan's brand-asset work for a new Army/NGC2 white-label SIP codenamed Arcadia — not Jackson's task, but likely relevant context if he gets pulled in"
metadata: 
  node_type: memory
  type: project
  originSessionId: 63e2dbfc-95f2-4616-9e80-2018b3a8aac8
  modified: 2026-09-16T22:00:38.057Z
---

Raised by Ryan Arnaudin on the 2026-09-10 design sync (see [[project_design_system_audit]] for the rest of that call). SkyFi has another SIP/white-label deal in progress — Ryan described it as connected to some "NGC2" firewall-related effort, tied to the Army, deliberately compartmentalized ("if you need to know, you know; if you don't, you don't" — referenced from an all-hands mention by Donnie). Ryan doesn't have full visibility into the underlying product either.

**Ryan's task:** design brand assets for this SIP — logo, favicon, and lockup — the same scope of work he did earlier for the Patrios SIP (Dominic's project). Codename: **Arcadia**.

**Naming quirk worth remembering if this ever needs to be typeset:** Ryan asked whoever requested the name (referred to as "Anne") whether "Arcadia" should be all-caps, title case, or normal case. Her answer: she likes all-caps, but explicitly warned that setting it in all-caps at uniform size would make people assume it's an acronym — and this is deliberately **not** an acronym, unlike SkyFi's other SIP names. Treat "Arcadia" as a normal proper-noun brand name typographically, not styled like an acronym, unless Ryan says otherwise.

**Status as of this entry:** just kicked off, assets not yet built. No confirmed ask of Jackson or of Claude on this one — Ryan floated it only as an FYI ("I don't know beyond that if there'll be any asks of us"), not a task handoff. Revisit if Ryan or Dom explicitly loop Jackson in.

How to apply: if Ryan or Dom later asks for help with Arcadia branding assets, remember the all-caps-reads-as-acronym constraint and that this follows the same asset scope (logo/favicon/lockup) as the earlier Patrios SIP work.

## V2 → V3 logo direction, 2026-09-14 design sync
Ryan shared progress: synthesized feedback from Ann and Kate (government team) into a converging direction, about to move from a V2 page to V3. The chosen mark is the "Ace" (from Arcadia) doing triple duty as symbolism, matching the same layered-meaning approach Ryan used for the Patrios/"Pesu" logo (which the government team liked specifically for that layering):
- Forms a **compass rose** / cardinal directions.
- Hints at **"joint"** — for Joint Chiefs.
- The circle-in-the-middle + A's also reads as a **satellite lens/view-arc looking down at the earth**, covering the whole globe.
- Simplified: **stripped the outer diamond** to keep the mark legible at small sizes.
- **"By SkyFi" removed from the lockup** per the client's explicit request (not Ryan's call — they decided they don't want it).
- Exploring **background imagery**: pulled generic mountainous reference imagery from **SIS** (fits the Army-branch theme); likely to reuse actual SIS imagery or something visually equivalent. **Licensing note: SIS imagery is reusable under Creative Commons 4.0, but requires attribution** (a link to SIS or a CC4.0 reference page) somewhere in the product — Ryan floated handling this the same way as the existing Mapbox attribution pattern (small, tucked-away credit), or alternatively behind a terms/secondary page if they want it fully out of the way. Not yet decided which.

Both Dom and Jackson responded positively to the "beautiful imagery" direction generally — Dom specifically wants SkyFi to look for every opportunity to showcase this kind of real satellite/reference imagery across white-label surfaces, not just Arcadia.

## Branding finalized (2026-09-16 design sync)
The Arcadia mark is done and shipping — **Kate and Ann (client-side) were "super jazzed"** on the final direction, which wasn't necessarily Ryan's own first pick ("not necessarily a design I would have picked, but that's fine... if the client likes it"). Final: a simple wordmark treatment plus a **"connected days" mark bound by a diamond**. Mike raised that some earlier candidate marks looked like a D-pad/directional controller — Ryan's response, half-joking but final: "it is called Arcadia... it's on brand." Several extra fill/color variations of the same mark exist for flexibility across different surfaces.

**New engineering capability surfaced: favicons can be theme-aware.** Ryan had been stuck on a plain white/transparent favicon disappearing on light browser themes — **Chris** (engineering) confirmed favicons can be made to swap between dark/light versions based on the browser's theme, and implemented it for Arcadia. Ryan's reaction: "we should do that everywhere now" — worth remembering as a real, available technique for any future favicon work across SkyFi's other brands/SIPs, not just Arcadia.
