---
name: project-design-sync-20261102
description: "11/2 Design Sync (Jackson/Ryan) — Memory PRD audit vs Figma (red kill button + org copy still TODO before Rosie review), CO three-panel view confirmed as Jackson's favorite + Jordan feedback pending, multi-select patterns for Projects/My Areas, Tasking Revamp ~80% + bugs, File menu consolidation question"
metadata:
  node_type: memory
  type: project
  originSessionId: ec752ce6-5df5-4174-a111-5cee44cf9e74
  modified: 2026-11-02T21:28:06.827Z
---

Design Sync 2026-11-02 (Granola id `104b41af-7d63-49f6-9eba-716e194dda7e`), 1pm MST. Attendees: Jackson, Ryan only (Asya/Mike/Kim out this week).

## Memory PRD Review
Rosie finalized the memory PRD (note: a different name than "Nasko"/Atanas Balevsky, the PM listed as author on the Confluence doc itself — not yet reconciled, could be two different stakeholders in the review chain, don't assume they're the same person). Jackson spent ~1.5 hrs cross-referencing the PRD against the Figma designs same-day — this is the same audit covered in [[project_rowan_admin_settings]]. Section 6.3's frontend-surfaces flowchart (the diagram Jackson worked from to drive the actual Figma builds) was the most useful artifact. Figma flows were adjusted to match; review was still ongoing as of this meeting, with comments to follow once complete.

**Two concrete, agreed design tweaks still outstanding, assigned to Jackson as an explicit action item ("finish memory PRD review and prep for Rosie audit"), target end of day 11/2 or tomorrow morning 11/3, then show Rosie:**
1. **"Turn off memory" button should use a red kill-button treatment** (destructive action), not the plain black Solid Primary button currently used on both switch-off confirmation dialogs and the Clear Memory dialog. Checked the design system: there is no dedicated destructive/kill Theme on `Buttons/Button` (only Primary/Rowan) — this will need either a color-token override on the existing Solid Primary button (bound to a real error/red semantic token, not a hardcoded hex) or confirmation from Ryan on the intended pattern, since no existing "kill button" component was found.
2. **Org-level copy needs a rewrite** to make unmistakably clear the action applies to the whole organization, not just the admin's own personal memory — current copy ("Rowan deletes the memories of all members in this organization...") may still need tightening per this note, even though it already names "all members."

## Memory Settings Design Updates
Directly matches the Figma build done this same session, confirming the two items above are the only known outstanding gaps against today's sync:
- Enable Memory toggle added to the org-wide list, defaults on — matches what was built in `Org-Wide Memory (Admin)` today.
- Disabling triggers a warning that turning off deletes all memory for the entire org — matches the org switch-off confirmation dialog built today.
- **"Individual customization frame likely redundant now that Members Settings covers it"** — this almost certainly explains why the "Memory Explorations - Admin (Personal)" duplicate section had already vanished from the file mid-session today before this agent could delete it itself; Ryan was evidently removing it live around/after this meeting.
- Org-level model/provider selection (Gemini, Claude, ChatGPT) is admin-only.
- API account selector is also admin-only, feature-flagged to trusted partners only.

## Collection Orchestration Explorations
Covers the same full-screen AOI Management Dashboard work built in [[project_collection_orchestration]] earlier the same day.
- **Three-panel list view (AOIs + provider options + comparison data) confirmed as Jackson's favorite** of the three concepts explored (the other two: full-screen AOI view, floating provider panel) — validates the "list style" Provider Options direction built and kept this session.
- **Open question, not yet resolved**: should the left (AOI table) panel gray out during multi-select/Apply-to-All, or allow "apply to selected" to stay fully interactive? This is a real follow-on to the Apply-to-All mechanism built this session — not yet answered.
- Ryan suggested a left-to-right CTA flow: configure → apply → add to cart, as the guiding interaction order.
- **Jordan saw the Figma file this morning, reacted positively but briefly** — Jackson's action item: ping Jordan for fuller feedback, aiming for a response by tomorrow (11/3) so the team can decide next steps on the dashboard explorations.
- Multi-select for **Projects**: two concepts (top button vs. bottom action bar) — bottom action bar preferred (bulk delete, bulk add to tasking); top button's concern was layout shift switching single→multi-select. Ryan has "explore multi-select toolbar" on his own to-do, flagged Chakra's floating/context toolbar as a candidate. Scoped as v2.2, possibly bumped to v2.3 — waiting on Asya.
- Multi-select for **My Areas**: click-to-select wins over the older slide-to-select approach. Select all/deselect all becomes useful once Dom's filters work lands. Currently limited since only one area can display on the map at a time — multi-select pairs better once multi-area map display exists. Reference file: "My Areas Labeling, Filtering, and Sorting" (Dom's designs). Upload button likely moving to the toolbar per Dom's direction — Ryan to confirm.

## Projects Updates and Tasking Revamp
- Tasking Revamp is **live**, ~80% polished, needs a cleanup pass — Luke flagged feedback; the team members who built it are currently out. Ryan logged bugs, including a path-selection issue recently introduced.
- New cart cards are live in production: tabular properties view on the interstitial cart confirmation and in-cart; an accordion/expander added for data-heavy items like path selection. Daniel gets additional feedback via Ryan; Jackson to flag anything else he notices.
- Resolution tab: range view is now default, categories view also available. **Bug, logged as high priority**: switching providers (e.g. Vantage → Planet) breaks the view. Ryan reached out to Ann Carter re: SIP testing with new Vantage products.
- **File menu / import-export consolidation — open design question, not yet resolved**: exporting a project package (zip) prompted a rethink of where import/export actions live. Concept 1: a "File" mega-menu top-left consolidating imports, exports, AOI upload. Concept 3: an icon toolbar for the same actions. Jackson leans toward the dropdown for space efficiency; Ryan's suggestion is a hybrid — dropdown for labeled/infrequent actions, toolbar for recognizable ones (undo/redo). Import is currently top-right, a known discoverability problem; moving it left is the plan. Asya to weigh in on final direction.
- Segmented controls swap is complete and synced everywhere, with a flexible right-side slot reserved for a read/unread badge.
- Annotation work (was Adam's package) is now uncertain following Adam's departure from the team.
- Constellation component library: a batch naming-compliance pass was done via Claude — every component should now have descriptions, synonyms, and no unnamed properties. Relevant to [[reference_design_system_component_naming_standards]] and [[project_design_system_audit]].

## Priorities and Next Steps
- **On hold / holding pattern**: point-based tasking, Drive (possibly cut entirely), annotations.
- Ryan to review Kevin's Mendef feedback (shared by Mike) for familiarity — flagged important by Mike, no product owner has picked it up yet.
- **Cadence confirmed**: Jackson owns Collection Orchestration, Ryan owns Projects; both pick up Constellation work as capacity allows.
- Asya back next week (week of 11/9); Mike and Kim both out this week (week of 11/2).

## Action items
- **Jackson**: ping Jordan for Collection Orchestration feedback, aim for a response by 11/3.
- **Jackson**: finish the Memory PRD review/cross-reference, fix the red kill-button treatment and the org-level copy, then do one final pass before showing Rosie.
- **Ryan**: review Kevin's Mendef feedback.

## How to apply
The two Memory PRD fixes (red kill button, org-copy rewrite) are the only concrete gaps left against today's Figma build in [[project_rowan_admin_settings]] — pick those up first next time Memory work resumes, before the Rosie review deadline. The Collection Orchestration open question (left-panel gray-out vs. apply-to-selected during multi-select) and Jordan's pending feedback are the live open threads for [[project_collection_orchestration]] — don't assume either is resolved without checking back in.
