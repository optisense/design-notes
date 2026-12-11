---
name: project-order-detail-item-card-components
description: Order Detail page item cards (Staging 1834:2111) were plain frames; 12/11 built Orders/Item Card + 5 sub-components in a WIP section; cards 2-8 not yet converted
metadata:
  node_type: memory
  type: project
  originSessionId: 0ff9a3f1-50c7-4875-92a4-b1572bd71ec3
  modified: 2026-12-11T20:24:07.570Z
---

Order Detail Page (WIP) in Staging (`DeV14owQKvNZY4rz0tRkCo`, page My Orders, node `1834:2111`) was never componentized: header + Item Cards 1-8 + dependency wrapper were plain frames built from library atoms (Button, Badge, Order Status, Stepper atoms). See [[project_my_orders_audit]] for the page's history.

**Built 2026-12-11** in new section `Item Card components (WIP)` (`2527:2355`) on the same page, all cloned from the real cards so token bindings carried over:
- `Orders/Item Card/Progress Step` `2527:2411` (State: Done/Current/Future/Refunded/Failed; real Lucide icon instances, not detached glyphs)
- `Orders/Item Card/Progress Line` `2531:1088` (Style: Solid/Dashed/None; used nested inside each step)
- `Orders/Item Card/Progress Section` `2528:1147` (header + Steps slot, Expanded + Chevron props)
- `Orders/Item Card/History Entry` `2529:1250` (Kind: Dot/Icon/Refunded/Failed, Show Line)
- `Orders/Item Card/History Section` `2529:1267` (header + Entries slot)
- `Orders/Item Card` `2530:1323` shell (Actions, Status Row, Sections slots; text props Location/Item Label/Provider/Detail/Sensor/Resolution/Price)
- Proof instance `2531:1629` recreates Item Card 1 (Refunded) and matches the original; originals untouched.

**Mosaic detail card built 2026-12-11** (Option 3, Mosaic file `922:9445`, rebuilt in Staging from components): new `Orders/Item Card/Scene Row` set `2539:1155` (State Collapsed/Expanded, 836x82 / 836x284, published Connector, text props Title/Date/Resolution/Cloud Cover/Area), `Orders/Item Card/Scenes Section` `2539:1162` (Rows slot, 868x398), shell gained Show Actions, Show Sentence, Summary, Show Summary; assembled example instance `2539:1269` (868x845) matches Option 3. Scene title text is "Image N · Vantor" (Jackson changed it from "Scene"). Thumbnails are gray placeholders (no image fill in Staging; createImage not available). Complete pill needs `resetOverrides()` after swapComponent or it keeps the Refunded colors. Not yet swapped into the Mosaic file, not published.

**Not done:** cards 2-8 not rebuilt as instances (Failed, Analytics, No History, Open Data, Dependency wrapper, header); known open items: Item 8 status icon should be Icon/Status/Incomplete, Item 6 detail-row pairing is a judgment call; token audit of the new components shows raw text styles/unbound fills inherited from the original frames (counts include nested library content); not published, needs Ryan peer review per [[feedback_constellation_publish_workflow]]; Mosaic cards stay separate WIP.

**Gotchas hit:** slot children inside a NESTED instance cannot be removed ("Removing this node is not allowed"), so re-state default steps via setProperties (State, nested Style) instead; binding a TEXT property to a mixed-bold sentence flattens the bold, so the sentence is four text nodes (Sensor/Resolution bold); trailing spaces in autolayout text get trimmed, use U+00A0; replacing a library Line instance resets its stroke overrides (library default is blue), so lines became a local Progress Line set; hiding a first/last line with a visible boolean shifts the circle, use Style=None instead; `clone()` of a frame inside an instance slot does not persist, create a new frame + instances; getMainComponentAsync of a hidden/removed child errors, check node type first.
