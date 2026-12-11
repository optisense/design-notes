---
name: reference-rowan-event-tracking
description: "How Rowan UI events are tracked in Snowflake (raw BTN_PRESS_SAFE view vs clean table), what each Rowan event ID means, and the 2026-11-10 shortcut-click numbers"
metadata:
  node_type: memory
  type: reference
  originSessionId: f61253e5-cf45-48c8-a955-535df2d34046
  modified: 2026-11-10T15:08:21.319Z
---

Rowan button events fire from `optisense/skyfi-web` (`packages/ui/ui-components/chatbot/`, via `reportChatbotButtonEvent` in `hooks/useChatbotSegment.ts`) as Segment `BTN_PRESS` events with `screenName='Rowan'`, `actionItemID`, plus extra props (e.g. `title`, `sessionId`, `fullscreen`).

**Use `PROD_SKYFI_DWH.WEB_APP.BTN_PRESS_SAFE` (raw view), not `MOZART.BUTTON_PRESSES_CLEAN`, for Rowan work.** The clean table only has `ACTION_ITEM_ID`, `CONTEXT_PAGE_PATH`, `USER_ID`, `ORIGINAL_TIMESTAMP`, so it drops `TITLE` (which button), `FULLSCREEN`, `SESSION_ID`, `SCREEN_NAME`. Both use email as `USER_ID`; logged-out events have null `USER_ID` and only `ANONYMOUS_ID`. `WEB_APP.ROWAN_EVENT` / `TRACKS` are a different, tiny stream (no button labels), not useful for this.

**Event meanings (decoded from source):**
- `rowan_greeting_bookmark` = the "Know what you need?" shortcut buttons on the Rowan greeting screen. Button identified by `TITLE`: "Explore Existing Images", "Task a New Image", "View My Orders" (plus zh-TW titles like 探索現有的影像, 委託拍攝新影像).
- `rowan_greeting_order` = the "Pick up where you left off" order cards (NOT the shortcuts, despite the name).
- `rowan_welcome_shortcut` = different suggestion chips that send a message to Rowan (not navigation).
- `rowan_open_chatbot` = explicit sidecar open. `rowan_toggle_fullscreen` carries `FULLSCREEN` true/false. There is no "open" event for the full-page `/welcome` greeting, so full-page entry can't be measured directly.
- `rowan_start_new_session` fires on every mount (~198k events), so it is not an entry signal.

**Findings, 90 days to 2026-11-10, `@skyfi.com` excluded, no bot filtering:**
- Shortcut clickers: 2,425 visitors (237 logged in, 2,188 logged out), each clicked once. Explore Existing Images 1,755 (146 in / 1,609 out), Task a New Image 507 (46 / 461), View My Orders 163 (45 / 118).
- 99.4% of clicks are on `/welcome` (full page); only ~15 clicks from other pages, so the sidecar effectively produces none.
- ~95% of shortcut clickers had no sidecar-open or fullscreen-expand event (already on the `/welcome` greeting). Only 119 also opened/expanded at some point (not session-ordered).
- "Rowan-active" universe (opened sidecar, expanded, sent a message, or clicked a shortcut): 53,108 visitors (10,779 in / 42,329 out); shortcut clickers = 4.6% of it (2.2% logged in, 5.2% logged out). Logged-out volume is likely inflated by bots and cross-device duplicates.

**Most important non-chat Rowan flow (2026-11-10): the logged-out sign-up gate.** Anonymous visitor sends a prompt (`rowan_send_message_anon`, 41,104 visitors/90d), hits `rowan_register` (12,970) or `rowan_login` (4,973), then `rowan_send_pending_message_after_login` fires (10,932 users, 10,567 brand-new accounts within 24h). Since the gate launched 2026-08-26: 10,610 of 17,129 new unlocked non-skyfi accounts (62%) came through it; 452 of them (4.26%) later bought a paid commercial item vs 597 of 6,519 (9.16%) for all other signups (43% of paid buyers among new accounts; not revenue, not causal). Runners-up: Rowan archive cards, 4,799 users clicked, 615 added to cart, 77 later bought paid commercial; action buttons are 66% "View All Existing Imagery" (3,882 visitors) and 22% cart navigation.
