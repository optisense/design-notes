---
name: project-design-sync-20260923
description: "2026-09-23 Design Sync (Jackson, Ryan, Dominic) — AI-use policy, Ryan's 'no design needed' shipping audit, BlackSky point-tasking direction, Rowan card states verdict (accessibility-first, glow/shadow next steps), Collection Orchestration stall, tasking-bar concept, Robinhood testing"
metadata: 
  node_type: memory
  type: project
  originSessionId: c20e1b0d-5e59-4c49-8f71-b6ce39b3da76
  modified: 2026-09-23T20:46:05.858Z
---

Granola meeting "Design Sync," 2026-09-23 1:00pm MDT. Jackson, Ryan Arnaudin, Dominic.

## AI Use Policy
Core principle discussed: anything posted under your name should meet your own quality bar — "AI first" should never mean the recipient is the first one to actually read the AI's output. PRDs flagged as the worst current offender (verbose, abstract, hallucinated "contracts," no real UX or hard requirements). Split by audience: meeting notes/status/weekly summaries — AI-as-is is fine; messages and long-form writing meant to be read and understood — needs human review and voice. Design's specific bind: AI helps ideation/gap-finding but hasn't meaningfully sped up production-ready hand-off work, while devs/PMs ship faster with AI — design pace hasn't kept up. Framing that helps when sharing early AI-assisted work: label it "diverging, not converging."

## Ryan's "No Design Needed" shipping audit — direct follow-through on his morning complaint
Same concern Ryan raised earlier today in [[project_rowan_tasking_recommendation_cards]] (undocumented features shipping) — he came to this meeting with an actual compiled list:
- SIS tri-stereo (two vs. three image stereo): misaligned radio buttons, no design input.
- Point tasking (SIS past selection): eng added a pin with no design involvement — users lost AOI access as a result.
- AOI auto-sizing rules: undefined UX behavior between 25–144 sq km (thermal footprint range).
- Rowan welcome "continue previous conversation" rolling card: appeared with no warning.
- Sample images / resolution slider: a design *did* exist but implementation didn't follow it, and new providers have been added since.

