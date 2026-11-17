---
type: concept
nav_path: "Concept → Order processing pipeline → Known edge cases → Status traps"
aliases: ["Custom status mark cancelled", "Custom status stock not restored", "Remove fulfilment status reset", "Order cancelled after payment cannot be reopened", "Order locked after cancellation", "Персонализиран статус отказана", "Поръчката е заключена след анулиране"]
tags: [orders, lifecycle, edge-cases, statuses, fulfillment, troubleshooting, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 5
---

> Part of [[order-processing-pipeline]] — split from [[order-pipeline-known-edge-cases]], which keeps the "what can fail silently" symptom table.

# Order pipeline — Known edge cases: Status traps

## Definition

The order-pipeline edge cases where a status move does less, or something different, from what the merchant expects: a custom status used to "mark cancelled", a removed fulfilment that rewrites the status without a status change, and a paid order cancelled by mistake that can no longer be re-opened.

## Scope

Covered: custom statuses as partial participants; fulfilment removal bypassing the status pipeline; the lock on an order cancelled or refunded after payment.

Not covered here: the full per-stage chains — see [[order-pipeline-stage-1-place]] / [[order-pipeline-stage-2-status]] / [[order-pipeline-stage-3-payment]] / [[order-pipeline-stage-4-fulfillment]] / [[order-pipeline-stage-5-edit]]; the other edge-case groups — see [[order-pipeline-known-edge-cases]].

## Contrasts

- **Canonical vs custom status** — only the canonical statuses restore stock, release an authorisation and record a return; a custom status fires the rest of the chain.
- **Status change vs fulfilment removal** — a status change runs Stage 2; removing a fulfilment rewrites the status directly with no status-change event.

## Where it applies

### Custom statuses are partial participants

A merchant using a custom status (defined on [[settings-statuses]]) to "mark cancelled" instead of the canonical `cancelled` status ends up with: stock NOT restored, payment authorisation NOT released, no return recorded, and the order still counted in revenue. What custom statuses DO fire is everything else — the `order.updated` webhook, the customer email, **both** history rows, invoice / receipt numbering, and the discount recount. See [[order-pipeline-stage-2-status]].

### Removing a fulfilment bypasses the status pipeline entirely

Removing a fulfilment rewrites the order's status directly — back to `paid` if a completed payment row exists, otherwise `pending` — **without** running a status change. No status-change event fires, so there is no history row, no customer email and no `order.updated` from the status side. And the restock on that path only runs for orders whose snapshotted decrement setting is `paid`; on a `pending`-configured store, removing the fulfilment gives no stock back.

### An order cancelled after payment cannot be re-opened

Cancelling or refunding a **committed** sale auto-records a system return, and that record (or an issued credit number) **locks** the order's status: from then on it only toggles between `cancelled` and `refunded`. A merchant who cancels a paid order by mistake cannot flip it back to `paid` — the platform answers *"The order is locked after a cancellation/refund — its status can no longer be changed."* See [[order-status-negative-semantics]].

## Related

- [[order-pipeline-known-edge-cases]] — parent page + merchant-symptom table.
- [[order-processing-pipeline]] — hub.
- [[order-pipeline-stage-2-status]] — custom statuses in the Stage 2 chain.
- [[order-pipeline-stage-4-fulfillment]] — fulfilment add / remove.
- [[order-status-negative-semantics]] — the reversal lock.
- [[settings-statuses]] — custom statuses.
- [[inventory-decrement-timing]] — `paid` vs `pending` setting.

## Open Questions

None.
