---
type: feature
nav_path: "Sidebar → Marketplace → My active engagements → All"
route_name: marketplace.offers
route_path: /admin/marketplace/offers, /admin/marketplace/offers/services
aliases: ["Marketplace offers", "Partner offers", "Offers from partners", "Marketplace services tab", "Approve the work", "Request changes", "Cancel subscription", "Decline offer", "Pay offer", "Review offer", "Awaiting your decision", "Accepted · awaiting payment", "Partly paid", "Awaiting your approval", "Changes requested"]
tags: [marketplace, partners, offers, services, subscriptions]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---
# Marketplace — offers and services

## Purpose

> Part of [[marketplace]]. See the hub for who sees the Marketplace and for finding partners.

The Marketplace **Offers** page lists every offer this store received from CloudCart partners and follows the work on what was paid. Its line: *"Offers from CloudCart partners. Review, pay or decline them and follow their status."* It has two tabs: **Offers** (one row per offer) and **Services** (one row per service on those offers).

## Where to find it

Sidebar → **Marketplace**, then **All** on the home page's **My active engagements**, or a partner's name on an offer card. The page is titled **Partner offers and services in the marketplace**; its **Payment method** button opens the card the offers are paid with, the same panel as on [[offers]].

- **Offers** tab: `/admin/marketplace/offers` (route `marketplace.offers`).
- **Services** tab: `/admin/marketplace/offers/services` (route `marketplace.offers.services`).

Only partners' offers are listed here. CloudCart's own offers are on [[offers]], which lists both kinds.

## What the merchant can do here

- **Filter** the offers by status, partner, date, price and **Valid until**.
- **Open an offer** (**Review offer**, **Pay offer** or **View offer**). It opens in a side panel over the page, the same offer page as `/admin/offers/{number}`: choosing items, accepting the CloudCart Ecosystem Client Terms and paying all work there ([[offers]]).
- **Decline** an offer from the table, after a *"Decline offer?"* confirmation.
- **Cancel subscription** on a paid recurring offer, after a *"Cancel subscription?"* confirmation (**Terminate**).
- On the **Services** tab, **Approve** delivered work or **Request changes**.

## Settings & fields

### Offers tab

Columns: **Offer**, **Partner**, **Date**, **Expires**, **Price**, **Services**, **Status**. Expanding a row lists its services, each with **Billing**, **Regular price**, **Partner discount**, **Price** and whether it is **Paid** or **Cancelled**, and the **Total**. A paid recurring service also shows *"Next payment on {date}"*, or *"Active until {date}"* once cancelled. Prices are without VAT.

| Status | Meaning |
|---|---|
| **Awaiting your decision** | Sent to the store, nothing decided yet. |
| **Accepted · awaiting payment** | The merchant accepted it; paying starts the work. |
| **Partly paid** | Some of its items are paid. |
| **Paid** | Everything on it is paid. |
| **Declined** | The merchant declined it. Final. |
| **Expired** | Its date passed before it was paid. |

The button follows the status: **Review offer** while awaiting a decision, **Pay offer** while accepted or part-paid, **View offer** otherwise.

### Services tab

*"Every service your partners offered you, and how far the work on it got."* Columns: **Service**, the offer number (*"Offer #{number}"*), **Partner**, **Date**, **Deadline**, **Expires**, **Price**, **Status**.

The status of a paid service is the **stage of the partner's work**:

| Stage | Meaning |
|---|---|
| **Waiting for the partner** | Paid; the partner has not started. |
| **Accepted** | The partner took the job. |
| **In progress** | The partner is working on it. |
| **Awaiting your approval** | The partner delivered and waits for the merchant. |
| **Changes requested** | The merchant asked for changes. |
| **Completed** | The work is finished. |
| **In dispute** | The work is disputed. |
| **Declined by the partner** | The partner turned the job down. |
| **Cancelled** | The job was cancelled. |

A service not paid yet shows its offer's status in grey instead. The tab filters by stage (**Not paid yet** included), partner, date, price and **Valid until**.

### Approve or request changes

While a service is **Awaiting your approval**, its row shows **Approve** and **Request changes**. **Request changes** opens a window, *"What should the partner change?"*, and **Send** passes the text to the partner.

## Business rules

- **Decline is offered only while nothing on the offer is paid** and the offer has not expired. A declined offer cannot be paid afterwards ([[offers]]).
- **A paid recurring service keeps billing until it is cancelled.** **Cancel subscription** stops the next charge; what is already paid stays active until its period ends. An offer with several recurring services cancels all of them. A cancellation can be refused, for example for a service tied to a contract, and the reason is shown.
- **The home page shows the open offers**: those awaiting a decision, accepted, part-paid, and the declined ones ([[marketplace-partners]]).
- An answer or a payment in the panel updates the offer everywhere it is listed.

## Related

- [[marketplace]] — hub.
- [[offers]] — the offer page, its statuses and messages.
- [[subscriptions]] — paid recurring services and their cancellation.

## Open questions

- Bulgarian labels of these screens are in the production translation table (verify).