**Goal stated, not yet built:** a process to catch these earlier — either a private ping to design before a public Slack test, or an earlier gut-check conversation, with size-based triage to decide how much design involvement a given change needs (echoes his own idea from this morning's meeting).

## BlackSky point tasking — real direction landed
Current state: confusing (circle locked inside a square, misleading coverage bar — user can't tell what's guaranteed vs. not). Dominic: customers will likely just avoid BlackSky entirely if left as-is.
**Agreed direction:** locked, provider-restricted circular AOI for now — draggable, fixed footprint, no dual-shape (user-AOI + provider-AOI) confusion.
**Broader problem named:** point tasking is inconsistent across providers today — SAR uses a circle (really a point), past selection uses a blue pin, BlackSky an orange circle — same underlying model, no standard pattern.
**Solutions floated, not decided:** a dedicated point tool in the AOI toolbar; making point-based definition the default mode so users can cycle providers and see footprint change; a warning when switching to a point-only provider after a custom AOI is already drawn; excluding BlackSky from auto-recommendation until this is resolved. Edge case flagged: irregular custom shapes where the centroid falls outside the shape. Constraint: if SkyFi auto-selects BlackSky, the provider AOI must fully encompass the user-drawn AOI.
**Owner:** Dominic — explore locked circular AOI for BlackSky now, design a unified point-mode pattern later covering SAR/past-selection/BlackSky together.

## Rowan Card Design Review — directly relevant to [[project_gray_card_hover_pattern]]
- **Two card types reconfirmed**: gold (Rowan-guided) vs. gray (non-Rowan, exits to an external surface). Risk named: new users seeing mixed gold/gray without context may be confused — **accepted as an initial tradeoff, not being redesigned away**.
- **Dominic's concrete, not-yet-built ask: add an external-link-style icon to gray cards** as a visual affordance signaling "this leaves Rowan." Not implemented in any of today's rebuild work — worth adding.
- **Open, unresolved question**: do gray cards belong in Rowan at all long-term? Depends on whether Rowan becomes the home/welcome screen. Nasko (Atanas) committed to wiring up A/B testing on the welcome screen to get real data before anything gets removed. Context: today's welcome-screen cards were originally repurposed from RESIN (a customer wanted "recent projects") — may not be the right pattern for commercial. Existing click data (~1-2 months old): anything requiring login goes largely unclicked on welcome; samples need more prominence.

## Card States and Visual Design — the actual verdict on the Active-state contrast debate
- **States confirmed as the right set**: Default, Hover, Active, Disabled.
- **Disabled**: "opacity reduction works well, straightforward" — validates the fade-based approach already built.
- **Active (gray card) — the exact debate this session's build already resolved toward accessibility**: "White text more aesthetically pleasing but fails accessibility; Black text more accessible but feels heavy; also causes a white-to-black text flip across states." **Ryan's own prototype: the text-color inversion on click reads less jarring than expected, and gives clear click feedback.** Dominic: lower-contrast text might be tolerable in Active specifically since it's a split-second interaction.
- **Resolved general principle, stated plainly: "accessibility first — defer to contrast requirements when aesthetics conflict."** This directly validates the white-forced-text-on-Active decision already built throughout today's variant-set rebuild — don't second-guess that choice, it's the team's own stated tiebreaker.
- **New, not-yet-explored ideas** (real action item, assigned to Jackson): inner shadow for a "depressed/pressed" tactile feel on Active; drop-shadow iteration generally.
- **Ryan's direct feedback on the gold Rowan cards, not yet addressed in today's rebuild**:
  - Tertiary text contrast too low (traced to a Chakra dark-mode default).
  - Title hierarchy needs strengthening.
  - **A glow effect exists on the card's Default state that reads as "too alive," competing visually with the Rowan input box.** Hover's glow level is what Ryan wants Default dialed back to — "default should be dialed back unless the Rowan box gets the same [glow] treatment." **This glow/shadow dimension was not touched at all in today's fill/opacity/z-order rebuild — a real gap to pick up next.**

## Collection Orchestration — stalling on requirements clarity, not blocked on scope itself
Today's engineering kickoff (separate meeting, [[project_collection_orchestration]]) "went well, first iteration approved." But the *next* step (multi-AOI) is losing people in discussion — stakeholders/eng unclear what's needed from whom, requirements not clean enough to drive alignment. Multi-AOI's actual case still isn't fully justified: **Dominic floated that "My Areas" with tagging/labeling might solve the same underlying problem more elegantly than true multi-AOI**. Ryan's counter-proposal: scope a small, concrete slice first (e.g., "select two AOIs, task to the same optical specs over a month") rather than debate the abstract case further. **Suggested question for Yordan: does he think the team is actually aligned on scope/requirements — if not, what's needed to get there?** Dominic to explore alternative approaches before committing further to the multi-AOI path.

## Tasking Bar / Context Header — new concept, no mockups yet
Ryan floated evolving the current static provider-context header (e.g. a Satellogic strip label, or an analytics banner) into a **dynamic heads-up display** — surfacing AOI info, project context, or multi-AOI selection state interactively in that same space, potentially with "back to project" navigation (iOS-style back-to-app label) when ordering from inside Projects. Flagged as a concept that could unify several open threads at once (strict AOI sizes, multi-AOI selection, point mode, project context) — worth exploring in parallel, not urgent.

## Robinhood testing + misc
- Jackson set up with an iOS test account, 53 prompts to work through; Kim estimated ~3 hours; images scoped out of this build. Android available for release but not confirmed for the test build.
- **Ryan left comments on the Customizer / admin-settings design file — Jackson to review** (ties to [[project_rowan_customizer_build]]). Also floated: some capability toggles (e.g. web search on/off) may already be outdated given how LLMs now handle routing internally — relevant context for the "should Capabilities have sub-categories" question raised earlier today.
- GitHub repo approval for the ATAK/TAK plugin PR blocked on Ryan sorting permissions with Guillermo before Dom can approve.

## Action items
- **Jackson**: iterate on Rowan card states — inner shadow / drop shadow / contrast variants on Active/Hover, accessibility as the baseline (not yet started).
- **Jackson**: review Ryan's Customizer comments on the admin/settings design file (not yet done).
- **Jackson**: complete Robinhood testing, 53 prompts on iOS.
- **Dominic**: explore locked circular AOI for BlackSky; design a unified point-mode pattern later.
- **Someone**: check in with Yordan on Collection Orchestration scope/requirements alignment.
- **Ryan**: resolve GitHub repo permissions with Guillermo so Dom can approve the plugin PR.
