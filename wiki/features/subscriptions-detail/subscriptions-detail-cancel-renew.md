---
type: feature
nav_path: "Profile → My subscriptions → Subscription → Cancel / Renew"
route_name: admin.subscriptions.cancel
route_path: /admin/subscriptions/{id}/cancel
aliases: ["Subscription cancel", "Subscription renew", "Cancel subscription", "Renew subscription", "canActivate reactivation", "Откажи абонамент", "Поднови абонамент"]
tags: [subscriptions, cancel, renew, billing, account, modern-vue]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 0
---

> Part of [[subscriptions-detail]]. See the hub for the other aspects (on-screen display, lifecycle side-effects).

# Subscription detail — Cancel & Renew

## Purpose

What the **Cancel** and **Renew** actions actually do at the endpoint level. On the modern Vue UI these buttons live in the [[subscriptions]] list page's Actions column, but they apply to one specific subscription and trigger the behaviour documented here. This page covers the cancel guards, the renew matrix per subscription type, the free-reactivation rule, charge success / failure handling, and the price-edit protection.

## Where to find it

The action buttons appear in the Actions column of [[subscriptions]] for each row. The legacy `/admin/subscriptions/<unique_id>` detail page and the modern Vue detail screen ([[subscriptions-detail-screen]]) are both read-only display — neither hosts the buttons. Cancel hits `admin.subscriptions.cancel`; Renew hits `admin.subscriptions.renew` (both keyed by the numeric `{id}`).

## What the merchant can do here

- **Cancel** a single subscription (when not blocked by a contract / an unfinished plan change).
- **Renew** a subscription that is past due, canceled, or expired — either as a free reactivation or a fresh charge depending on remaining paid time and on whether a renewal attempt has failed.

The merchant cannot pause / suspend, cannot change the renewal amount, and cannot change the saved card per subscription (see [[subscriptions-detail-screen]] for the "cannot do" surface).

## Settings & fields

This action surface reads / writes: `status`, `next_billing_date`, `next_billing_amount`, `failed_attempts`, `last_try_at`, `discount_id`, `lta_contract_id`. Field meanings are tabulated on [[subscriptions-detail-screen]].

## Business rules

### Cancel — endpoint behaviour (`admin.subscriptions.cancel`)

Hitting the cancel endpoint for a subscription:

1. Validates that the subscription is NOT bound to an LTA contract — otherwise rejects with *"This subscription has a related contract. Contact your account manager!"*.
2. Validates that no automatic move to a higher plan by turnover is unfinished on it — otherwise rejects with *"This subscription has an unfinished plan change. Contact your account manager!"* ([[subscription-plan-turnover]]).
3. Sets status = Canceled (`0`).
4. Updates the store's site status flag accordingly (so platform site-level access checks reflect the cancelled state) — the full cascade is on [[subscriptions-detail-lifecycle-effects]].

The merchant retains access to the service until `next_billing_date`, because the paid-check returns true while `now < next_billing_date && status == Canceled`. Once `next_billing_date` passes, the service stops being included in active-feature checks. There is no proration, no partial refund, and no end-of-period grace beyond the already-paid cycle.

### Renew — endpoint behaviour (`admin.subscriptions.renew`)

Hitting the renew endpoint:

1. **Every subscription** — a saved payment method must be on file, even for a free reactivation. Otherwise Renew is refused with *"No payment method found. Please add a payment method to renew the subscription."* (see [[billing-cards]]).
2. **For Plan subscriptions** — first verifies the underlying plan is still active. If not, forces Past due, updates the site status, and answers *"This plan is not active. You can buy a new plan to renew the subscription."*; the list then opens the plan-purchase panel (see [[plans]]).
3. **For Plan subscriptions with an unfinished turnover move** — completes the move to the higher plan with no charge, and stops there ([[subscription-plan-turnover]]).
4. **For LTA-contract subscriptions** — delegates to the contract's renew flow (the contract's offer item is matched and its status synced).
5. **For every other subscription, plans included** — if `canActivate` is true (status != Active AND no failed renewal attempt AND the renewal date, in UTC, is after today), simply activates without a fresh charge. Otherwise, calls the regular renew which issues a new invoice, charges the saved card the subscription's **Next billing amount** (the discounted amount while a recurring promo still runs), advances `next_billing_date` by `billing_cycle` months, zeros `failed_attempts`, and sends the invoice email. A subscription with no next billing amount is set back to Active without a charge. The subscription's price is then recorded as the higher of its previous price and the amount charged.

On a successful charge the platform also fires the `SubscriptionRenew` and `InvoiceCreate` events, sends GA / GA4 purchase analytics events, records Google Ads / Facebook Ads conversions (when `gclid` / `fbclid` cookies are present), and installs the App / activates the Feature Pack on the store (when relevant) — see [[subscriptions-detail-lifecycle-effects]] for the app re-install detail.

On a failed charge: `failed_attempts` increments, `last_try_at` is set to now, and status flips to Past due if not already past-due / expired. The retry backoff schedule is documented on [[subscriptions-detail-lifecycle-effects]].

### canActivate — when Renew is a "free reactivation"

If the subscription was just cancelled but the merchant still has paid time remaining — no renewal attempt has failed AND the renewal date is still after today (dates compared in UTC, the calendar the daily renewal job bills by) — Renew simply re-activates the subscription **without** making a new charge — it just flips status back to Active. This handles the "I cancelled by mistake, restore me" case. Once a renewal attempt has failed (a Past due row, or one cancelled while Past due), or on the renewal date itself, Renew charges the saved card.

### Renewal advances next_billing_date in months

The next billing date is computed as `last_next_billing_date + billing_cycle months`. If the last date was already more than a month in the past (e.g. the subscription was Past due and the merchant just renewed manually), the platform takes `now + billing_cycle` instead — so renewals never accidentally schedule the next charge in the past.

### Price-edit protection

The platform explicitly rejects any attempt to change the `next_billing_amount` (the renewal price) with the validation error *"Changing the next billing amount is disabled"*. Pricing changes go through the purchase / upgrade flow, not the subscription edit surface.

### Discount carry-over

When the subscription has a `discount_id`, the renewal applies that same discount automatically — no merchant action needed. Discounted subscriptions show the discounted `next_billing_amount` on [[subscriptions-detail-screen]].

### Permission — owner-only

Only store owners can trigger Cancel / Renew (the My subscriptions surface is gated to the owner via the profile dropdown).

## Related

- [[subscriptions-detail]] — hub.
- [[subscriptions]] — the list page that hosts the Cancel / Renew buttons.
- [[plans]] — where a deactivated Plan subscription redirects on renew.
- [[billing-cards]] — saved card charged on a fresh renewal.
- [[details-billing]] — invoicing details applied to each renewal invoice.

## Open questions

(All resolved.)
