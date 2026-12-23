---
name: profile-settings-screen-archive-20261222
description: 12/22 Profile/Settings page in Screen Archive rebuilt in two sections; prod popover vs new Settings panel; Bulk Invite question open
metadata:
  type: project
---

Screen Archive (JEIDeLGcOeibHPtYAP1vaQ) page "🟡 Profile/Settings": old raw capture 329:4570 left in place. New sections at x=2200:
- **1 · Prod today (12/22)** (935:26366): 1.1 Profile Menu popover over My Areas, 1.2 Personal Information. Prod facts: profile is now a popover (My Settings: Personal Information, Manage Payment, Manage Mobile Balance, Notifications, API Keys Management; My SkyFi: My Analytics, Social Logins; Log Out). Route /profile/edit. Side nav shows PRO badge on Jackson's account (so the FREE badge hidden on My Areas frames was a guess; unhide/swap to PRO).
- **2 · New design** (934:24162): Constellation App/Settings/Panel (Individual + Org), User Profile Card, Item; Individual-to-Org states (Request, Pending, Rejected, Accepted) from file 0DfP4O5oWt8xge3OjfHds2; Staging Navigation Panel/Tabs Panel (Member, Org Admin).
Constellation Settings page (node 2133:3018) holds the canonical Settings components; Staging Tabs Panel/Settings Tab/Profile Identity Card/PRO are the Sub-Orgs-era versions.
Pending/Rejected badges are Data Display/Badge solid orange/red placed absolute over the Item row (Item has no badge slot).
**Open:** whether to add the Bulk Invite CSV flow (Sub-Orgs file NI6O4PqZLJfqHnGRgcpVSD, page Bulk Import v2, 23 frames) as a third section.

**Build notes (12/22 end of day):** sections placed at x=2200 (1 above 2). Frames 2.1-2.5 use Constellation App/Settings/Panel (Individual) + User Profile Card (name/email/initials set to Jackson Jewett); org row added by cloning a My Skyfi Subtitle+Section inside the Dynamic Content slot. App/Settings/Item has no description or badge slot, so "Request an Organization" is single-line and Pending/Rejected badges float absolute over the row. Prod popover card hides the Verified/Pro badges. Menu instance needed maxHeight=null to avoid clipping.
**Follow-ups:** unhide the side-nav plan badge on the My Areas frames and set it to PRO (hidden 12/22 on a wrong guess); decide on Bulk Invite section; ask Ryan about an Item badge/description slot.
