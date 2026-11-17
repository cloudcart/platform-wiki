---
type: concept
nav_path: "Concept → Order processing pipeline → Known edge cases"
aliases: ["Order pipeline edge cases", "Order pipeline known issues", "Gateway callback suppression", "Gateway timeout", "Race conditions order pipeline", "Webhook idempotency", "Plan-expired side-effect"]
tags: [orders, lifecycle, edge-cases, troubleshooting, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-11-17
source_count: 5
---

> Part of [[order-processing-pipeline]]. See the hub for the other aspects (placement, status transitions, payment sync, fulfillment, edits).

# Order pipeline — Known edge cases

## Definition

This page catalogues the **non-obvious behaviours** of the order-processing pipeline — where the merchant's mental model diverges from what the code does. Most "why didn't X fire" tickets land on a case below. These are facts, not bugs — except where flagged.

## Scope

Covered: the edge cases, grouped into the three aspect pages below, plus a "what can fail silently" merchant-symptom table.

Not covered here: the full per-stage chains — see [[order-pipeline-stage-1-place]] / [[order-pipeline-stage-2-status]] / [[order-pipeline-stage-3-payment]] / [[order-pipeline-stage-4-fulfillment]] / [[order-pipeline-stage-5-edit]]; the decrement-timing setting — see [[inventory-decrement-timing]]; the transition rules — see [[order-status-workflow]].

## Contrasts

- **Designed silent failure vs surprise** — Steps 4–11 of Stage 1 and most of Stage 2 swallow exceptions by design. The merchant sees nothing in the admin UI; CloudCart support sees the error in the platform's log. The merchant calls this "failed silently"; the platform calls it "did not block the customer".
- **Always-on cascade vs route-gated post-events** — Stage 2's post-events (steps 9–13) are skipped on the storefront `checkout.payment.submit` route AND on the payment-gateway return / webhook routes. Cancellations and negative → positive recoveries are the two exceptions that still get them.

## Where it applies

Anywhere the pipeline behaves differently than a naive reading suggests.

### Aspect pages

- [[order-pipeline-edge-cases-gateway-webhooks]] — gateway callbacks skip the webhook / email / history row on a routine online payment; no "merchant-triggered revert" event; duplicate gateway webhooks and timeouts; per-subscriber sync vs queued delivery, linear retries and the 24-hour `order.created` guard.
- [[order-pipeline-edge-cases-background-jobs]] — the discount-counter race (15× retry), customer lifetime-spend lag, background jobs exiting on an expired plan, and the hidden `test_mail` kill switch for customer emails.
- [[order-pipeline-edge-cases-status-traps]] — custom statuses as partial participants, fulfilment removal bypassing the status pipeline, and the lock on an order cancelled after payment.

### What can fail silently — merchant-symptom table

Some failures are designed never to block the customer but may surprise the merchant:

| Symptom merchant reports | Likely cause | Where to verify |
|---|---|---|
| "Customer didn't get the confirmation email" | `notify_customer` off, the status-change template deactivated, the store-wide `customer_email_notifications` off, email queue backlogged, spam, or the `test_mail` kill switch active | [[orders-notify-customer]] + [[marketing-omnichannel-mails-list]] + [[background-queue-inventory]] + plan check |
| "My ERP didn't receive the webhook" / "Order missing from my external system" | Hook delivery failed all 5 retries; logged, but merchant must check the delivery log | [[settings-hooks]] → delivery log |
| "The discount usage counter doesn't match" | Discount sync hit a duplicate-key conflict 15× — extremely rare | Support ticket; CloudCart reconciles |
| "Invoice number not assigned" | No invoicing provider active, or plan excludes invoicing | [[settings-invoicing]] |
| "Stock count didn't move" | Product `tracked` off, [[apps-store-locations]] handling it elsewhere, or the order's snapshotted decrement setting is `paid` while the order is still `pending`. Note the setting is snapshotted at placement — changing it now will not affect this order | [[products-inventory]] + [[inventory-decrement-timing]] |
| "Customer's total spent is stale" | Income recalculation not fired yet (queued, no delay, processes per load) | [[background-queue-inventory]] |
| "Admin didn't get the 'new order' email" | `administrator_email_notifications` off, or the "New Order Add" notification's own switch off | [[settings-admin-notifications]] |
| "No history row / no email / no webhook after an online payment" | Routine gateway `pending → paid` — the post-event block is skipped by design | [[order-pipeline-edge-cases-gateway-webhooks]] |

## Related

- [[order-pipeline-edge-cases-gateway-webhooks]] / [[order-pipeline-edge-cases-background-jobs]] / [[order-pipeline-edge-cases-status-traps]] — the edge cases themselves.
- [[order-processing-pipeline]] — hub.
- [[order-pipeline-stage-1-place]] — sync-vs-queued webhook decision.
- [[order-pipeline-stage-2-status]] — the Stage 2 chain that the route-gating modifies.
- [[order-pipeline-stage-3-payment]] — duplicate-webhook handling.
- [[order-pipeline-stage-4-fulfillment]] — pre-auth capture edge cases.
- [[order-pipeline-stage-5-edit]] — edits-without-webhook surprise.
- [[inventory-debugging-playbook]] — the 6-step "stock changed" workflow.
- [[inventory-decrement-timing]] — `paid` vs `pending` setting.
- [[inventory-restock]] — per-line decrement-tracking flag.
- [[background-queue-inventory]] — queue per deferred side-effect.
- [[settings-hooks]] — webhook subscription + delivery log + retries.
- [[settings-admin-notifications]] — admin-email master switch + per-template flags.
- [[marketing-omnichannel-mails-list]] — customer-email master switch.
- [[settings-invoicing]] — invoice / receipt gating.
- [[orders-details]] — where the merchant changes status.
- [[settings-statuses]] — custom statuses.
- [[customers-details]] — *"Total spent"* surface.
- [[marketing-discounts]] — *"Uses"* counter surface.

## Open Questions

- The open questions on duplicate gateway webhooks and on `SITE_PLAN_EXPIRED` replay live on [[order-pipeline-edge-cases-gateway-webhooks]] and [[order-pipeline-edge-cases-background-jobs]].
- **`order.deleted` webhook** — currently disabled (commented out); is this permanent (orders are never hard-deleted, only soft-deleted via `cancelled`) or planned for a future release (verify).
