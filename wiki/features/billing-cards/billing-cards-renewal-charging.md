---
type: feature
nav_path: "Profile → Billing → Payment method → Renewal charging"
route_name: admin.billing.card
route_path: /admin/billing/card
aliases: ["Renewal charging", "Auto-charge", "Subscription renewal", "Card auto-charge", "Failed renewals", "Past due", "Expired subscription", "Refund", "off_session"]
tags: [billing, payment-method, renewal, retry, past-due, expired, refund]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[billing-cards]]. See the hub for the other aspects (Stripe flow, Braintree flow, 3DS + security, HTTPS prereqs, replacement, display summary).

# Payment cards — renewal charging

## Purpose

Once the merchant has a card on file, CloudCart automatically charges it on each renewal of every active subscription — the store plan, paid apps, paid feature packs, paid services. This aspect documents how those off-session charges work, the retry schedule when a charge fails, the PAST_DUE / EXPIRED transition rules, and the refund flow.

Renewals happen on each subscription's `next_billing_date`; the only manual trigger is the **Renew** button on [[subscriptions]]. The merchant only sees the result: a successful charge appears as a transaction row in [[details-billing]]; a failed charge starts the retry / expiration sequence.

## Where to find it

- Renewal transactions land in [[details-billing]] — the per-subscription Billing log — with the status *Success* (filter *Paid*), *Failed*, *Voided* or *Refunded* ([[details-billing-statuses]]); *Authentication required* is the response text inside a *Failed* row, and *Past due* is the subscription's state on [[subscriptions]].
- The merchant's overall billing health (cards + invoices + recent transactions) is surfaced at the Billing landing area (Profile dropdown → Billing).
- From the first failed renewal of the plan subscription (Past due), the [[expired-subscription]] admin takeover locks the admin; it stays through the Expired flip.

## What the merchant can do here

- Add or replace a card before the next renewal date to avoid failures — see [[billing-cards-replacement-and-deletion]].
- Re-save the same card when an off-session renewal fails with *"Authentication required"* — re-saving runs a fresh 3DS handshake so the next renewal can succeed — see [[billing-cards-3ds-and-security]].
- Watch the retry schedule unfold in [[details-billing]] — each failed attempt records a new transaction row.

The **Renew** button on a Canceled, Past due or Expired subscription ([[subscriptions-feature-actions]]) charges the saved card at once in the same background way: no 3DS window opens, so a card the issuer wants authenticated fails with *"Authentication required"* there too — re-save the card first.

What the merchant **cannot** do here: change the retry cadence, or pause / defer a charge — the schedule is automatic.

## Settings & fields

There are no editable settings on this screen — the renewal cadence, retry schedule, and expiration sweep are all platform-controlled. The merchant's only lever is the card on file.

## Business rules

### Card auto-charge is off-session on both gateways

Renewal charges run with `off_session: true` and `confirm: true` (on Stripe; Braintree has an equivalent flow). The gateway charges the saved default payment method automatically without merchant intervention. The merchant sees the transaction appear in [[details-billing]] only after the fact.

If 3DS is required by the issuer (re-authentication, e.g. for high-value transactions or after a long gap since the last 3DS), the off-session charge **fails** rather than challenging the merchant in real-time. The failure surfaces in [[details-billing]] as a transaction row with response *"Authentication required"*, which the merchant must clear by re-saving the card — see [[billing-cards-3ds-and-security]].

### Renewal retry schedule: days 0, 3 and 7, max 3 attempts

When a renewal charge fails (decline, insufficient funds, 3DS expired, "Authentication required"), the platform's retry schedule kicks in:

| Attempt | When |
|---------|------|
| 1 | On `next_billing_date` |
| 2 | day 3 (3 days after attempt 1) |
| 3 | day 7 (4 days after attempt 2) |

After attempt 3, the subscription is excluded from further auto-retries (the `failed_attempts < 3` filter no longer matches it). The subscription stays in its current state until the daily expiration sweep flips it to EXPIRED — see below.

The underlying subscription's `failed_attempts` counter increments on every failed charge — see [[subscriptions]] for the full subscription-state schema.

### PAST_DUE on first failure, EXPIRED 10 days after the renewal date

The first failed charge flips the subscription to **PAST_DUE** immediately. The subscription stays Past due through all 3 attempts (the last on day 7 after the original `next_billing_date`).

A daily `expire:subscriptions` sweep then flips the subscription to **EXPIRED** 10 days after the failed `next_billing_date` (1 month for subscriptions under a long-term contract). The [[expired-subscription]] admin takeover already applies from the plan subscription's first failed charge (Past due); the storefront keeps working while Past due and shows an *"is currently unavailable"* page once the store is Expired ([[expired-subscription-data-lifecycle]]).

### Refunds run on the same gateway

If CloudCart support issues a refund, it goes through the same gateway the charge was processed by:

- **Stripe** — refund against the original `Charge` / `PaymentIntent`. Stripe refunds are only initiated **post-settlement** (the platform checks `available_on` first). Same-day reversals are done as **voids** instead.
- **Braintree** — refund against the original transaction.

The merchant doesn't take any action — they see the refund land as a new transaction row in [[details-billing]] with status *Refunded*. The refund flow is initiated by CloudCart support; merchants cannot self-serve refunds from the admin UI.

### Missing card = next renewal fails immediately

When a card expires (auto-cleared by the daily expiry sweep — see [[billing-cards-replacement-and-deletion]]) or is otherwise missing at renewal time, the next renewal fails immediately. Each attempt is recorded in [[details-billing]] as a *Failed* row with the response *"No payment method found"*. The retry schedule still proceeds (days 3 and 7), but every attempt fails because there's no card to charge.

The merchant must re-register a card via the `/admin/billing/card` panel to resume automatic charging.

### Issuer-company change can invalidate the saved Stripe customer

The issuer company is held on the owner's CloudCart account and only CloudCart changes it; saving new invoice details on [[billing-invoicing]] does not. When CloudCart moves an account to another issuer company (e.g. BG → DE), the saved Stripe customer belongs to the old entity's Stripe account — see [[billing-cards-stripe-flow]]. The next renewal fails until the card is saved again under the new issuer company.

### Renewal transactions are append-only — no edits

The transaction rows in [[details-billing]] are append-only. Every charge attempt (success, failure, retry, refund) is recorded as its own row with a timestamp. The merchant can read them but cannot edit or delete them.

## Related

- [[billing-cards]] — hub.
- [[billing-cards-stripe-flow]] — Stripe-side off-session mechanics.
- [[billing-cards-braintree-flow]] — Braintree-side renewal flow.
- [[billing-cards-3ds-and-security]] — why "Authentication required" appears + how to clear it.
- [[billing-cards-replacement-and-deletion]] — why expired / missing cards cause failures.
- [[subscriptions]] — `failed_attempts` counter + the full subscription-state schema.
- [[details-billing]] — the Billing log where every renewal transaction lands.
- [[expired-subscription]] — what the merchant sees when the subscription transitions to EXPIRED.
- [[merchant-subscription-lifecycle]] — merchant-question hub for the renewal / expiration story.

## Open questions

None.
