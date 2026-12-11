---
type: concept
nav_path: "Concept → Order processing pipeline → Known edge cases → Gateways & webhooks"
aliases: ["Gateway callback suppression", "No webhook after online payment", "No history row after payment", "Merchant revert event", "Duplicate gateway webhook", "Gateway timeout", "Webhook idempotency", "Webhook retry schedule", "Липсва уебхук след плащане", "Няма история след онлайн плащане"]
tags: [orders, lifecycle, edge-cases, webhooks, payments, troubleshooting, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 5
---

> Part of [[order-processing-pipeline]] — split from [[order-pipeline-known-edge-cases]], which keeps the "what can fail silently" symptom table.

# Order pipeline — Known edge cases: Gateways & webhooks

## Definition

The order-pipeline edge cases that come from payment gateways and webhook delivery: why a routine online payment leaves no webhook, email or history row, why a manual revert is a normal status change, how duplicate and timed-out gateway deliveries are handled, and how each webhook subscription decides between synchronous and queued delivery.

## Scope

Covered: gateway-callback suppression of the post-events; the absence of a merchant-triggered revert event; gateway timeouts + duplicate webhook delivery; per-subscriber sync vs queued delivery, linear retries and the `order.created` idempotency guard.

Not covered here: the full per-stage chains — see [[order-pipeline-stage-1-place]] / [[order-pipeline-stage-2-status]] / [[order-pipeline-stage-3-payment]] / [[order-pipeline-stage-4-fulfillment]] / [[order-pipeline-stage-5-edit]]; the other edge-case groups — see [[order-pipeline-known-edge-cases]].

## Contrasts

- **Always-on cascade vs route-gated post-events** — Stage 2's post-events (steps 9–13) are skipped on the storefront `checkout.payment.submit` route AND on the payment-gateway return / webhook routes. Cancellations and negative → positive recoveries are the two exceptions that still get them.
- **Gateway callback vs manual revert** — the gateway path skips the post-events; a merchant revert from [[orders-details]] runs the full chain.

## Where it applies

### Gateway callbacks silently skip the webhook, email and history row

The single most-reported "why didn't X fire": Stage 2's post-status-change chain (steps 9–13 — webhook, customer email, both history rows) is **skipped** on the payment-gateway return and webhook routes. Only two things still get them: a **cancellation**, and a **recovery** (a negative status returning to `paid` / `authorized` / `completed`, so fulfilment partners see the correction).

So a routine online payment moving the order `pending → paid` produces no `order.updated`, no customer email, and **nothing in the order's History tab**. Steps 1–8 (stock, invoice / receipt numbers, income recalc, discount recount) and the auto-created return all still run. The rationale is that the order's arrival was already conveyed by `order.created`.

The storefront's `checkout.payment.submit` route skips the same block for the same reason — there [[order-pipeline-stage-1-place]] handles the post-events instead.

### There is no "merchant-triggered revert" event

A merchant moving an order back to a previous status from [[orders-details]] runs the **normal, complete** Stage 2 chain — there is no special "post-events only" variant for it. The one event that does behave that way exists solely on the **storefront payment-return path**, where it re-fires the post-events for an order the gateway handled. Merchants and integrators should not expect a manual revert to skip stock movement or the discount recount; it does not.

### Gateway timeouts + duplicate webhook delivery

Payment gateways occasionally deliver the same webhook twice (e.g. the receiver returned a slow 200, so the gateway retried) or time out the original `purchase` call but later succeed in the background. The platform guards against double-decrementing stock via the per-line decrement-tracking flag (see [[inventory-restock]]). Each delivery is processed, but a status change to the status the order already has does nothing: a repeated delivery reporting the same outcome runs no second Stage 2 chain (no second stock move, invoice number, email or webhook). A later delivery that reports a different outcome is an ordinary status change.

### Sync vs queued webhook decision is per-subscriber

Whether a given `order.created` / `order.updated` delivery runs inside the request or is handed to a background job is a property of **that subscription**, not of how many subscribers exist. The platform never counts subscribers, and adding a second one does not introduce a delay on the first. See [[settings-hooks]].

Retries are **linear, not exponential**: a failed queued delivery is retried up to 5 times at 120s / 180s / 240s / 300s / 360s, after which the merchant is alerted. A failed *synchronous* delivery is queued once for a retry 60 seconds later.

`order.created` additionally carries a **24-hour idempotency guard**, so a retried or re-dispatched order creation cannot deliver it twice for the same order.

## Related

- [[order-pipeline-known-edge-cases]] — parent page + merchant-symptom table.
- [[order-processing-pipeline]] — hub.
- [[order-pipeline-stage-1-place]] — sync-vs-queued webhook decision; handles the post-events on the checkout-submit route.
- [[order-pipeline-stage-2-status]] — the Stage 2 chain that the route-gating modifies.
- [[order-pipeline-stage-3-payment]] — duplicate-webhook handling.
- [[inventory-restock]] — per-line decrement-tracking flag.
- [[settings-hooks]] — webhook subscription + delivery log + retries.
- [[orders-details]] — where the merchant changes status.

## Open Questions

None.
