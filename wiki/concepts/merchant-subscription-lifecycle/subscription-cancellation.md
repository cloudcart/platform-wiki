---
type: concept
nav_path: "Concept → Merchant subscription lifecycle → Cancellation (soft cancel + side effects)"
aliases: ["Subscription cancellation", "Soft cancel", "Cancel button", "End of period cancellation", "Cancel side effects", "Restore mistaken cancellation", "Free reactivation", "canActivate", "Cancel rejections"]
tags: [billing, subscription, plan, lifecycle, cancellation, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[merchant-subscription-lifecycle]]. See the hub for the other aspects (states, renewal-retry, expiration, feature packs, payment methods, invoices, support flow).

# Subscription cancellation (soft cancel)

## Definition

Cancelling a CloudCart subscription is a **"soft" cancel**: the merchant keeps access until the current paid cycle ends, then expires on `next_billing_date`. There is no Pause / Freeze button — **Cancel is the only off-switch**. A merchant who wants to pause must cancel and re-subscribe later (potentially at a new price tier).

Cancellation is initiated from [[subscriptions]] via the **Cancel** button in the Actions column of any Active or Past-due row. The button calls the `admin.subscriptions.cancel` endpoint; on success the subscription's status flips to **Canceled** immediately and the merchant sees the grey badge.

## Scope

What this page covers:

- The soft-cancel semantics: state flips immediately, access continues until `next_billing_date`.
- The legacy consultation modal on `/admin/subscriptions` vs the modern Vue UI (no modal).
- Per-type side effects at `next_billing_date` (plan, feature pack, app, service, theme).
- Cancel rejections (LTA contracts + an unfinished automatic plan change).
- Free reactivation (`canActivate`) for restoring a mistaken cancellation.

What it does NOT cover:

- The Canceled → Expired transition and the destroy ladders ([[subscription-expiration]]), pack quotas ([[subscription-feature-packs]]), the state map ([[subscription-states]]).

## Contrasts

- **Soft cancel vs hard delete** — Cancel only stops AUTO-RENEWAL; nothing is deleted. The merchant keeps the current paid cycle. To actually destroy a subscription's underlying data (app tables, theme files, etc.), the merchant must wait for the [[subscription-expiration|long-term destroy ladders]] OR uninstall the app / theme manually.
- **Cancel vs Renew (free reactivation)** — Renew on a Canceled row WHILE the paid cycle still runs flips it back to Active for FREE (rule below); otherwise Renew charges.
- **Modern Vue Cancel vs legacy Smarty Cancel** — the modern Vue `/admin/details/subscriptions` UI cancels immediately on click. The legacy Smarty `/admin/subscriptions` UI opens a consultation modal first (Calendly booking link) — see below.

## Where it applies

### The Cancel button + the consultation modal

The Cancel button appears on every Active and Past-due row in [[subscriptions]] (it is hidden for LTA-contract rows). The behaviour depends on which subscription list URL the merchant is on:

- **Modern Vue UI** (`/admin/details/subscriptions`) → Cancel fires immediately on click; status flips to Canceled.
- **Legacy Smarty UI** (`/admin/subscriptions`, plan subscriptions only) → Cancel opens a **consultation modal**: *"We value each of our customers and strive to improve our service constantly. Let's discuss why you want to cancel your subscription."* The modal offers a Calendly booking link (BG / EL / MK / EN per locale) + a final *"I want to unsubscribe."* button that completes the cancel.

### What happens at the moment of Cancel

- The subscription's `status` flips to **Canceled** immediately.
- The merchant KEEPS access until `next_billing_date` (a Canceled row counts as paid until then).
- On `next_billing_date` the daily [[subscription-expiration|`expire:subscriptions` sweep]] flips it to Expired. No grace (failed renewals get 10 days).
- **NO proration / NO partial refund / NO end-of-period grace beyond the already-paid cycle.** The merchant pays for the full cycle they're in, even if they cancel one day after renewal. Buying another plan before that date still credits the paid days — see [[subscription-plan-change-credit]].
- **Ending the contract.** Cancelling **all** active subscriptions is how the Terms of Use let the merchant end the contract (§19.2); they then have 30 days to download their data (§19.3). See [[terms-of-use-termination-data]].

### Per-type Cancel side effects (effective at `next_billing_date`)

| Subscription type | Side effect when paid cycle ends |
|-------------------|----------------------------------|
| **Plan** | Site status flips to Expired. The merchant sees the [[expired-subscription]] takeover on login until they buy a new plan. The storefront shows a *"is currently unavailable"* page ([[expired-subscription-data-lifecycle]]). |
| **Feature pack** | The pack's quota stops being added to the plan-feature lookup. Existing rows (e.g., products above the plan base) stay editable; new creates are blocked if the merchant is over the plan base. See [[subscription-feature-packs]]. |
| **App** | Once the paid period has passed, the storefront treats the app as not installed and the unpaid-apps clean-up (about every 12 hours) uninstalls it, with an Important admin alert. Its settings and data stay. A successful late Renew installs it again ([[plan-gates-paid-apps]]). |
| **Service** | Recurring services stop renewing. One-time services were already complete on first charge and have nothing to cancel. |
| **Theme** | The merchant keeps using the theme until `next_billing_date`; after that the storefront falls back to default styling. |

### Cancel rejections (the button shows but the endpoint refuses)

The Cancel endpoint throws inline errors in two situations:

- **LTA contracts** — *"This subscription has a related contract. Contact your account manager!"*. The subscription has `lta_contract_id` set. In modern Vue the Cancel button is HIDDEN for LTA-contract rows in the Actions column; the rejection only surfaces if the merchant calls the API directly.
- **Unfinished plan change** — *"This subscription has an unfinished plan change. Contact your account manager!"*. An automatic move to a higher plan by turnover was started on this plan subscription and not completed ([[subscription-plan-turnover]]).

### Restoring a mistaken cancellation (`canActivate` / free reactivation)

If no renewal attempt has failed AND the renewal date is still after today (UTC, the calendar the daily renewal job bills by), clicking **Renew** on the Canceled row flips it back to Active **for free** — no new charge, the paid cycle is kept. A saved payment method must still be on file; without one Renew answers *"No payment method found. Please add a payment method to renew the subscription."* See also [[subscription-renewal-retry]].

A row cancelled while Past due never qualifies, nor any row from its renewal date on: Renew then charges [[billing-cards|the saved card on file]] at once. If that card has expired, update it first ([[subscription-payment-methods]]).

### Where the Cancel button is HIDDEN

- LTA-contract rows (governed by the contract — only the account manager can cancel).
- Rows with `status = Canceled` or `Expired` (already off — only Renew is offered).
- `Once`-type rows (one-time purchases that don't recur — nothing to cancel).
- For non-owner staff / moderator accounts (they cannot reach `/admin/details/subscriptions` at all — see [[subscription-support-flow]]).

## Related

- [[merchant-subscription-lifecycle]] — hub.
- [[subscription-states]] — Canceled and Expired in the full state map.
- [[subscription-expiration]] — the Canceled → Expired transition on `next_billing_date`.
- [[subscription-renewal-retry]] — the Renew button + the `canActivate` free-reactivation path.
- [[subscription-feature-packs]] — how cancelling a pack interacts with the plan base.
- [[subscriptions]] — the list where the Cancel button lives.
- [[expired-subscription]] — destination after a plan Cancel's paid cycle ends.
- [[plan-vs-feature-pack]] — to decide whether to cancel a pack or downgrade the plan.

## Open Questions

None.
