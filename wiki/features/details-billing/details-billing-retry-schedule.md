---
type: feature
nav_path: "Profile menu → Billing / Cards → Retry schedule"
route_name: billing-list
route_path: /admin/details/billing
aliases: ["Billing retry schedule", "Failed renewal retries", "Retry table", "Past due window", "Failed charge schedule", "График за повторни опити"]
tags: [accountdetails, details, billing, transactions, retry, renewal]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 6
---
# Billing — failed-renewal retry schedule

> Part of [[details-billing]]. See the hub for related aspects (transaction list, statuses, invoice download).

## Purpose

This aspect explains the rows the merchant sees on the *Details → Billing* tab when a renewal **fails**: the auto-retry schedule that generates a new transaction row per attempt, how long the merchant has before the subscription flips to EXPIRED, which failed attempts produce a row, and the only ways the merchant can force a fresh attempt. This answers *"why do I have several failed charges in a row / how long until my store is locked / how do I retry?"*.

## Where to find it

- **Profile menu → Billing / Cards** (the Billing tab of *Details*) — each retry attempt appears as its own row (a *Failed* status, then eventually a *Success*; see [[details-billing-statuses]]).
- URL pattern: `/admin/details/billing`.

## What the merchant can do here

- **Watch the retry sequence unfold** — every attempt records its own row, so the merchant can see how many tries have happened and when.
- **Change which card the next attempt charges** — the merchant cannot click "retry" here. The platform auto-retries on its own schedule; replacing the card on [[billing-cards]] makes the next attempt use the new card. An immediate charge is the **Renew** button on [[subscriptions]].

## What the merchant cannot do here

- **Re-attempt a failed charge directly** — there is no retry button on a row.
- **See an attempt stopped for missing invoice details** — it ends before any charge and leaves no row.

## Settings & fields

### Failed-renewal retry schedule

When a renewal charge fails, the underlying subscription's `failed_attempts` counter increments and the next retry is scheduled:

| `failed_attempts` after this attempt | Days waited since `last_try_at` |
|--------------------------------------|----------------------------------|
| 1 (initial attempt failed) | (no wait — the initial attempt fires the day `next_billing_date <= today`) |
| 2 | day 3 (3 days after attempt 1) |
| 3 | day 7 (4 days after attempt 2) — the last automatic attempt |

Each retry creates a new transaction row on this tab.

## Business rules

### PAST_DUE vs EXPIRED — the 10-day window

After the 3rd attempt fails (`failed_attempts = 3`, day 7), the auto-retry loop stops, but the subscription stays **PAST_DUE** — it does NOT immediately flip to EXPIRED. The status only flips to EXPIRED when the daily `expire:subscriptions` sweep finds `next_billing_date` **10 days** in the past. So the merchant has **10 days** from the renewal date to fix billing before the subscription expires (subscriptions under a long-term contract: 1 month). For the plan subscription the admin already redirects to [[expired-subscription]] from the first failed attempt. See [[subscriptions]] and [[expired-subscription-paid-timing]].

### Which failed attempts create a row

- **No card on file** — the attempt is recorded as a *Failed* row with card `-` and the response *"No payment method found"*, one row per attempt, like a declined charge.
- **No invoice details** — the attempt stops before any charge is made and leaves no row; the subscription still counts the failed attempt and turns Past due. The invoice details are on **Merchant profile** ([[billing-invoicing]]).

### Forcing a fresh attempt

The merchant has two levers: replace the card on [[billing-cards]] (the next scheduled attempt then uses the new card — this does not bypass the schedule's wait, and after the third attempt on day 7 there is no further scheduled attempt), or click **Renew** on the row in [[subscriptions]], which charges the saved card at once. There is no "charge now" control on this screen itself.

## Related

- [[details-billing]] — hub.
- [[details-billing-transaction-list]] — where each retry attempt appears as a row.
- [[details-billing-statuses]] — the *Failed* then *Success* badges a retry sequence produces.
- [[billing-cards]] — replacing the card is the merchant's lever to change which card the next attempt charges.
- [[subscriptions]] — the recurring item whose `failed_attempts` / `next_billing_date` drive the schedule.
- [[expired-subscription]] — the takeover that locks the admin from the first failed plan renewal.

## Open questions

(All resolved.)
