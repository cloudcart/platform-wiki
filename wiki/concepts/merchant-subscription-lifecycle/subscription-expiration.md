---
type: concept
nav_path: "Concept → Merchant subscription lifecycle → Expiration + grace + destroy ladder"
aliases: ["Subscription expiration", "Expire subscriptions sweep", "10-day grace", "Unpaid subscription expiry", "Plan expiry", "Expired subscription takeover", "Destroy expired site", "Free Start Up inactivity expiry", "destroy:expired", "destroy:expired-startup"]
tags: [billing, subscription, plan, lifecycle, expiration, grace, destroy, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[merchant-subscription-lifecycle]]. See the hub for the other aspects (states, renewal-retry, cancellation, feature packs, payment methods, invoices, support flow).

# Subscription expiration + grace + destroy ladder

## Definition

A subscription becomes **Expired** when the daily `expire:subscriptions` sweep determines that the grace window after its last successful charge has run out. For failed-renewal subscriptions, that grace is **10 days after `next_billing_date`**. For Cancelled subscriptions, it ends on `next_billing_date` itself. Subscriptions under a long-term contract keep a **1-month** window (see below).

For **plan-type** subscriptions the admin-blocking [[expired-subscription]] takeover already runs from the first failed renewal (Past due) and stays after expiration; expiration also takes the storefront offline. For non-plan subscriptions (apps, packs, services, themes), only that one subscription stops working — the rest of the admin keeps functioning.

A separate, much longer ladder destroys site data: free Start Up sites destroyed 3 months after Expired (`destroy:expired-startup`), paid sites destroyed 6 months after Expired (`destroy:expired`).

## Scope

What this page covers:

- The 10-day grace after a failed renewal + the daily `expire:subscriptions` sweep that enforces it.
- The Canceled → Expired path (expiry on the renewal date, no grace).
- The [[expired-subscription]] takeover for plan-type subscriptions.
- The free-Start-Up inactivity expiry (30 days BG / 14 days DE).
- The long-term destroy ladders: 3 months (Start Up) / 6 months (paid).

What it does NOT cover:

- The retry schedule (days 0, 3, 7) that fills the window BEFORE expiry — see [[subscription-renewal-retry]].
- Cancel rejections and per-type Cancel side effects — see [[subscription-cancellation]].
- The full state list (Active / Past due / Canceled / Expired / Once) — see [[subscription-states]].

## Contrasts

- **Past due vs Expired** — both are recoverable with Renew; for a plan subscription both lock the admin behind [[expired-subscription]], and Expired also takes the storefront offline. For non-plan subscriptions Expired disables only that subscription.
- **Failed-renewal grace (10 days) vs Cancel (no grace)** — Past due gets 10 days from `next_billing_date`; a Cancelled subscription gets no extra grace because the merchant chose to stop.
- **Expired (state) vs Destroyed (data deleted)** — Expired is a status flag; all data stays. Destroyed is the much-later data-deletion sweep (3 / 6 months after Expired); after Destroyed, even paying CANNOT recover the data.
- **Card-failure expiry vs free-plan-inactivity expiry** — card-failure expiry runs from `next_billing_date`. Free-plan-inactivity expiry runs from last login (or last sandbox toggle) on free Start Up sites.

## Where it applies

### The 10-day grace after a failed renewal

After the [[subscription-renewal-retry|3-attempt auto-retry loop]] stops (attempts on days 0, 3 and 7, `failed_attempts = 3`), the subscription stays Past due. Once the original `next_billing_date` is **10 days** in the past, the daily `expire:subscriptions` sweep flips the subscription's `status` to **Expired**.

**Total grace window from the renewal date to expiry**: **10 days**. The merchant has the entire window to update the saved card on [[billing-cards]], click Renew on [[subscriptions]], fix [[billing-invoicing|invoice details]], or switch plans on [[plans]].

### Long-term contracts (1-month window)

Subscriptions bought under a long-term contract ([[contracts]]) are not expired one by one by the 10-day rule. The contract itself expires once its renewal date is **1 month** in the past; its expiry also issues the contract's penalty invoice.

### The Canceled → Expired path (on the renewal date)

