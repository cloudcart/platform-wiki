---
type: concept
nav_path: "Concept → Order processing pipeline → Stage 2 Status"
aliases: ["Order status change pipeline", "Stage 2 status transitions", "11 statuses side-effects", "Stock-bearing statuses", "Negative statuses", "Auto-created return"]
tags: [orders, lifecycle, status, side-effects, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-11-17
source_count: 5
---

> Part of [[order-processing-pipeline]]. See the hub for the other aspects (placement, payment sync, fulfillment, edits, edge cases).

# Order pipeline — Stage 2: Status change

## Definition

**Stage 2** fires every time an order's status transitions — the merchant picks a new status from the dropdown on [[orders-details]], a payment-gateway webhook flips the order to `paid`, the merchant cancels via bulk action, or any other path into a new status. This is the stage with the most side-effects: stock movements, invoice / receipt number generation, payment-gateway authorisation cancellation, discount-usage recount, webhook fan-out, customer email, two distinct history-row audit entries, and — on cancel / refund of a committed sale — an auto-recorded return.

## Scope

Covered:

- The 11 canonical statuses grouped by behaviour (stock-bearing / negative / authorized).
- The full status-change chain step by step, plus the route-gating that suppresses the post-events on the storefront checkout-submit route and on the payment-gateway return / webhook routes.
- Custom statuses as partial participants (no stock, no auth-cancel, no auto-created return).
- The auto-created system return on cancel / refund of a committed sale.

Not covered here:

- The allowed-transitions matrix (which status can follow which) — see [[order-status-workflow]].
- Payment-row status sync that cascades into Stage 2 — see [[order-pipeline-stage-3-payment]].
- Fulfillment add / remove (its own stage) — see [[order-pipeline-stage-4-fulfillment]].

## Contrasts

- **Stock-bearing vs negative vs `authorized`** — three behaviour groups, not 11 individual rules.
- **Standard vs custom statuses** — only the 11 canonical statuses move inventory, release a gateway authorisation, or auto-record a return; custom statuses still fire the webhook, the customer email, both history rows, invoice / receipt numbering and the discount recount.
- **Admin-driven change vs gateway callback** — an admin / API change runs the whole chain; a routine gateway `pending → paid` skips the post-events entirely (no webhook, no email, no history row).

## Where it applies

The 11 statuses (see [[order-status-workflow]] for the full transition rules):

- **Stock-bearing statuses** (count as "stock is out"): `paid`, `authorized`, `completed` — plus `pending` when the order's decrement setting is `pending`.
- **Negative statuses** (restock inventory + cancel any payment-gateway authorisation): `voided`, `timeouted`, `cancelled`, `failed`, `refunded`, `chargebacked`, `disputed`. Two of them — `cancelled` and `refunded` — additionally auto-record a system return on a committed sale.
- Which setting applies is **snapshotted onto the order at placement** (new stores are seeded with `pending`), so changing the store setting never affects existing orders.

### The status-change chain

Every status change runs up to 15 steps: stock movement, low / out-of-stock admin emails, search-index re-sync, invoice and receipt numbers, lifetime-spend recalculation, gateway authorisation release, discount-usage recount, the `order.updated` webhook, the customer email, the digital-download email, two history rows — and, on cancel / refund of a committed sale, the auto-recorded return and the reversal lock. Steps 9–13 are skipped on the checkout-submit and payment-gateway routes. The step-by-step tables and the route-gating are on [[order-pipeline-stage-2-status-chain]].

### Custom statuses — partial participants

Only the 11 canonical statuses (`authorized`, `pending`, `voided`, `timeouted`, `cancelled`, `failed`, `refunded`, `chargebacked`, `paid`, `completed`, `disputed`) move inventory, release a gateway authorisation, or auto-record a return. Custom statuses defined on [[settings-statuses]]:

- **DO** fire the `order.updated` webhook (carrying the custom status's stable `order-…` slug), queue the customer "status changed" email, write **both** history rows, generate invoice / receipt numbers, and run the discount-usage recount.
- **DO NOT** affect inventory, cancel a payment-gateway authorisation (even when labelled "cancelled"-like), or auto-record a return.

A merchant who uses a custom status to "mark cancelled" instead of the platform's `cancelled` ends up with: stock NOT restored, payment authorisation NOT released, no return record, and the order still counted in revenue. Use the canonical statuses for these transitions.

## Aspect pages

- [[order-pipeline-stage-2-status-chain]] — the 15-step status-change chain (conditions for each step) and the route-gating that skips the post-events on gateway and checkout-submit routes.

## Related

- [[order-pipeline-stage-2-status-chain]] — the step-by-step status-change chain.
- [[order-processing-pipeline]] — hub.
- [[order-pipeline-stage-1-place]] — placement pipeline; Stage 2 follows the first status assignment.
- [[order-pipeline-stage-3-payment]] — payment-row changes cascade into Stage 2.
- [[order-pipeline-stage-4-fulfillment]] — fulfillment add / remove can flip the status.
- [[order-pipeline-known-edge-cases]] — route-gating exceptions and other non-obvious behaviour.
- [[order-status-workflow]] — the 11 statuses + allowed transitions + custom statuses.
- [[orders-details]] — where the merchant triggers status changes.
- [[settings-statuses]] — custom-status definitions.
- [[settings-invoicing]] — invoice number generation gating.
- [[settings-hooks]] — webhook subscription + delivery log.
- [[settings-admin-notifications]] — low-stock / out-of-stock admin email gating.
- [[orders-notify-customer]] — `notify_customer` flag gating customer emails.
- [[marketing-omnichannel-mails-list]] — the single status-change email template + the store-wide kill switch.
- [[orders-returns-lifecycle]] — the auto-created system return and the reversal lock.
- [[inventory-decrement-timing]] — the `paid` vs `pending` decrement setting.
- [[products-change-log]] — per-product audit trail; each Stage 2 stock movement writes here.
- [[apps-store-locations]] — multi-warehouse app handling its own search-index sync.

## Open Questions

- **`disputed` behaviour** — confirm whether `disputed` is truly part of the negative-statuses group for auth-cancel purposes, or whether the platform treats disputes as a hold (verify).
- The open question on the discount-counter race (step 8) lives on [[order-pipeline-stage-2-status-chain]].
