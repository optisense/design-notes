---
name: project-design-sync-20261005
description: "Design Sync 2026-10-05 (Jackson, Ryan, Dominic) — new product-design cadence kickoff, Constellation publish confirmed, Nasko-bot doc-corruption incident, Robinhood/Luke aside; cross-links to the topic-specific memories spun out of this sync"
metadata: 
  node_type: memory
  type: project
  originSessionId: 0c44ad4c-207a-4d22-8624-1f3c7f65d3d4
  modified: 2026-10-05T20:16:49.732Z
---

Design Sync, 2026-10-05, Jackson Jewett / Ryan Arnaudin / Dominic Distretti. Most substantive content got its own dedicated memory file (cross-linked below) — this file holds the sync-level items that don't belong in a topic file.

## New "product design commit" cadence — first call is tomorrow (2026-10-06)
Formalizes the weekly cadence previously only announced/half-started (see [[reference_skyfi_planning_cadence]]). Format: each PM brings their top problem(s) for the week, **8 minutes per lane**. Goal: establish a shared "what's due this week" queue that design can check against on Monday or Wednesday (exact days still unsettled — current Tue/Thu meeting slots don't give much span between "get assigned work" and "check in," unlike the original Monday-assign/Friday-check-in intent). Jackson explicitly wants this: he flagged he currently has no hard-due-dated work assigned and is mostly self-directing priority, so a real weekly queue would help him know what's actually expected by when. **Still unsolved, called out again**: how to expose design work-in-progress and its current state to the rest of the org — Ryan confirmed this is still on the team's plate, not yet figured out.

## Constellation publish confirmed clean; components now span multiple pages by category
Ryan confirmed Jackson's big Friday tasking-components publish is "all buttoned up" as far as he knows (Jackson will re-check, hadn't looked since Friday 5pm). Separately, Ryan published: Settings components migrated from the Sub-Orgs file (rebuilt using slots), and updated docs Friday afternoon — notably the **Component Naming Standards** doc, which Ryan had been drafting with local, unpublished changes Jackson didn't have visibility into while doing recent work (Ryan's own acknowledgment: "sorry you had to work without that"). **Practical reminder going forward**: components Jackson published got reorganized across multiple Constellation pages by category per Ryan's callouts (e.g., some tasking-related components actually belong on a Forms or Lists page, not Tasking) — check all relevant pages, not just Tasking, when looking for something. Expectation going forward: pull from these real components for new work, and backfill old screens to use them when time allows.

## Nasko's LLM-assisted doc edits corrupted text in a live Confluence page — real incident, not yet fixed
Ryan found that a reply/edit made by Atanas Balevsky's ("Nasko's") bot on an RWN-prefixed Confluence page literally shredded existing text — replacing roughly every other letter with reused characters, in multiple places on the same page (found in the `@resources`-related page area). Not an isolated glitch — happened "in a few different places" on that page. **Not yet fixed as of this sync.**

**Standing policy this confirms, worth remembering generally**: Ryan is explicitly hesitant to read too much into any of Nasko's Confluence doc updates unless Nasko has *directly sent them out* — his reasoning is that unshared updates are "probably straight from an LLM" and may not be reliable yet. Treat any Nasko-authored PRD/doc update Jackson finds by just opening the page (rather than being sent it) with the same caution — cross-reference with [[project_rowan_projects_phase2_prd]] and [[project_rowan_resources_skills]], both Nasko-owned docs Jackson has been reading directly off Confluence. Jackson is sending Nasko the relevant Figma work ahead of their Wednesday (2026-10-07) call per Ryan's suggestion, rather than waiting on Nasko to share first.

## Aside: Robinhood partnership landed well; Claude+Slack+Granola workflow tip
Ryan saw Luke (CEO) over the weekend — Luke was "stoked" on the Robinhood integration's exposure, framing it as valuable for the next investment round and as a marketing claim ("we're the ones in the industry who partnered with Robinhood," ahead of Planet/Vantor) — see [[project_robinhood_collab_favicon]] for the actual build. Neither Ryan nor Dominic has frequent 1:1s with Luke, though he has an open-door policy. Separate practical tip from Dominic: he's been connecting Claude to both Slack and Granola meeting notes specifically to help himself prioritize and stay organized day to day — worth remembering as a workflow pattern Dominic actively uses and recommends.

## Related memories spun out of this same sync
- [[project_provider_selection_pattern]] — Dominic's "expected provider" design exploration (standardizing across Phase 1 Optical Tasking Revamp and Collection Orchestration), Jackson's up-chevron card-expand idea
- [[project_point_based_tasking]] — upcoming Wed/Thu cross-functional discussion, Ryan's point-is-simplest-geometry framing
- [[project_pass_selection_warnings]] — cloud-cover/off-nadir-angle warning pattern, the lost-Vantor-FastView-tooltip regression
- [[project_sfec3117_csv_bulk_invite]] — real dev-site bug findings from testing the bulk-invite CSV flow live
