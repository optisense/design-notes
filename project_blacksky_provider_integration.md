---
name: project-blacksky-provider-integration
description: "BlackSky provider integration — PRD scope (Day/Night/SWIR/Stereo, off-nadir only), four Figma design directions prototyped for Day/Night/SWIR placement, placeholder pricing caveat"
metadata: 
  node_type: memory
  type: project
  originSessionId: ee16aade-3e77-4f5e-ba62-ce6cfb04ec14
  modified: 2026-09-15T17:54:23.277Z
---

Discussed 2026-08-31 in a Dominic/Yordan Vasilev (PM, Commercial Ordering/Platform API/ATAK — see [[user_role_skyfi]]) call, captured secondhand via Dominic. Yordan is heads-down finishing the BlackSky integration himself (plus writing up decisions made "on the go" that aren't well documented, and packaging post-release follow-ups). This is Yordan's **priority #1** of three parallel workstreams that week (see [[project_collection_orchestration]] and [[project_atak_tak_plugin]] for the other two) — priority specifically "because we want clarity soon," and judged the simplest of the three.

**The core design question:** BlackSky offers multiple optical product variants — daytime, nighttime, daytime+SWIR (shortwave infrared), nighttime+SWIR — plus a "2-image side-by-side" wide-area mode SkyFi is explicitly NOT adopting (Yordan's read: a poor wide-area hack that breaks for large/elongated AOIs). Daytime/nighttime map cleanly onto SkyFi's existing Optical category; SWIR and Twilight variants are the genuinely new "advanced" options needing a placement decision.

**The problem Yordan flagged:** current practice (used for prior providers like SIIS) buries provider-specific options inside a generic "Advanced Options" section only revealed after a user has already committed to several other choices (capture window, resolution, etc.) and specifically selected that provider — so distinctive capabilities (like guaranteed-nighttime capture) are effectively invisible unless a user already knows to look. Open business question raised alongside this: **are we losing revenue or under-promoting capabilities customers might actually want** by hiding provider-specific options this way?

**Two options Yordan wants explored (undecided):**
1. **Fast/safe:** map new options directly into the existing generic "Advanced Options" section as checkboxes/toggles — least work, ships fast, perpetuates the visibility problem.
2. **Preferred if time allows:** surface advanced options **contextually, near the part of the flow they actually relate to** — e.g. day/night/SWIR/Twilight near the **capture-window/temporal** section, since these are fundamentally temporal choices. Yordan's broader idea: split "Advanced Options" by domain (temporal; modality/mode e.g. SAR dwell/stereo shots; post-processing/resolution-upgrade) and surface each near its relevant section instead of one catch-all bucket — e.g. a post-processing resolution upgrade might belong inside the Resolution section itself, and could later double as a home for upsell-type options. Both Dominic and Jackson reacted positively to this as a reusable pattern, not just a BlackSky-specific fix.

**Reference pattern floated:** Dominic's existing thermal/SAR Constellation-view design (a day/night capture toggle inside the Capture Attempts/temporal section) as a possible template — reveal day/night (and potentially SWIR) options only when relevant to that provider, not always visible.

**Open/unresolved after the call:**
- Whether the contextual/split-by-domain approach is buildable in the available time, vs. falling back to the generic-Advanced-Options approach — explicitly framed as a speed-vs-quality tradeoff, fixable "with the next iteration" if rushed now.
- How much this should reuse Dominic's existing SAR/thermal patterns vs. build fresh.
- A related, deferred thread: whether SkyFi's current SAR flow is as good as it can be, or should feed into a longer-term tasking-revamp vision — Yordan explicitly deferred this until Collection Orchestration's simple-vs-orchestration boundary decisions are settled, since those will make SAR/tasking-revamp decisions easier.

**Adjacent open thread — thermal flow architecture:** Jackson's earlier thermal-flow design borrowed the SAR flow's structure (capture-mode-style groupings), partly because thermal providers currently offer only one or two resolution options each with no natural "bucket" to group by — but the in-progress dev build looks more like it's following the **Optical** flow instead. Yordan isn't attached to either approach yet ("guys had to start somewhere") and is open to reworking if there's time. He separately stated a standing UX principle: he's **against requiring users to explicitly pick a provider** — more providers should mean SkyFi gets better at recommending/hiding provider choice, not exposing more provider pickers — an explicit constraint on any thermal/SAR rework. He'll have more clarity after spending more time on the Collection Orchestration prototype.

**Sequencing:** Yordan wants meaningful progress on all three workstreams (BlackSky, Collection Orchestration, ATAK) in the same week. Dominic was deciding (with Ryan/Jackson) how to split the three across himself and Jackson — not assigned as of this call.

**How to apply:** When designing BlackSky's advanced options, default toward the contextual/split-by-domain placement unless time pressure forces the generic-bucket fallback — and treat it as a candidate pattern for other provider-specific options across the product, not a one-off.

## 2026-09-09 update: PRD landed, scope confirmed, four design directions prototyped

The PRD is written: Confluence "BlackSky Integration: Product Mapping & Technical Notes" (space PROD, pageId `2381185037`). It confirms the launch scope is narrower than the domain-split architecture Yordan floated: only **Daytime/Nighttime** (map to existing SkyFi `DAY`/night product types) + **SWIR** (an advanced option layered on Daytime or Nighttime, not its own product) + **Stereo** (collection mode) are in scope. SWIR's and Stereo's mapping are both still explicitly flagged **"working assumption — Dariel Kremov to confirm"** in the PRD. Area 2x1, Burst, Twilight, native recurrence, and non-Earth imaging are all deferred. The PRD also already decided Advanced Options exposes only **off-nadir angle** (NIIRS/satellite azimuth/sun angle explicitly skipped as low-value).

Given that narrow scope, the elaborate "split Advanced Options by domain" system isn't needed yet — just a placement decision for one temporal choice (Day/Night) + one advanced option (SWIR).

**Design work done in Figma** (file `to2fUTukxJx9cLncl9OPBh` "BlackSky integration", all new sections on the `👉 First Pass Flow` page): compared placing Day/Night/SWIR contextually inside Capture Attempts (near the temporal/capture-window section) vs. the generic Advanced Options bucket — contextual placement won (matches Yordan's stated anti-provider-picker principle; the generic-bucket alternative required an explicit "Select Provider: BlackSky" dropdown, which conflicts with it). Built and iterated through four concrete directions once asked to explore beyond the first tabs-based build: (1) tabs (Anytime/Day/Night segmented control) + single SWIR row — the original exploration, formalized with real componentry; (2) flattened independent toggles — Day/Night/SWIR as peer on/off switches instead of mutually-exclusive tabs, later revised so Day and Night are each their own explicit switch (Jackson's request) rather than Day being an implicit un-toggleable default; (3) folded into the Resolution step — the three switches attach under the selected resolution tier (satellite generation) instead of Capture Attempts; (4) on-demand disclosure — Capture Attempts stays untouched by default, a "Customize capture" link opens a popover with the three switches. All four keep Advanced Options generic ("Pick Automatically," no provider picker) regardless of which direction is chosen.

**Open naming/logic snag flagged but not yet resolved:** making Day Capture its own toggleable switch is semantically odd, since there's no real BlackSky product state where both Day and Night are off — worth deciding whether Day should be a live switch or just an implicit/disabled-on baseline with only Night + SWIR as real switches.

**Pricing caveat — verify before trusting any $ figures in these mockups:** the `+$350.50` (Night Capture) and `+$200.50` (SWIR) figures used throughout are placeholder values pulled from a pre-existing hidden Figma exploration (an "Archive Holdback"-style toggle mockup already in the file), **not sourced from the PRD**. The PRD has no pricing information for Night Capture or SWIR at all — real pricing is presumably set elsewhere (Mission Control's per-product-line pricing config), not in this product-mapping doc.

## 2026-09-15 update: CX/Design Sync review — open questions on day/night model and "best for" blurbs

Jackson walked BlackSky designs in the 2026-09-15 CX/Design Sync (Dominic, Rosie, Ryan Arnaudin, Claire, Evelyn Villarreal, Alicia Williams, Tyler Pantle). Shown: optional Day/Night capture toggle (same pattern as thermal, see [[project_thermal_provider_designs]]), a "Show more options" progressive-disclosure pattern inside Capture Attempts to avoid cluttering the sidebar, an alternate header concept (provider logo + "view sample images" moved below the radio cards), and SWIR shown both inline (via "show more options") and in Advanced Options.

**Open question raised by Claire, unresolved:** BlackSky's real platform (Spectra) actually supports a **time-range window** (e.g. "capture only between 2-5pm"), not just a Day/Night toggle — and Day vs. Night may be genuinely different products with different deliverables (RGB+thermal vs. thermal-only), similar to the Constellr/SatView nuance in [[project_thermal_provider_designs]]. Claire demoed Spectra's own tasking-dashboard time-range picker live in the meeting. Action: review with **Mike** (has submitted real BlackSky tasking requests) before finalizing whether the UI should be a Day/Night toggle, a time-range slider, or both. Jackson could not locate the BlackSky PRD live on the call — needs to find/share it.

**New idea floated (well received, not committed):** a one-line provider "best for X" blurb in Advanced Options (e.g. "BlackSky is best for frequent monitoring," or SAR-specific: "Umbra is best for point election, iSci for broader coverage"). Would need technical sign-off from Alicia/Mikkel per provider, and a decision on whether it's BlackSky-only or rolled out to all providers. No owner/timeline yet.

**Sequencing confirmed:** BlackSky's build status is less certain than thermal (Constellr/SatView, which is already testing on dev) — expected to ship to production before the cart/UI redesign polish also shown that day.

Related memory: [[project_collection_orchestration]], [[project_atak_tak_plugin]], [[user_role_skyfi]], [[project_thermal_provider_designs]], [[project_samples_page_redesign]]
