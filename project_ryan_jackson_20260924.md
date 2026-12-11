---
name: project-ryan-jackson-20260924
description: "2026-09-24 Ryan/Jackson 1:1 — Projects beta design feedback, Rowan table design spec (DevAI handoff), Customizer/Capabilities scope (web search, memory, kill switch, BYO-LLM), and a new mid-tier text-color style directly extending the gold-card hierarchy fix"
metadata: 
  node_type: memory
  type: project
  originSessionId: c20e1b0d-5e59-4c49-8f71-b6ce39b3da76
  modified: 2026-09-24T19:13:17.672Z
---

Granola meeting "Ryan / Jackson," 2026-09-24 10:30am MDT.

## Text Color Styles — directly extends the gold-card hierarchy work from yesterday
Current mapping confirmed: primary = `FG`, secondary = `FG Muted`, tertiary = `FG Subtle`. **Ryan's ask: add a mid-point token between secondary and tertiary** for a better contrast hierarchy — echoes and generalizes the ad-hoc 3-tier fix already applied to the gold `Rowan/Project Card` Default variant (see [[project_gray_card_hover_pattern]], the tertiary-contrast/title-hierarchy correction). Two options floated: brighten `FG Understated Custom`, or create a new `FG Muted Custom`. **Naming convention: tag it "custom"** to signal it's not yet synced with engineering (matches the project's established "custom" suffix pattern seen elsewhere in Constellation, e.g. `background/bg glass (custom)`). **Action item, assigned to Jackson, not yet done**: experiment with brightening `FG Understated Custom` vs. creating a new `FG Muted Custom`. Longer-term: realign the design system with the actual codebase via the front-end guild or Angel.

**How to apply**: the one-off tertiary-text fix already applied to the gold card (`0.56,0.56,0.60` gray, ~5:1) should probably get formalized as this real new token rather than staying a card-specific hardcoded value, once Ryan/Jackson land on the token name and exact value.

**Done, 2026-09-24**: built as a real local Figma variable, `text/fg muted (custom)`, in a new local collection `Text Hierarchy (Custom)` — see [[project_text_hierarchy_custom_token]] for the full build and the real gotchas hit (can't add a variable to a remote library collection; a new local collection needs its own explicit mode override; a bound fill can render stale even when correctly bound). Applied to the tertiary label across the gold/gray card family's Default/Hover/Disabled states (not Active).

## Customizer and Capabilities settings — moves the "sub-categories?" question forward
Directly relevant to the earlier open design question (should Capabilities have sub-categories, e.g. per-source controls for Web Search) — this conversation is the real scoping discussion for it:
- **Web search toggle**: low priority generally, but matters for enterprise/VPN privacy concerns. **Likely belongs as an org-level setting, with an individual toggle only for edge cases** — scope (org vs. individual; plain setting vs. RBAC-gated) still to be discussed with Nosco (Atanas).
- **Ordering/purchase actions toggle**: moot for now — Rowan can't automate purchases yet, so nothing to gate.
- **Memory**: Nosco's stated highest priority on the whole Rowan commercial roadmap page (consistent with [[project_rowan_admin_settings]]). **Ryan's v1 recommendation: just an on/off toggle + a clear button — no full management panel.** Nosco separately wants to explore surfacing *active* memories directly in the chat stream — options floated (not decided): combined with the sources pill, a separate brain-icon pill, or folded into the thinking-chunk UI. Treated explicitly as open exploration — "show a range of ideas, let scope emerge," not a spec yet.
- **Kill switch (disable the LLM entirely)**: belongs in broader org settings, not the Rowan-specific panel. Needed for enterprise trust (named example: Citadel-type customers) — even just a visible, reachable button matters for that trust signal, regardless of how often it's used.
- **Custom endpoint / bring-your-own-LLM**: exposes SkyFi IP directly, so **hard-gated** — likely framed as "contact sales" / enterprise-only, messaging kept deliberately vague for now. Mike and Asiya meeting the next day (2026-09-25) to define future Pro-tier scope, which may clarify this further.

## Table Design Spec — new build, ready to hand off to engineering
Jackson built real table designs in Figma using **Rowan-generated markdown as the actual content basis** (not placeholder text) — applied the already-established column/overflow rules, dark gradient fade, and scroll indicator (see [[project_table_primitive_build]] for the underlying ❖ Table primitive this extends). Covers both multi-column and classic three-column layouts. Built a legend (via Claude) explaining the table rules. Sidecar view keeps consistent column widths across tables.

**Real constraint surfaced from Rowan's actual HTML output**: header vs. body rows are distinguishable (real `<thead>`/`<tbody>`-equivalent tags), but **within the body, every cell shares the same Chakra tag — there's no native column-level targeting**. The bold styling currently seen in the first column comes from Rowan's own markdown output (e.g. **bold** markdown), not from UI-applied styling. **Ryan: may need to fall back to uniform white text for all body cells** if column-level styling isn't achievable. Plan: ask Chris whether first-column-specific styling is actually achievable, but **push the ideal design first** rather than pre-concede to the simpler fallback.

**Next step, not yet done**: post to the DevAI Slack channel and tag Chris, split into **two separate specs** — table styles, and table overflow behavior. Chris prefers async drops (writes tickets himself, flags if a sync is actually needed). Ryan needs to invite Jackson to DevAI first; Jackson posts once added.

## Projects Beta design feedback
- **Fat-marker sketches/wireframes lack clear ownership** — Jordan says he likes doing them but hasn't actually been seen doing so. Ryan and Dom volunteered to help with early-stage visuals. Ryan will clarify in the doc: "rough fat marker sketches or prototypes from PM are welcome" (i.e. lowering the bar so more people contribute early sketches, not just Jordan).
- **Projects beta tag**: option two — an explicit, everywhere-visible "beta" label — is the preferred direction.
- **Blue chip tag on folders**: could stack alongside the beta tag rather than replacing it.
- **Bullhorn icon needs work**: current iconography unclear, possibly too small. Ryan to check the React icon pack for a higher-fidelity SVG alternative that works as a link-button or standalone. Placement: next to or after the "Share Feedback" link.

## Action items
- **Jackson**: post table design specs to DevAI, tag Chris — split into table-styles and table-overflow specs (waiting on Ryan's channel invite first).
- **Ryan**: find a higher-fidelity bullhorn SVG from the React icon pack.
- **Jackson**: explore memory UI concepts for the Rowan commercial page — both a full memory-management view and in-chat memory surfacing (pill/icon/thinking-chunk).
- **Jackson**: experiment with the new mid-tier text color style (brighten `FG Understated Custom` vs. new `FG Muted Custom`), tagged "custom."
