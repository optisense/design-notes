---
name: project-design-sync-20261026
description: "10/26 Design Sync (Jackson/Ryan/Dom) — Luke's \"focus on core imagery\" mandate, SFEC-3216 accordion decision, range selector, point-based tasking rev, SkyFi Drive layout/cards + Projects integration"
metadata:
  node_type: memory
  type: project
  originSessionId: 42341f74-811e-4c30-9158-167307ada774
  modified: 2026-10-26T20:12:20.306Z
---

Design Sync 2026-10-26 (Granola id 35073e54-f169-4cb6-bd34-2dfc5ce0ad7f). Attendees: Jackson, Ryan, Dominic. Dom drove most of the agenda; Jackson and Ryan had nothing to present.

**Strategy (relayed by Ryan from Luke's roadmap review before board mtg):** stop "throwing things at the wall"; be the best imagery seller/provider, not a data-analytics co. Only build gov stuff with dollars attached (validated demand). Resin Phase 3 renewal NOT won; Black Bear delivered all contracted work, account may be reorganized under a different Taiwan client (Dom says not the end). Keep pulling on: SOCOM, commercial storefront, Taiwan, Robinhood V2/monitoring, direct gov sales, commercial sales feedback, Rowan. NATO important but must show traction. Andrew now oversees commercial + enterprise + gov sales; sales "top 5" feedback every other month. Jackson raised that strategy -> what-to-build translation is opaque; Dom: that's PM's job, trust them; Ryan: Andrew consolidation should make it more consistent.

**SFEC-3216 tasking sidebar accordions (Jackson's ticket):** Alicia saw customers click Advanced Options (does nothing), then hit back arrow and lose provider selection. Decision: Image Preferences always open, never collapses; Advanced Options and Tasking Preferences are independent click-to-toggle accordions. No auto-scroll; "people know how to scroll." All three flagged this in fresh-eyes onboarding feedback. Actions: Jackson comments decision on the ticket; all three confirm in Slack for dev (Angel); Dom strikes his earlier comment.

**Resolution range selector (tasking revamp P1, internal-only "new image V2" behind SkyFi login, Angel built it):** Alicia: users only care about the max/roughest end. Ideas: continuous slider, text inputs, don't disable slider while loading + skeleton loaders (Ryan: ~2.5s lockout, hidden min-gap). Max resolution + price threshold pairing: interesting, unresolved. Jackson pushed back on complexity, asked for usage data; consensus: ship current iteration, gather analytics, iterate. Jordan must weigh in on range-selector-as-default vs categories (Emil's thread). Ryan spotted an undesigned "very high" pricing info icon in the prototype.

**Point-based tasking (Dom's rev):** map toolbar moved left to free right side for Rowan; Ryan: conflicts with commercial floating panels. AOI menus moved under search for prominence: saved/org areas menu + draw-tools menu (5x5/8x8 center point, rectangles, polygon). Need text labels (accessibility, Jackson). "Enter Dimension" probably hide/remove. Needs buy-in from Jordan, Asya, Mikkel. See [[project-point-based-tasking]].

**SkyFi Drive (Dom's screens, in SkyFi General):** left filters favored by Dom + Jackson (Asya leans top, Ryan neutral). Cards: bring title/metadata closer, add border/shadow, cards should be focal point not filters, bigger headlines. Ryan's Constellation guidance: tertiary bg, primary cards, sm/md shadow that grows on hover/select. Color via chips (in-progress, optical/SAR, provider); active non-default filters turn gold (Jackson). Reduce repeated per-card elements, show on hover. Table alignment: text left, units/money right (Ryan to put in wiki; Dom's tables were centered).

**Drive x Projects:** "Import from Orders" becomes "Import from Drive"; Dom proposes full-screen Drive takeover and analytics preview as universal asset viewer. Jackson pitched a film strip / lightbox of selected-asset thumbnails at bottom; Dom liked it, worries about mosaic overlap and analytics layers. Ryan: punt until Drive map view defined; he pitched Kim/Asya replacing "View Highlights" with an auto-created untitled project. Mosaic/stitching still idea-phase (maybe pulled up from Q1): multi-preview/multi-buy first, stitching later (needs new backend layering). Ryan to share Mikkel's notes to design channel. Alicia idea: task to fill archive gaps.
