---
type: concept
nav_path: "Concept → Order processing pipeline → Stage 1 Place"
aliases: ["Order placement pipeline", "OrderCreated side-effects", "Stage 1 order place", "Order create chain", "What fires when an order is placed", "Draft to real order"]
tags: [orders, lifecycle, placement, side-effects, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-11-17
source_count: 4
---

> Part of [[order-processing-pipeline]]. See the hub for the other aspects (status transitions, payment sync, fulfillment, edits, edge cases).

# Order pipeline — Stage 1: Order placement

## Definition

**Stage 1** is the chain that fires when a brand-new order is created — the moment the customer clicks "Place order" at storefront checkout, or the merchant clicks **+ Add order** on [[orders-add]] for a manual offline-payment order, or a saved draft is finalised, or a [[apps-subscriptions|subscription]] renews. The order row + product lines are written, the payment gateway is contacted (for online providers), and a fan-out of secondary effects (admin email, webhook, search-index sync, customer-income recalc, live admin broadcast) is dispatched. Stock decrement does NOT happen here for storefront orders — that waits for the first status-bearing transition (see [[order-pipeline-stage-2-status]]).

## Scope

Covered:

- Four entry-points (storefront checkout, admin manual order, draft conversion, subscription renewal) and how they differ.
- The placement chain itself, step by step.
- Pre-action vs post-action split (`OrderCreated` vs `PostOrderCreated`).
- Synchronous vs queued effects in this stage.
- Draft-mode short-circuit — no events fire while `is_draft` meta is present.
- Banned-IP auto-cancellation for offline-payment orders.

Not covered here:

- Stock decrement (deferred to Stage 2 — see [[order-pipeline-stage-2-status]]).
- Online-payment confirmation arriving later — see [[order-pipeline-stage-3-payment]].
- Pre-checkout journey — see [[checkout-flow]] and [[cart-vs-order-lifecycle]].

## Contrasts

- **Storefront checkout vs admin manual order** — storefront fires the full chain end-to-end. Admin manual orders only fire Stage 1 when the payment provider is OFFLINE (cash on delivery, bank transfer); for ONLINE providers the merchant instead sends a payment-URL to the customer and Stage 1 fires later when the customer pays.
- **Draft vs confirmed** — admin manual orders start in **draft** (`is_draft` meta present). While drafted, NO webhooks fire and NO events fan out. The platform short-circuits every event side-effect. Once the merchant clicks **Confirm**, the draft flag is removed and the placement pipeline runs from the top.
- **Pre-action vs post-action events** — `OrderCreated` fires SYNCHRONOUSLY inside the same web request and runs the immediate work (gateway purchase call, row writes). `PostOrderCreated` fires RIGHT AFTER and runs the secondary effects (webhooks, emails, history rows). The split ensures the customer's HTTP response isn't blocked on a slow webhook receiver.

## Where it applies

Every entry point that produces a fresh order:

| Entry-point | Where the merchant sees it | Variation |
|---|---|---|
| **Storefront checkout** | Order appears on [[orders]] | Full chain — see [[order-pipeline-stage-1-placement-chain]] |
| **Admin manual order** | [[orders-add]] | Only fires when payment provider is OFFLINE; ONLINE providers defer to gateway return |
| **Draft conversion** | The draft surface inside [[orders-add]] | Identical to storefront flow once confirmed |
| **Subscription renewal** ([[apps-subscriptions]]) | Order appears on [[orders]] | The new-order notification, the `order.created` webhook and the other listeners fire when the renewal order is created, before the card is charged; the payment then arrives as `order.updated`. A cash-on-delivery renewal is announced on creation as well. See [[apps-subscriptions-billing-cycle]] |

### The placement chain

The chain runs 11 steps — guest-to-customer conversion, order + product-line write, gateway purchase call, admin "new order" email, lifetime-spend recalculation, `order.created` webhook, search-index quantity sync, per-product `product.updated` webhooks, session cleanup, live admin broadcast, banned-IP cancellation. Steps 1–3 are critical-path (failure aborts placement); steps 4–11 are swallowed-but-logged. The step-by-step table and the failure handling are on [[order-pipeline-stage-1-placement-chain]].

**Stock decrement does NOT happen here** for storefront orders. Stock moves only when the order's status transitions into a status that counts as "stock is out" under the decrement setting snapshotted onto the order at placement — see [[order-pipeline-stage-2-status]].

**Order is in "draft" until the merchant explicitly confirms it** for admin manual orders. While drafted, NO webhooks fire and NO events fan out. Once the merchant clicks **Confirm**, the pipeline runs from the top.

## Aspect pages

- [[order-pipeline-stage-1-placement-chain]] — the 11-step placement chain (when each step runs, the setting that changes it, what happens if it fails) and the Stage 1 failure handling.

## Related

- [[order-pipeline-stage-1-placement-chain]] — the step-by-step placement chain.
- [[order-processing-pipeline]] — hub.
- [[order-pipeline-stage-2-status]] — sibling stage that handles stock decrement once the order leaves `pending`.
- [[order-pipeline-stage-3-payment]] — sibling stage for the deferred online-payment confirmation that turns into a status change.
- [[order-pipeline-known-edge-cases]] — gateway timeouts, draft-confirm race conditions, and other Stage 1 edge cases.
- [[checkout-flow]] — pre-placement customer journey.
- [[cart-vs-order-lifecycle]] — entity-model differences between Cart and Order.
- [[orders-add]] — admin manual-order screen (draft entry-point).
- [[orders]] — order list where placed orders appear.
- [[settings-cart]] — `guest_to_customer` toggle.
- [[settings-admin-notifications]] — admin "new order" email gating (master switch + the notification's own row).
- [[settings-hooks]] — webhook subscription + delivery log.
- [[background-queue-inventory]] — which queue handles the deferred work.

## Open Questions

- The open questions on the banned-IP list screen (step 11) and the admin-side broadcast (step 10) live on [[order-pipeline-stage-1-placement-chain]].
