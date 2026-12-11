---
type: feature
nav_path: "Apps → Subscriptions → Subscriptions"
route_name: apps.subscriptions.list
route_path: /admin/apps/subscriptions/list
aliases: ["subscriptions list", "subscription details", "charge now subscription", "merchant cancel subscription", "move a subscription delivery", "Change the date", "subscription history", "subscription emails", "списък с абонаменти", "детайли на абонамент", "начисли сега"]
tags: [apps, subscriptions, admin, notifications, actions]
plan_gates: ["subscriptions"]
created: 2026-08-28
updated: 2026-12-11
source_count: 7
---

> Part of [[apps-subscriptions]]. See the hub for the other aspects (setup, plans, billing cycle, failed payments, customer controls).

# Subscriptions — managing them as the merchant

## Purpose

The merchant's view of live contracts: the list, what one contract's page shows, the actions available on it, and the e-mails the app sends to the customer.

## Where to find it

**Apps → Subscriptions → Subscriptions** tab (`/admin/apps/subscriptions/list`); a contract opens at `/admin/apps/subscriptions/list/<id>`.

## What the merchant can do here

- Browse every subscription with its status and schedule.
- Open one to see its full history.
- Act on it — charge it now, skip or move the next delivery, pause, resume, cancel, or change its products.

## Settings & fields

The list is a read-out, not a form. The detail page shows the contract's plan terms, its customer, its next dates, its cycle history and its events.

## Business rules

### The actions, mirroring the customer's

| Button | Shown on | What it does |
|---|---|---|
| **Charge now** | active, past due | Bills the contract immediately, off its schedule. |
| **Skip next delivery** | active, past due | Passes over the next delivery without charging. |
| **Change the date** | active, past due | Opens **Move the next delivery**: pick a date after today, then **Move it**. The deliveries after it follow from the new date. |
| **Pause** | active, past due | Stops the schedule until resumed. |
| **Resume** | paused | Puts a paused contract back on schedule. |
| **Cancel subscription** | any but cancelled or finished | Ends the contract, with an optional **Reason**. *"The customer will not be charged again and no further deliveries will be created. This cannot be undone."* |
| **Change products** (on the **Products** card) | active, paused, not prepaid | Changes quantities, removes, adds or swaps products — see [[apps-subscriptions-change-products]]. |

All but **Charge now** are what the customer can also do from their account when the merchant allows it ([[apps-subscriptions-customer-controls]]). **Charge now** is the merchant's alone. The merchant is not bound by the customer's switches, nor by the lock on product changes before a delivery.

The same state rules apply here as on the storefront — a contract that is neither active nor past due cannot be paused, one not paused cannot be resumed, and one in a non-billable state refuses **Charge now** with *"This subscription cannot be charged in its current state."* The merchant's version is not a way around the state machine; it is a way around the **customer permissions**.

### Charge now is for recovery, not for pulling revenue forward

Its normal use is a contract sitting in `past_due` after a decline, once the customer says their card is fixed — rather than waiting days for the next scheduled retry ([[apps-subscriptions-failed-payments]]).

Using it on a healthy subscription charges the customer earlier than they agreed to, which is the kind of thing that produces a chargeback. The schedule exists because the customer consented to it.

### The history answers "what happened and when"

Each contract keeps its own event log — created, charged, payment failed, delivery skipped, schedule moved, paused, resumed, cancelled, products changed — with who did it (**Customer**, **Store** or **Automatic**), separately from the order history of the orders it produced ([[orders-history]]). A failure event records whether another attempt is expected, so the log itself says whether the merchant should wait or act.

Two logs, two questions: the contract's log explains the **subscription**, the order's log explains a **particular delivery**.

### Customer e-mails, each independently switchable

Settings → **Customer notifications**, all on by default:

| Switch | When | Setting |
|---|---|---|
| **Confirm the subscription when it starts** | The customer's first purchase on a plan | `notify_customer_started` |
| **Remind the customer before a renewal** | **Days before the renewal** (0 to 30, default 3) before the next charge | `notify_customer_upcoming` + `notify_upcoming_days` |
| **Confirm each renewal to the customer** | Each successful charge | `notify_customer_renewed` |
| **Tell the customer when a payment fails** | On the first failure only | `notify_customer_failed` |
| **Confirm a cancelled subscription** | Whoever cancelled it | `notify_customer_cancelled` |
| **Confirm a paused subscription** | A pause by the customer or the merchant; not when the platform paused it itself | `notify_customer_paused` |
| **Confirm a changed delivery date** | Whoever moved it | `notify_customer_rescheduled` |
| **Confirm changed products** | Whoever changed them | `notify_customer_lines_changed` |

A cancellation, a moved date or changed products made from the admin is therefore confirmed to the customer like their own.

The **upcoming renewal** reminder is the one worth keeping on. A customer surprised by a charge disputes it; a customer reminded of it a few days earlier either lets it run or skips the delivery, and both outcomes are better than a chargeback.

Each e-mail carries a button to the customer's own subscription page in their account (`/account/subscriptions/<reference>`, [[apps-subscriptions-customer-controls]]): **Manage my subscription** on most of them, **Update my card** on *Payment failed*, **View my subscription** on *Cancelled*, **Resume my subscription** on *Paused*. A cash-on-delivery contract gets its own wording of *Started*, *Upcoming*, *Cancelled* and *Paused*. The templates can use the customer's name, the plan name, the product list, the next date, the subscription reference and the manage link; *Started* and *Renewed* also the order number. A contract that ends by reaching its maximum number of payments sends no e-mail.

Templates are per store language, so a store selling in more than one language should check each ([[settings-translations]]).

### The contract holds the customer, the orders hold the deliveries

A subscription belongs to a customer record and reuses their stored card and address. Everything it produces is an ordinary order in [[orders]] — so revenue, fulfilment and returns are answered there, not here.

The practical division: use this screen for questions about the **agreement** (is it running, when is the next charge, why did it stop) and the orders list for questions about a **delivery** (was it sent, was it invoiced, was it returned).

## Related

- [[apps-subscriptions]] — hub.
- [[apps-subscriptions-customer-controls]] — the same actions from the customer's side.
- [[apps-subscriptions-change-products]] — the **Change products** panel.
- [[apps-subscriptions-failed-payments]] — what **Charge now** is usually recovering from.
- [[apps-subscriptions-billing-cycle]] — the cycle states shown in the history.
- [[orders]] — the orders produced by renewals.
- [[orders-history]] — the per-order log, distinct from the contract's own.
- [[customers-details]] — the customer the contract belongs to.
- [[settings-translations]] — per-language e-mail templates.

## Open questions

_None._