Cancelled subscriptions are also expired by the daily `expire:subscriptions` sweep, but with a much tighter rule: `status == Canceled` AND `next_billing_date <= today`. They flip to Expired on the first daily sweep on or after their `next_billing_date`. There is no grace for cancellations — the merchant chose to stop.

Until that flip, the merchant keeps full access (a Canceled subscription counts as paid while its `next_billing_date` is still ahead). See [[subscription-cancellation]] for the "soft cancel" semantics.

### Per-type effect of Expired

| Subscription type | What stops working at Expired |
|-------------------|-------------------------------|
| **Plan** | Site status flips to Expired: the storefront shows an *"is currently unavailable"* page, and the admin stays behind the [[expired-subscription]] takeover that began at Past due. |
| **Feature pack** | The pack's quota stops adding to the plan-feature lookup. Existing rows stay editable; new creates are blocked over the plan-base limit. Clears the store's Past due status (see [[subscription-states]]). |
| **App** | The app's "is paid?" check returns false; storefront feature drops; admin actions block. The app's data stays for a late Renew. Clears the store's Past due status too. |
| **Service** | Recurring services stop. One-time services were already complete and unaffected. |
| **Theme** | Storefront falls back to the default theme. |

### The [[expired-subscription]] takeover (plan subscriptions only)

For plan subscriptions, every admin request from the first failed renewal (Past due) on, and after expiration, is redirected to `/admin/expired-subscription`: a modal *"You have unpaid subscriptions!"* with a single **Subscriptions** button that routes to [[subscriptions]]. Billing screens ([[subscriptions]], [[details-billing]], [[billing-cards]], [[billing-invoicing]], invoices, offers, contracts, settings, payment providers) stay reachable; everything else bounces back to the takeover. The allowlist and redirect mechanics are on [[expired-subscription-redirect]].

**Data is preserved** during the takeover — nothing is deleted on its own (until the destroy ladders below).

### Free Start Up inactivity expiry (separate from card failure)

The `expire_free_sites_notify` daily job runs `checkFreePlanExpireConditions` on every free Start Up site. Free sites that haven't been logged into for **30 days (BG) / 14 days (DE)** — or have had sandbox mode enabled that long — also hit the [[expired-subscription]] takeover. The job sends graduated warning emails at 1/3 and 2/3 of the threshold, then flips the site to Expired at the full threshold.

**Auto-reactivation**: logging in or disabling sandbox during the warning window resets the timer and automatically reactivates the site for free — no purchase needed for free plans. See [[expired-subscription]] for the per-issuer threshold table.

### Long-term destroy ladder (data deletion)

Two chained sweeps DELETE site data after a much longer Expired window:

| Sweep | Trigger | What it does |
|-------|---------|--------------|
| `destroy:expired-startup` | Chained after `expire:free-sites` | Deletes free Start Up sites that have been Expired for **3 months** — the site database is dropped. After this, data cannot be recovered even by paying. |
| `destroy:expired` | Same family | Deletes paid sites that have been Expired for **6 months**. |

Before these sweeps run, the merchant can always recover by clicking Renew on the failed plan row in [[subscriptions]] — the site flips back to Active immediately (no cache window) and the next admin request loads the dashboard normally. If the underlying plan is no longer active, Renew redirects to [[plans]] with the *"This plan is not active..."* message and the merchant must pick a new plan.

## Related

- [[merchant-subscription-lifecycle]] — hub.
- [[subscription-states]] — the Expired state in the full state map.
- [[subscription-renewal-retry]] — the 3-attempt loop (days 0, 3, 7) before expiry on day 10.
- [[subscription-cancellation]] — the Cancel → Expired path on the renewal date.
- [[expired-subscription]] — the admin-blocking takeover screen with the allowlist + by-issuer free-plan-inactivity thresholds.
- [[subscriptions]] — where the merchant clicks Renew during / after expiration.
- [[billing-cards]] — updating the card during the grace window.
- [[plans]] — switching plans during / after expiration.
- [[background-queue-inventory]] — `expire_subscriptions`, `expire_free_sites_notify`, `destroy:expired-startup`, `destroy:expired` daily jobs.

## Open Questions

None.
