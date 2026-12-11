---
type: concept
nav_path: "Concept → Merchant subscription lifecycle → Renewal + retry schedule"
aliases: ["Subscription renewal", "Renewal retry schedule", "3-attempt retry", "Past due retry loop", "Subscription dunning", "Pre-billing notification", "Renew button", "Free reactivation", "canActivate"]
tags: [billing, subscription, plan, renewal, retry, lifecycle, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[merchant-subscription-lifecycle]]. See the hub for the other aspects (states, expiration, cancellation, feature packs, payment methods, invoices, support flow).

# Subscription renewal + retry schedule

## Definition

Every active subscription with `next_billing_amount > 0` is charged automatically on or after `next_billing_date` via a daily background job (`subscription_payments` → artisan `renew:subscriptions`). If the first charge fails, the platform tries **3 times in total: on the billing date (day 0), on day 3 and on day 7**. After the third failed attempt the auto-retry loop stops; the subscription stays Past due waiting for either a manual **Renew** click or the [[subscription-expiration|expiry sweep 10 days after the billing date]].

A parallel daily job (`subscription_payments_notify`) fires the `subscription.upcoming.payment` webhook **7 days before `next_billing_date`** so integrations and the merchant's notification stack can warn the merchant to update [[billing-cards|the card on file]] before the first auto-charge.

## Scope

What this page covers:

- The daily auto-renewal pipeline + the filters that decide which subscriptions are picked up each day.
- The 3-attempt retry schedule (days 0, 3 and 7).
- The 7-day pre-billing `subscription.upcoming.payment` webhook.
- The manual **Renew** button on [[subscriptions]] (immediate charge or free reactivation).
- Discount carry-over + promo first-cycle pricing at renewal.

What it does NOT cover:

- What happens after attempt #3 (the Past due → Expired transition on day 10) — see [[subscription-expiration]].
- The Cancel button + the 4 states the subscription can be in — see [[subscription-states]] + [[subscription-cancellation]].
- How the saved card on file is updated mid-cycle — see [[subscription-payment-methods]].

## Contrasts

- **Auto-renewal vs manual Renew** — the daily job charges automatically when due. The manual **Renew** button on [[subscriptions]] fires an IMMEDIATE charge regardless of `next_billing_date` (useful for "fix Past due NOW" recovery, or to switch a Canceled subscription back to Active).
- **Pre-billing notify vs failure email** — `subscription.upcoming.payment` fires 7 days BEFORE the charge as a heads-up. There is no built-in CloudCart per-attempt failure email after a charge fails — the failure surfaces via the `subscription.renew` webhook with `failed_attempts > 0` and through the merchant's own notification configuration. See [[notification-delivery]].
- **Renew with charge vs free reactivation** — Renew flips the state back to Active for FREE only while the paid period is still running: no renewal attempt has failed yet AND the renewal date is after today (dates compared in UTC, the same calendar the daily renewal job bills by). Once a renewal attempt has failed, or the renewal date is today or earlier, Renew always charges [[billing-cards|the saved card]].

## Where it applies

### The daily auto-renewal pipeline

The `subscription_payments` daily job (runs once per 24h on the `cc-system8` queue) sweeps every subscription matching ALL of these filters:

- `next_billing_amount > 0`
- `lta_contract_id IS NULL` (LTA contracts run a separate step — see [[contracts]])
- `reseller_id IS NULL` (reseller payouts run a separate, largely-deactivated flow)
- `status` is Active or Past due
- `failed_attempts < 3`
- `next_billing_date <= today`
- `last_try_at` is NULL or beyond the per-attempt cooldown

For each matching subscription the job charges the saved card via the merchant's billing-side gateway ([[subscription-payment-methods|Stripe or Braintree]]).

**On success**:

- The renewal cycle resets — new invoice issued, `next_billing_date` advanced by `billing_cycle` months, `failed_attempts` zeroed.
- Invoice PDF auto-emailed to the recipient on file (see [[subscription-invoices]]).
- App re-installed (for app subscriptions that had been uninstalled).
- Feature-pack quota re-applied; the plan-feature cache is flushed.
- The `SubscriptionRenew` + `InvoiceCreate` events fire (downstream webhooks: `subscription.renew`, `invoice.create`).

**On failure**:

