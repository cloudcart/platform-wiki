---
type: concept
nav_path: "Concept → Order processing pipeline → Stage 1 Place → Placement chain"
aliases: ["Order placement chain", "What fires when an order is placed step by step", "OrderCreated side-effects", "order.created webhook retry", "Admin new order email", "Banned-IP auto-cancel", "Stage 1 failure handling", "Какво се случва при създаване на поръчка", "Имейл за нова поръчка до администратора"]
tags: [orders, lifecycle, placement, side-effects, webhooks, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 4
---

> Part of [[order-processing-pipeline]] — split from [[order-pipeline-stage-1-place]], which covers the entry-points, the draft short-circuit and the pre- vs post-action split.

# Order pipeline — Stage 1: the placement chain

## Definition

The step-by-step chain that runs when a new order is placed — what fires, in which order, whether it runs inside the request or is queued, which setting changes it, and what happens when it fails.

## Scope

Covered: the 11 placement steps; failure handling in Stage 1 (critical-path vs swallowed-but-logged).

Not covered here: the four entry-points, the draft short-circuit and the `OrderCreated` / `PostOrderCreated` split — see [[order-pipeline-stage-1-place]]; stock decrement — see [[order-pipeline-stage-2-status]].

## Contrasts

- **Critical-path vs swallowed-but-logged** — steps 1–3 abort the placement on failure; steps 4–11 never surface to the customer and are captured in the platform's error log.
- **Sync vs queued webhook** — decided per subscription, never by how many subscribers exist (see [[settings-hooks]]).

## Where it applies

### The placement chain — what fires, in order

| # | Side-effect | When | Setting that changes it | If it fails |
|---|---|---|---|---|
| 1 | **Guest converted to customer** — if the storefront cart had a guest who completed checkout, their guest record gets turned into a full customer record (with the entered email, addresses, etc.) | Sync, before the order row is written | `guest_to_customer = yes` on [[settings-cart]] (when off, the guest stays as an anonymous one-time buyer) | Rethrown — placement aborts |
| 2 | **Order row + product lines written to the database** | Sync | n/a | Rethrown — placement aborts |
| 3 | **Payment-gateway "purchase" call** — for online payment providers, the platform calls the gateway to start the payment session (e.g., Stripe creates a PaymentIntent, the customer sees the gateway's pay page) | Sync | n/a | Rethrown — placement aborts |
| 4 | **Admin "new order" email queued** | Queued to the admin-notification background process | The master `administrator_email_notifications = yes` AND the "New Order Add" row's own on/off switch on [[settings-admin-notifications]] — when either is off, no admin email is sent | Swallowed (logged for CloudCart support) |
| 5 | **Customer lifetime-spend recalculation queued** | Queued | Platform-config gate (always on for active stores) | Swallowed |
| 6 | **Webhook `order.created` fan-out** — carries a **24-hour idempotency guard**, so a retried or re-dispatched creation cannot deliver it twice for the same order | Sync or queued **per subscriber** — each subscription carries its own flag; the number of subscribers is never counted (see [[settings-hooks]]) | Per-hook subscription on [[settings-hooks]] | Sync hook: swallowed for the customer's response, then retried once after 60s; queued hook: retried up to 5× at 120s / 180s / 240s / 300s / 360s; final failure alerts the merchant |
| 7 | **Storefront search index quantity sync** — every product on the order has its remaining stock pushed to the search index (so the storefront's *"only N left"* / *"sold out"* badges update) | Sync (event handler) | n/a | Swallowed |
| 8 | **Per-product `product.updated` webhook fan-out** — one webhook per product on the order (subscribers see the stock-changed payload) | Same machinery as `order.created`, minus the idempotency guard | [[settings-hooks]] | Same as above |
| 9 | **Storefront session cleanup** — UTM tracking data and Advanced-Search filters are dropped from the customer's session | Sync | n/a | Swallowed |
| 10 | **Live admin-dashboard broadcast** — *"new order"* notification appears on the merchant's [[notifications|admin notifications]] popover for any currently-logged-in admin | Sync WebSocket broadcast | Storefront-only (not fired for admin manual orders) | Swallowed |
| 11 | **Banned-IP cancellation** — if the order originated from an IP in the merchant's banned-IP list AND the payment provider is OFFLINE, the order is immediately auto-cancelled with `notify_customer = 0` and a reason recorded in `note_administrator` | Sync; after step 6 | Banned-IP list lives in admin-only screens; affects only offline-payment orders | Swallowed |

### Failure handling in Stage 1

Steps 1–3 (`guest_to_customer`, row writes, gateway purchase) are **critical-path** — failure rethrows and aborts the placement. The customer sees the error on the checkout page. The order row is rolled back.

Steps 4–11 are **swallowed-but-logged** — failure does NOT surface to the customer. The platform's error log captures them for CloudCart support to review. This is by design: a slow webhook receiver or a backed-up email queue cannot block the customer's "thank you" response.

## Related

- [[order-pipeline-stage-1-place]] — Stage 1 entry-points and draft handling.
- [[order-processing-pipeline]] — hub.
- [[order-pipeline-known-edge-cases]] — gateway timeouts and other Stage 1 edge cases.
- [[settings-cart]] — `guest_to_customer` toggle.
- [[settings-admin-notifications]] — admin "new order" email gating (master switch + the notification's own row).
- [[settings-hooks]] — webhook subscription + delivery log.
- [[notifications]] — the admin notifications popover.
- [[background-queue-inventory]] — which queue handles the deferred work.

## Open Questions

- **Banned-IP list UI** — confirm which admin screen exposes the banned-IP list to merchants (currently described as "admin-only screens") (verify).
- **WebSocket broadcast for admin manual orders** — verified that the live-dashboard broadcast is storefront-only; confirm whether any admin-side broadcast equivalent exists for manual orders (verify).
