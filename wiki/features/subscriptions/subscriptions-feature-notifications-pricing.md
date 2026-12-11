---
type: feature
nav_path: "Profile → My subscriptions → Notifications & pricing"
route_name: subscriptions-list
route_path: /admin/details/subscriptions
aliases: ["Subscription notifications", "Pre-billing notification", "Past-due email", "Subscription promo first cycle", "Subscription pricing", "Известия за абонамент"]
tags: [subscriptions, notifications, email, pricing, promo]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 0
---

> Part of [[subscriptions]]. See the hub for the other aspects (list columns, actions, status state machine, renewal retry, types).

# Subscriptions — notifications & pricing

## Purpose

This aspect documents the **outbound notifications** the platform sends around subscription events (7-day pre-billing notify; what is recorded when a renewal attempt fails), the **promo first-cycle pricing** semantics (why the *Next billing amount* differs from the *Price* the merchant first paid), and the cancel confirmation.

## Where to find it

There is no dedicated UI surface for these settings — they are all platform-managed. The merchant sees:

- **Next billing amount** column on [[subscriptions]] — shows the regular price (not the promo first-cycle price). See [[subscriptions-feature-list-columns]].
- The invoice email after a successful renewal, sent to the **Email** of the Invoice details on Merchant profile ([[billing-invoicing]]).

## What the merchant can do here

- Change the address that receives CloudCart's invoices: the **Email** of the Invoice details card on Merchant profile (`/admin/merchant`, [[billing-invoicing]]). The Billing tab ([[details-billing]]) holds no recipient setting.
- Update the **saved card** at [[billing-cards]] before the next attempt so that it succeeds.
- Read the **Next billing amount** column to see what the next charge will actually be (regardless of what was paid on the promo first cycle).
- (Cannot) opt out of subscription notifications. The pre-billing notify fires automatically when its gating conditions are met.

## Settings & fields

There are no editable subscription-notification settings on the [[subscriptions]] screen itself. The invoice recipient is the Invoice details Email ([[billing-invoicing]]); card settings live on [[billing-cards]].

## Business rules

### "Past due + 7 days before billing" notify pipeline

The platform records an upcoming-payment event 7 days before `next_billing_date` when:

- Status is Active
- `failed_attempts < 3`
- `next_billing_amount > 0`
- A `next_billing_date` exists

The store admin sends no email for it itself: the event goes to CloudCart's own notification systems, outside the store admin. It gives the merchant a window to update [[billing-cards]] before the first attempt.

### A failed renewal attempt — no platform email

When a renewal charge fails, the platform sends **no email of its own**, neither per attempt nor when the subscription turns **Past due**. It records the failure: the subscription's status and failed-attempt count on [[subscriptions]], the declined row on the transactions list ([[details-billing]]), and an entry in the store's event log; the renew result is also passed to CloudCart's billing systems, as the 7-day notice is ([[subscription-renewal-retry]]). The retry schedule is on [[subscriptions-feature-renewal-retry]].

The 7-days-before-billing notice is **only sent for Active subscriptions**, so a Past due subscription gets none. A merchant who does not look at the subscriptions list meets the failure at the [[expired-subscription]] takeover once the subscription expires.

### Promo first-cycle pricing — reverts to regular price at renewal

When a merchant buys a subscription with a discounted first cycle (e.g. through a promo landing URL), the **current `price`** charged at purchase is the promo amount, but the platform stores the regular catalog price in **`next_billing_amount`**. At renewal time, the new ongoing price is set to **the platform code** — so the renewal cycle moves up to the regular price automatically.

The merchant sees the regular price in the **Next billing amount** column from day one; the discount applies only to the FIRST cycle. If a merchant questions a higher charge after their first cycle, the explanation is: the promotional rate was first-cycle-only, and `Next billing amount` showed the regular rate the entire time.

This is also why the `Price` and `Next billing amount` columns on [[subscriptions-feature-list-columns]] can differ for the same row — `Price` is what the subscription is currently locked at; `Next billing amount` is what the *next* renewal will charge.

### Cancel asks for the reason

Cancel on the Subscriptions list opens a confirmation modal; for a plan subscription it also asks for at least one reason and a short comment before **Submit and cancel plan** ([[subscriptions-feature-actions]]).

### Successful renewal sends an invoice email

When Renew (manual or automatic) succeeds, the platform issues a new invoice and sends an invoice email to the Email of the invoice-details record the invoice was issued to ([[billing-invoicing-save-flow]]). This is the only positive-event notification in the subscription pipeline — there are no "renewal succeeded" / "subscription is back to Active" status-change emails beyond the invoice itself.

### Cancel does NOT trigger a notification

The Cancel action (whether self-service or platform-driven) does not fire a confirmation email to the merchant. The *"Cancellation confirmed"* window on [[subscriptions-feature-actions]] is the only confirmation. A merchant who can't find a "subscription cancelled" email is not missing one — none is sent.

## Related

- [[subscriptions]] — hub.
- [[subscriptions-feature-actions]] — Cancel and Renew buttons and their messages.
- [[subscriptions-feature-renewal-retry]] — the retry schedule.
- [[subscriptions-feature-status-state-machine]] — what status transitions trigger which notifications.
- [[subscriptions-feature-list-columns]] — Next billing amount column where promo pricing surfaces.
- [[billing-cards]] — saved card the merchant updates after a failed charge.
- [[details-billing]] — recipient email for invoices and subscription notifications.
- [[expired-subscription]] — takeover screen that surfaces when retries are exhausted.

## Open questions

(None.)
