---
name: project-design-sync-20260930
description: "2026-09-30 Design Sync (Jackson, Ryan, Dominic) — sub-orgs/individual-org critique-ready, My Areas labeling question, Collection Orchestration BlackSky multi-capture pushed back as likely infeasible, blocker doc to Jordan planned, Rowan Resources/Skills adoption data, Projects one-pager still hand-wavy, selected-bg color published"
metadata:
  node_type: memory
  type: project
  originSessionId: 025744e5-d2c8-4174-b96c-0979837ee092
  modified: 2026-09-30T20:10:23.014Z
---

Granola meeting "Design Sync," 2026-09-30 1:00pm MDT. Jackson, Ryan Arnaudin, Dominic Distretti. First run of Asya's new weekly critique cadence — see [[reference_skyfi_planning_cadence]].

## First critique items (Asya's new cadence) — both basically ready
Asya asked for the first 2 "critique" items this week: **Sub-Orgs** (Daniel's comments addressed the day before, one open thread — Jackson still needs the actual CSV format spec from Asya, doesn't block anything) and **Individual→Org transition** (see [[project_individual_to_org_transition]], already built to the extent of Asya's comments). Ryan: both effectively ready to go.

**Pattern-alignment gap named by Ryan, still unresolved, not just about these two files:** engineering builds to "the intent," not always the exact visual/behavior — alerts (inline vs. toast), stepper, and link styling (design system uses black-underline links; some code still uses blue) have never been fully reconciled with the frontend guild. Fix going forward: stop overriding locally in code — update once in Figma, once in code, so overrides (the same problem that produced today's inconsistent all-caps/mixed-case/lowercase buttons) don't recur. Daniel (eng) engaged directly on the sub-orgs review comments — a good sign; historically he sometimes just quietly ships something days later without saying so.

## My Areas (Collection Orchestration's saved-AOI piece) — Dominic's open question
Dominic spent the afternoon on Collection Orchestration screens for **My Areas** (saved AOIs), continuing off [[project_bulk_delete_my_areas]]. Central unresolved question: is the labeling/tagging concept he's drawn **over-engineered**, or should it be scaled back to the simple flat-name pattern **My Orders** already uses? Ryan: worth showing with that exact question attached, and pinging Mike/Asya for their original intent behind the tagging idea. Also needs: **mine vs. org** filter, and **watched / not-watched / auto-order-configured** filters (still first-draft). Due to be in a "more ready state" by tomorrow (2026-10-01) for the new critique cadence's product weekly. Dominic will send Ryan screenshots for an async look today/tonight.

## Collection Orchestration — BlackSky multi-capture idea likely infeasible, team pushing back on Jordan
Recapping a same-morning conversation between Jackson, Dominic, and Jordan (Product) — see [[project_collection_orchestration]] for the full Round 25/26 Figma build context. Today's design sync is where the team decided **not to keep building toward it as-specified** without concrete requirements:

- **The ask:** when a point-based provider's footprint (e.g. BlackSky, ~9 km²/3km-square) is smaller than a larger user-drawn AOI, let the user add multiple captures/passes to progressively "color in" more of the AOI — Dominic had drawn a rough concept (second capture-attempt date box appears when clicking "add another capture").
- **Ryan's real-time pushback:** this may not be technically achievable at all — BlackSky's guaranteed footprint orientation/shape is unknown (could be a rotated rectangle, not a circle; the circle currently shown is only a stand-in for "we don't know the orientation"), so neither the % coverage of a single footprint nor how many footprints are needed to fill an AOI can be reliably calculated ahead of time. Concrete numeric example walked through live: a 9km²-circle inside a 25km² AOI reads as if it covers 2.25km² of usable area, but the *actual* delivered footprint could be an oriented rectangle covering something like 2.45km² instead — genuinely unknowable pre-capture.
- **Named as the deeper root problem:** point tasking today is already handled three different, unreconciled ways per provider (SAR circle, satellite-pass-selection blue pin, BlackSky orange circle) — the team hasn't yet stepped back and designed point tasking holistically across the platform, and layering multi-capture-per-AOI on top of that unsolved problem compounds it further.
- **Also surfaced, and reconciled with the 2026-09-30 morning Collection Orchestration sync** ([[project_collection_orchestration]] Round 25): the user-drawn AOI must stay immutable on the map regardless of phenomenology/provider switch — Jordan's stance, already decided as a real design principle that morning; today's conversation treated it as one more example of Jordan proposing things without writing the actual constraints down first.
- **Near-term fallback agreed:** don't try to solve multi-capture-per-AOI now — route to a provider that *can* cover the drawn AOI in one shot (e.g. Planet/Satellogic) when the AOI is large; a point-based provider like BlackSky stays scoped to "select a point, get a guaranteed radius around it," nothing beyond that guarantee promised.

**Broader process complaint, the meat of this conversation:** Collection Orchestration has had 5–6 substantively different visions discussed since early September, no PRD or PRD-equivalent exists, and the one "game plan" doc Jordan published earlier is stale. Dominic and Jackson agreed the project currently reads as "building the plane while flying it" — designs are already being shown to eng (a kickoff meeting happened) while the underlying concept is still shifting conversation to conversation. Cody was supposed to kick off a recurring meeting series to wrangle this (mentioned to Dominic a few days prior) but hasn't started it yet; the dev team reportedly told Cody they weren't ready to meet, unclear if that's capacity or that the requirements aren't well-defined enough yet.

**Decided next step:** Jackson will write a short doc/message (couple of paragraphs) summarizing the blockers/questions surfaced in this conversation — framed as "we need clearer guidance on next steps and here's why, based on things we've tried that aren't working" — and post it to the **#product-internal** Slack channel (Ryan's suggestion; no dedicated Collection-Orchestration channel exists yet, work is still happening in back-channel DMs). Dominic will review/edit before Jackson posts. Ask should be neutral/collaborative, not accusatory: "seeking clarity on what problems we're solving and in what order the roadmap blocks are — we're having trouble breaking the big chunks down." Dominic separately has a new standing weekly 1:1 with Jordan (Thursdays, first one 2026-10-01) where this can get a fuller pass.

## Ryan's Rowan Resources project — wireframes + Skills adoption data (new area, not previously in memory)
Ryan shared early wireframes + a one-pager for a "resource tagging" concept, folded conceptually into a broader **Rowan Resources** idea (skills, resources, implicit/explicit context) — a new plus-menu lane in the Rowan input area meant to expose this. Not concrete UX guidance yet, more a conversation-starter.

**Core design concern Ryan flagged:** tagging a resource (a saved AOI, an image, an order) on the SkyFi platform risks leaning hard on **recognition-over-recall anti-pattern** — forcing a user to remember an exact naming convention/parameter to retrieve something later, rather than recognize it from a list.

**Adoption data pulled for the existing, already-shipped Skills feature (same underlying risk class):** in the period checked, roughly 2 dozen menu-open impressions across ~12 distinct customers, and **zero customers have ever actually executed a skill**. Ryan's read: Skills is currently a hidden, power-user-oriented feature with essentially no usage — the same failure mode Resources risks repeating unless given real UI exposure (the new plus-menu lane is meant to at least surface it visually, though that alone may not be sufficient for a technical/power-user feature). Fuller review planned for next week.

## Projects / Workspace Row one-pager — still not concrete
Ryan also has a one-pager on "projects and workspace row" from workshop conversations — flagged as still "very hand-wavy," nothing concrete drawn from it yet, Ryan to read it after this call to gauge what's actionable. Jackson admitted he'd only skimmed it briefly and doesn't feel he knows enough about **Projects** yet to start building — wants more context before diving in. Ryan's guidance: **Asya's Friday presentation is the best/most-definitive current source of truth on what Projects actually is today**; beyond that, Projects is safe to explore hands-on since it's non-destructive (pulling datasets into a test project doesn't touch underlying data — see [[reference_workspace_projects_design]] for the existing real mockups to reference).

## Design system — selected/highlighted background color published
Constellation had drifted: the "BG Highlighted" / selected-background color used a darker "creamsicle" custom value in Figma that didn't match what's actually live in prod. Root cause: during earlier white-label work, prod's selected-background colors were consolidated into one consistent value, but design and engineering each independently picked a different one when doing so, so they silently diverged. **Decision: align Figma to the lighter value already live in prod** (not the darker custom one) — Jackson to overwrite the custom color with the Constellation token value and republish. Colors, components, and text styles are now all published in sync as of this meeting. See [[feedback_constellation_publish_workflow]] for the general publish-discipline rules this follows.

## Small notes
- Gemini API costs confirmed negligible for whatever Ryan's personal tool is (~$1.23 in a high month); Gemini 3.5 Flash/Light now available, Ryan on 3.5 Flash already, Jackson pointed out the newer "3.5 light" option exists.
- Ryan has unreviewed Slack comments on Jackson's individual-org design-system work; will do a pass and flag anything ready for another look.

## Action items
- **Jackson:** write the Collection Orchestration blocker/clarity-request doc, send to Dominic for edits, then post to #product-internal.
- **Jackson:** ping Asya again for the CSV format spec (sub-orgs bulk invite).
- **Jackson:** overwrite the custom "BG Highlighted" color with the Constellation token and republish (colors/components/text styles now all in sync).
- **Dominic:** get My Areas screens (labeling + mine/org + watched/auto filters) into a more ready state by 2026-10-01 for the product-weekly critique; send Ryan screenshots async today.
- **Dominic:** raise the My Areas tagging question with Mike/Asya.
- **Ryan:** read the Rowan/Projects one-pager this afternoon and gauge what's actionable; do a pass on unreviewed Slack comments on Jackson's individual-org file.
