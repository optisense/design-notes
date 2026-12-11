---
name: co-footer-header-rollout-20261207
description: "Dec 7 2026 Collection Orchestration Figma rollout: Option 6 layout, new footers, multi-AOI headers, provider/list audit, Remove button pattern, open follow-ups"
metadata:
  node_type: memory
  type: project
  originSessionId: 2853a05d-41bf-4266-bff1-f1d99e5eb885
  modified: 2026-12-07T18:15:51.396Z
---

Work done 2026-12-07 in the CO Figma file (fileKey `VoE2GKSPRffYrw8ZUsF24i`, page " 🟡 Phase 2: Multiple AOI" `1279:28677`) after the Aspeya 1:1 (see [[project_aspeya_1on1_20261207]]). Layout chosen for the new multiple-AOI flow: **Entry — Option 6: Top Toolbar**. Node ids below are as of this date.

**Option 6 frames**
- `3465:15182` (compact): hid the duplicate "View Sample Images" under the image-type cards (kept the header link in the title bar's right slot, per Jackson). Footer = standard single-AOI compact footer (price left, 146px Add to Cart right).
- `3472:19555` (two-button version): footer with price right-aligned over an outline "Add to (1) AOI" + black "Add to All AOI's". Built from the Flow 5 footer `3167:72372`.

**Footers (new pattern)**
- Entry / single-AOI screens (13 footers: Entry Options 1-5, Option 6 compact, transition F/G/H, the two "Upload AOI's" screens): satellite icon, "Expected provider: **Vantor at 30 cm**" / "Likelihood of Capture: **72-80%**" (label Medium, value Semi Bold), price left, compact Add to Cart right, 136 tall. Reference: Phase 1 footer `716:24540`. Destination Variation E and `3472:19555` were deliberately left alone.
- Multi-AOI screens: two-button footer. The 5 step-through screens had "(1) AOI / All AOIs" segmented control + "Apply Settings"; replaced with the two buttons (186 tall). Their captions and the sticky ("Add to Cart becomes Next AOI" etc.) in section `3275:12814` still describe the old morphing-button idea and were not rewritten.
- Dashboard outline button label is now "Add to (1) AOI" (was "Add to AOI") on 8 screens.
- First line of the provider card "Review Recommendations" now uses library text style **Bold/Small** (key `e68617b74ee64c424070ae867851846d58401cc2`) plus the color variable from Jackson's edited footer `3029:44326`; rolled out to all 22 other footers on the page (including a few outside the flows: cart/button explorations, older drafts).

**Headers (16 multi-AOI screens in Flows 1-5 + step-through)**: title "Order Multiple Images", "View Sample Images" in the right slot (under-card copy hidden), multi-AOI grid-plus button next to a narrower search bar. The two "Upload AOI's" entry screens keep "Order New Image" (single-AOI state before multi mode).

**Provider/list audit**: selected panel provider now matches the list row on every dashboard screen. Fixes: Planet rows show 50 cm (Planet only offered at 50 cm in the panel); Warning screen `3199:81805` panel now has BlackSky 50 cm $1,200 selected to match the Hoboken list row; draw-flow Sabine Pass panel row set to Planet 30 cm $780. Open issue: the Provider Options panel uses the same four template options for every AOI, regardless of size.

**Remove button**: pattern frame `3339:3266` ("minimal until hover"): rest = Ghost variant, gray trash icon + "Remove"; hover = red solid (only in the pattern frame). Flow 3/4 "Remove from Order" outline buttons were switched to Ghost "Remove" with the gray color variables (they had leftover red overrides).

**Why:** getting the CO flow screens consistent with the Option 6 layout and the new footers before sharing with PM/eng.

**How to apply:** when asked to update CO screens, remember the entry-vs-multi split above and the stale step-through captions. Option 6 compact (`3465:15182`) was left compact; Jackson earlier asked about the stacked version for entry screens but never confirmed reverting it. Gotcha learned: [[feedback_figma_moved_button_stale_layout]]. Parent project: [[project_collection_orchestration]].

## Later on 2026-12-07 (supersedes the two-button footer above for multi-AOI screens)

**Price moved out of the sidebar footer.** On the 14 multi-AOI screens that have a Provider Options panel, each screen's price Summary now sits at the far right of the panel's action bar (after the buttons), per Jackson's draft `3490:122195` (Sandbox page, "Cart Button Exploration"). Sidebar footer is now 132 tall (card + two buttons). Ryan said on 11/30 that price after the CTA "flows a little reverse" but neither had a better layout; still unresolved. The two tasking screens without a panel (Flow 1 map overview `3029:44079`, Flow 5 "Adding 2nd AOI" `3167:72473`): the Flow 1 one lost its price (Jackson's live edit, not mine); the Flow 5 one keeps the price in its 186px footer.

**Footer buttons decision: both outline.** Jackson chose the "Alternative Footer Idea" `3399:20233` for all multi-AOI screens: outline **Apply to (1) AOI** + outline **Apply to All** (chevron on the second). Source: Ryan floated "both outlines" and "Apply" wording in the 11/30 Design Sync (tentative, "I don't know"; Jackson's toggle/segmented-control footer was rejected as more confusing than two buttons). Reasoning I gave: removes two competing black buttons (footer vs panel's "Add All to Cart"), "Apply" disambiguates from "Add to Cart (1)". Not user-tested; the planned feedback round with other people hasn't happened as far as I could tell. Aspeya flagged CO button hierarchy on 11/13.

**Price block cleanup.** Label is now "Total price:" (no km² / AOI count); block is exactly 40px tall (label line-height 14, price 24, gap 2) to match the 40px buttons, action bar items centered, bar back to 73px.

**Totals are now real sums.** Total = sum of priced AOI rows in that screen's own list; blocked/unavailable AOIs add $0. Examples: Flow 1 $10,410; Flow 2 warning $7,660; Flow 3 error $10,110; Flow 4 restricted $8,550; step-through Screens 1-5 = $9,160 / $9,460 / $9,460 / $9,460 / $10,410. Price format `$X,XXX.00` (the plugin's toLocaleString does not format; use a regex formatter). Open: step-through Screen 3 total still includes Hoboken even though it's "in cart".
