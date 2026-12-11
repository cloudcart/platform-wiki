---
type: feature
nav_path: "Dashboard"
route_name: dashboard
route_path: /admin/
aliases: ["Customer Service Center", "Create a ticket", "Help center", "Your Account Manager", "Book a meeting", "Book now", "Book a meeting with the technical support team", "Support meeting", "Account manager meeting", "You have an appointment on"]
tags: [dashboard, support, account-manager, meetings]
plan_gates: ["csm_meetings", "support_meetings"]
created: 2026-12-11
updated: 2026-12-11
source_count: 3
---

# Dashboard — support and account-manager cards

## Purpose

The contact cards on the Dashboard: the **Customer Service Center** (support) card with its ticket and help-center links, the **Your Account Manager** card, and the two meeting cards that book a call with the account manager or with the technical support team.

> Part of [[dashboard]]. See the hub for the other Dashboard panels (onboarding checklist, statistics, charts, banners).

## Where to find it

Dashboard (`/admin/`). During onboarding the cards sit in the lower half of the page; on the full Dashboard they sit beside the statistics and charts.

## What the merchant can do here

### Customer Service Center (support) card

Shown to every store. Subtitle: *"For technical issues and questions related to the CloudCart platform."*

- **Status line** — *"All systems operational - View Status"* (green) or *"Some systems down - View Status"* (orange). Either opens CloudCart's public status page, `https://status.cloudcart.com/`, in a new tab.
- **Create a ticket** — opens the merchant's own e-mail program with a new message to `support@cloudcart.com`. A ticket is opened by that e-mail; there is no ticket form inside the admin.
- **Help center** — opens the CloudCart help center in the admin's language in a new tab: `https://help.cloudcart.com/<language>/support/home`.

Stores served by CloudCart Germany see the German support mailbox (`support@cloudcart.de`) on **Create a ticket**, and a chat button and a telephone button in place of **Help center**.

### Your Account Manager card

Shows the assigned account manager's photo (or initials), name, *"Certified CloudCart expert"*, and buttons for their phone (a `tel:` link, when a phone is on file) and e-mail (a `mailto:` link). When the plan does not include an account manager (`csm_meetings`), the card is blurred with *"Currently no account manager assigned to your store"* and *"Click here to upgrade"*, which opens the plan upgrade. Stores served by CloudCart Germany do not see this card.

### Book a meeting with the account manager

On the full Dashboard (after onboarding), when the plan includes an account manager and the manager has a booking calendar, a strip under the card reads *"Book a meeting with <manager name>"* with **Book now**.

1. **Book now** opens a window inside the admin titled *"Book a meeting with <manager name>"*. It shows the manager's own online booking calendar (an external scheduling page loaded in the window), with the merchant's e-mail and name already filled in.
2. The merchant picks a day and a free time slot there and confirms the booking on that page.
3. Back on the Dashboard the strip turns into *"You have an appointment on: <date> at <time>"* with **Accept**, which opens the online meeting's join link, and **Cancel**, which opens the booking's cancellation page in the same window.

The strip shows one booked meeting that is not cancelled and whose end time has not passed, so the join link still works a few minutes into the call.

The **Unicorn / Custom** card on the plan picker opens the same booking window; with no assigned manager it is titled *"Book a meeting with the sales team"* ([[plans-catalog-display]]).

### Book a meeting with the technical support team

A second strip, under the support card, appears on the full Dashboard (after onboarding) only when the plan grants support meetings (`support_meetings` with an allowance above zero).

- *"Book a meeting with the technical support team"* with **Book now** opens a booking pop-up for a 15-minute support call, with the merchant's name, e-mail and phone filled in. The merchant picks a slot and confirms in the pop-up.
- The confirmed booking is recorded on the store and counts against the plan's support-meeting allowance. The strip then shows *"You have an appointment on: <date> at <time>"* with **Accept** (the join link). There is no Cancel button for support meetings: a support meeting is cancelled from the link in the booking's confirmation e-mail.
- When the allowance is used up, the strip reads *"You have reached your plan limit of support meetings"* with **Upgrade**, which opens the purchase panel for more support meetings without leaving the Dashboard ([[plan-feature]]).

## Settings & fields

None on this screen. The cards follow:

- `csm_meetings` — account manager card unblurred and the manager booking strip.
- `support_meetings` — the support-meeting allowance (total, used, remaining).
- The account manager assigned to the store by CloudCart, and whether that manager has a booking calendar.

## Business rules

- Meeting times are shown in the admin's date and time format.
- The dashboard cards need the **Dashboard** permission ([[dashboard]] → visibility gate); a staff member without it sees none of them.

## Related

- [[dashboard]] — hub.
- [[plan-services]] — buying support meetings as a service.
- [[plan-feature]] — the purchase panel opened by **Upgrade**.
- [[plans-catalog-display]] — the Unicorn / Custom card's booking flow.
- [[offers-email-view]] — **Book a meeting** on the manager's card inside an offer.
- [[services]] — CSM and support meetings as services.

## Open questions

None.
