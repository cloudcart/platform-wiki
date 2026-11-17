---
type: concept
nav_path: "Concept → Order status workflow → Side-effects"
aliases: ["Order status side effects", "Status change cascade", "What happens when status changes", "order.updated webhook", "Status change notifications", "Discount uses counter", "Stock decrement trigger"]
tags: [orders, statuses, side-effects, webhooks, notifications, stock, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-11-17
source_count: 5
---

> Part of [[order-status-workflow]]. See the hub for the other aspects (taxonomy, custom statuses, transitions, auto-transitions, negative semantics, action gates).

# Order status — side-effects of a transition

## Definition

Every successful status change — manual, bulk, API, gateway-driven, or auto-promoted — fires a **cascade of side-effects** in a fixed order. The side-effects are how stock, accounting, customer comms, and external integrations stay in sync with the order's operational reality, which is why getting the status right matters.

This page documents that cascade, the three switches that decide whether the customer email goes out, the two redundant discount-uses paths, and the important exception: on payment-gateway return / webhook paths most of the cascade is deliberately **suppressed**.

## Scope

Covered: the cascade fired by every status change; the customer-notification switches (`notify_customer` flag, the mail's own on/off, the store-wide switch) and the digital-files exception; the redundant discount-uses paths; the gateway-callback suppression; the three platform webhook events (`order.created`, `order.updated`, `order.deleted`).

Not covered here:

- The extra rules ONLY the 7 negative statuses observe (fulfillment reset, payment-auth release, the auto-created return, the reversal lock) — see [[order-status-negative-semantics]].
- Custom statuses' partial participation in the cascade — see [[order-status-custom]].
- Auto-promotion to `completed` — see [[order-status-auto-transitions]].

## Contrasts

- **History row vs webhook payload** — the [[orders-history]] row stores the renamed label / custom status name; the `order.updated` webhook always carries the stable status CODE (or the custom status's generated slug).
- **Counted vs negative statuses** — the discount `uses` figure is a **recount** across every order in a counted status (`paid` / `completed` / `fulfilled` by default), so moving an order into a negative status makes the number fall on the next sync. See [[order-status-negative-semantics]].
- **`notify_customer = 0` suppression vs digital-files exception** — suppression silences the status-change email but does NOT block the digital-files download-link email for paid orders containing digital products.
- **Admin-triggered change vs gateway callback** — an admin / API change runs the whole cascade. A routine gateway `pending → paid` on the payment-return or payment-webhook path runs only the first half.

## Where it applies

The cascade runs on every successful status change — admin click, bulk action, [[api-orders]] call, gateway sync, or auto-promotion. It fires in this order:

1. **Stock movement.** Whether stock moves at all is decided by the rule on [[order-status-side-effects-stock-discounts-webhooks]].

2. **Invoice / receipt number issued** — checked on every status change; each is issued once, when the order first is paid, completed, fulfilled or digital. Invoice: needs invoicing on ([[settings-invoicing]]); receipt: needs the N18 Audit app.

3. **Customer lifetime-spend recomputation queued.**

4. **The "post" block — webhook, then customer email, then history rows**, in that order:
   - **Webhook `order.updated`** to every endpoint subscribed in [[settings-hooks]]. The payload carries the status CODE (`pending`, `paid`, …), **not** the merchant's renamed label, so integrations don't break when statuses are renamed ([[order-status-custom]]).
   - **Customer status-change email queued** when the three switches ([[order-status-side-effects-customer-email]]) all allow it. The admin copy of the same email rides along inside this step — it is not an independent notification, so an order with `notify_customer` off sends neither the customer's copy nor the admin's.
   - **Two history rows** on [[orders-history]]: the typed action row (`order_paid`, `order_cancelled`, `order_completed`, `order_custom_status`, …) and a separate previous → new status row.

   This whole block is **skipped** on gateway paths — see [[order-status-side-effects-customer-email]].

5. **Discount uses recounted** — inline, plus a delayed resync queued ~10 s later (see [[order-status-side-effects-stock-discounts-webhooks]]).

6. **Payment authorisation released at the gateway** — only when the new status is negative and a pre-auth hold exists. See [[order-status-negative-semantics]].

7. **System return auto-recorded** — only for `cancelled` and `refunded`, and only on a committed sale. See [[order-status-negative-semantics]].

### Aspect pages

- [[order-status-side-effects-customer-email]] — the three switches that decide whether the status-change email goes out (no per-status control), queue timing, the digital-files exception, and the gateway paths that suppress the post block.
- [[order-status-side-effects-stock-discounts-webhooks]] — the actual stock rule (snapshotted decrement setting, no restock while `paid` / `authorized` / `completed`), the two redundant discount-uses recount paths, and the full set of order webhook events.

### When a custom status fires only part of the cascade

A custom status ([[order-status-custom]]) in a transition:

- ✓ Both history rows — the typed action row is `order_custom_status`.
- ✓ Customer status-change email — subject to the same three switches.
- ✓ Invoice / receipt number issuance.
- ✓ `order.updated` webhook, carrying the custom status's stable slug.
- ✓ Discount-uses recount (the recount itself will not count the order, since a custom status is not a counted status).
- ✗ NO stock decrement / restore — the stock rule matches built-in codes only.
- ✗ NO payment-authorisation release, even on a status the merchant named "Cancelled".
- ✗ NO auto-created return.
- ✗ NO auto-promotion — that requires `paid` + `fulfilled`.

So moving an order INTO a custom status freezes stock at the previous built-in-status state and leaves any pre-auth hold in place — merchants who want revenue exclusion, restock, or the hold released must use one of the built-in negative statuses ([[order-status-negative-semantics]]).

## Related

- [[order-status-side-effects-customer-email]] / [[order-status-side-effects-stock-discounts-webhooks]] — customer email, gateway suppression, stock, discount uses and webhook events in detail.
- [[order-status-workflow]] — hub.
- [[orders-history]] — the audit log written in the post block.
- [[settings-statuses]] — status taxonomy management (rename / add custom).
- [[marketing-omnichannel-mails-list]] — the status-change mail template + its active switch and the store-wide switch.
- [[notification-delivery]] — how the platform actually sends those emails.
- [[orders-notify-customer]] — per-order suppression toggle.
- [[settings-cart]] — `order_status_for_quantity_decrease` (stock trigger) + `order_complete` (auto-promote).
- [[settings-admin-notifications]] — admin staff notifications.
- [[settings-hooks]] — webhook subscriptions.
- [[inventory-decrement-timing]] — the stock-decrement step in detail.
- [[inventory-restock]] — the stock-restore step in detail.
- [[order-status-negative-semantics]] — the additional side-effects when transitioning into a negative status.
- [[order-status-auto-transitions]] — the auto-promotion step.
- [[order-status-custom]] — partial cascade participation.
- [[marketing-discounts]] — the `uses` figure recounted on every transition.
- [[orders-returns-lifecycle]] — the system return auto-recorded on cancel / refund of a committed sale.

## Open Questions

None.
