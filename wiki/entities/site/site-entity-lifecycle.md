---
type: entity
nav_path: "Entity → Site → Lifecycle"
aliases: ["Site lifecycle", "Store lifecycle", "Site suspension", "Suspended store", "Site reactivation", "Account closure", "suspended_reason", "Store status", "Trial expiry", "Past due store", "Expired store", "Delete account", "Жизнен цикъл на магазина", "Спрян магазин"]
tags: [multistore, lifecycle, entity, core, suspension]
created: 2026-06-10
updated: 2026-12-11
source_count: 1
---

> Part of [[site]]. See the hub for the other aspects (identity & config, tenancy & resolution, relationships, maintenance & data).

# Site — Lifecycle

## Identity

This aspect covers **where the Site is in its life** — the phases it travels from signup through active use, an unpaid or expired plan, suspension, reactivation, and closure. The central rule: **a lapsed or suspended store keeps all its data and can be brought back; erasure is final.** The test environment before Go live has its own page, [[site-entity-test-environment]].

## Aliases

- **Suspended** (`status` / `suspended` flag) — the platform-set lapsed state.
- **`suspended_reason`** — the free-text field describing why a Site was suspended.
- **Reactivation** — flipping a suspended Site back to active once the cause is cleared.
- **Account closure** — the owner's cancellation of every store on the account, followed by erasure.

## Key Attributes

### The phases

1. **Signup** — the merchant signs up through the public registration on cloudcart.com. The platform creates the Site, assigns a Site ID, attaches the `<handle>.cloudcart.net` fallback domain, and starts the store on the free Start Up [[plan|Plan]] (or the partner-network equivalent), in the **test environment**. No plan purchase or card is part of signup.
2. **Active (free plan)** — the merchant explores, adds products, configures settings. The free plan's inactivity rules apply ([[plans-free-expiry]]).
3. **Active (paid)** — the merchant buys a plan in [[plans-purchase]] (monthly / yearly / 2-year) and can then **Go live**.
4. **Past due** — a renewal charge failed. The **storefront keeps selling**; the admin redirects every page except billing, subscriptions, invoices, offers, contracts, settings, payment providers and logout to the Expired Subscription screen ([[expired-subscription-redirect]]). The retry schedule is on [[subscription-renewal-retry]].
5. **Expired** — the grace after the missed renewal ran out ([[subscription-expiration]]), a cancelled plan reached its end date, or the free plan's inactivity window was reached. The storefront and the Storefront API **stop serving shoppers**; the admin stays behind the same takeover. Data is kept until the erasure date ([[expired-subscription-data-lifecycle]]).
6. **Reactivated** — the merchant pays or buys a plan; the store serves again with its data intact.
7. **Closure** — the owner deletes the account from the CloudCart Admin mobile app ([[mobile-admin-app-account-deletion]]): every store the account owns has its plan cancelled, keeps working to the end of the paid period, then expires and is erased later; renewing before the erasure brings the store back. A token with full access can start the same deletion ([[settings-pat-tokens-scopes]]). The web admin has no delete control; there an owner cancels the plan in [[subscriptions]]. Cases the app cannot automate (a contract, unpaid amounts, no subscription) go to the CloudCart team.

### Test environment until Go live

A new store takes orders only from the owner's e-mail until **Go live**, which needs a paid plan, happens once and deletes the test orders and customers. Full rules: [[site-entity-test-environment]].

### Suspension

Suspension is separate from an unpaid plan: it is a flag CloudCart sets on a store, with a free-text `suspended_reason`, typically for a terms-of-service violation. A suspended store's storefront shows a store-unavailable page; the admin stays reachable. CloudCart support lifts the suspension, and the store returns with its data intact. There is no automated abuse-detection suspension in the core platform.

An unpaid or expired plan is **not** a suspension: it follows the Past due → Expired path above, where the admin is redirected first and the storefront closes only at Expired.

### Carts and data survive

Nothing is deleted when a plan goes Past due or Expired, or when a store is suspended. Carts stay; a customer who returns after reactivation (within the cart's lifetime — see [[cart]]) finds the cart intact. Data is erased only by the long-term erasure after expiry ([[subscription-expiration]]).

## Where it appears

- [[plans]] / [[plans-purchase]] — upgrade flow that moves the Site from trial to paid and reactivates after a billing lapse.
- [[account]] — the owner's billing identity.
- [[expired-subscription]] — the admin takeover for a past-due or expired plan.

## Related

- [[site]] — hub.
- [[plan]] — free-plan expiry and renewal rules.
- [[site-entity-test-environment]] — test environment and Go live.
- [[account]] — the owning Account; closure is account-level.
- [[mobile-admin-app-account-deletion]] — the owner's Delete account action.
- [[cart]] — in-flight carts survive (subject to the cart lifetime).
- [[backup]] — closure / migration data is recovered via a support-requested backup snapshot.
- [[merchant-subscription-lifecycle]] — the subscription states behind Past due and Expired.

## Open Questions

No outstanding questions.