- `failed_attempts` increments.
- `last_try_at` set to now (used as the per-attempt cooldown anchor).
- The status flips to Past due (if not already Past due / Expired).

### The 3-attempt retry schedule

Once a subscription is Past due, the daily job retries on a fixed schedule, counted from the renewal date (`next_billing_date`):

| Attempt # | When it runs | On failure | On success |
|-----------|--------------|------------|------------|
| 1 (the original `next_billing_date` charge) | **day 0** — the daily job picks it up on the renewal date | `failed_attempts = 1`, status → Past due | Active, cycle reset |
| 2 | **day 3** | `failed_attempts = 2` | Active, cycle reset, `failed_attempts → 0` |
| 3 (last auto-attempt) | **day 7** | `failed_attempts = 3` — auto-loop STOPS | Active, cycle reset, `failed_attempts → 0` |
| (no further auto-attempts) | — | Subscription stays Past due, waiting for [[subscription-expiration|the expiry sweep on day 10]] OR a manual Renew | — |

**Total auto-retry window**: 7 days from the original `next_billing_date` to attempt #3. The subscription then waits in Past due until it expires **10 days after `next_billing_date`**. A manual Renew that fails also counts as an attempt and restarts the wait before the next automatic try.

Subscriptions under a long-term contract follow the contract's own renewal step and keep a 1-month window before expiry — see [[contracts]].

### 7-day pre-billing notification

A parallel daily job (`subscription_payments_notify`) fires the `subscription.upcoming.payment` webhook event **7 days before `next_billing_date`** for subscriptions where ALL of:

- `failed_attempts < 3`
- `next_billing_amount > 0`
- A `next_billing_date` exists
- Status = Active (Past-due and free / complimentary subscriptions do NOT get the pre-notify)

The merchant uses this 7-day window to update [[subscription-payment-methods|the card on file]] before the first auto-charge fires. The platform also e-mails the merchant a pre-billing notice under the same conditions ([[subscription-lifecycle-renewal-retry]]); the Terms of Use promise this 7-day e-mail notice (§11.5, [[terms-of-use-billing-renewal]]).

### Manual Renew button

The merchant can click **Renew** in the Actions column of any Past due / Canceled / Expired row on [[subscriptions]] to fire an IMMEDIATE charge.

- **Charge succeeds** → cycle resets to Active, `failed_attempts → 0`, new invoice issued.
- **Charge fails** → `failed_attempts++`, status → Past due.
- **Free reactivation** (no failed renewal attempt AND the renewal date is after today, UTC — e.g. a Canceled row with paid time left) → state flips to Active without a charge. Once a renewal attempt has failed (the usual reason a row is Past due), Renew charges the card.

**Plan-subscription Renew extras**:

- If the underlying plan record is no longer active (CloudCart retired it), Renew forces Past due + redirects to [[plans]] with *"This plan is not active. You can buy a new plan to renew the subscription."*.
- If an automatic move to a higher plan by turnover was left unfinished, Renew completes that move with no charge, and stops there ([[subscription-plan-turnover]]).

### Discount carry-over + promo first-cycle pricing

Subscriptions with a `discount_id` on them automatically apply the same discount at each renewal — the merchant doesn't reapply codes per cycle.

When the merchant buys with a discounted first cycle (e.g., via a promo landing URL), the FIRST charge is the promo price but the platform stores the regular price in `next_billing_amount`. At renewal time, the regular price (the higher of `price` and `next_billing_amount`) takes over. The merchant sees the regular price in the **Next billing amount** column from day one — it's NOT a surprise at renewal.

## Related

- [[merchant-subscription-lifecycle]] — hub.
- [[subscription-states]] — what the badge says during each retry stage.
- [[subscription-expiration]] — what happens after attempt #3 + the 10-day window.
- [[subscription-payment-methods]] — updating the card mid-retry to let the next auto-attempt rescue the subscription.
- [[subscriptions]] — the list with the manual Renew button.
- [[notification-delivery]] — the pipeline that turns the `subscription.upcoming.payment` / `subscription.renew` webhooks into merchant-facing notifications.
- [[background-queue-inventory]] — the `subscription_payments` + `subscription_payments_notify` daily jobs.
- [[expired-subscription]] — destination when the 3-attempt loop and the 10-day window both run out for a plan subscription.

## Open Questions

None.
