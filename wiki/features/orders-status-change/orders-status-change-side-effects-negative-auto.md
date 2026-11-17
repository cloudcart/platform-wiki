---
type: feature
nav_path: "Orders → Order details → Status → Side effects → Negative statuses & automatic changes"
route_name: admin.orders.change-status
route_path: /admin/orders/action/status/:order_id/:status
aliases: ["Cancel creates a return", "Order locked after cancellation", "Reversal lock", "Draft flag cleared on status change", "Digital auto-fulfillment", "Auto-promotion to Completed"]
tags: [orders, status, side-effects, pipeline, returns, auto-complete, draft]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 5
---

> Part of [[orders-status-change]]. Aspect of [[orders-status-change-side-effects]] (the chain order, settings and cross-cutting rules).

# Order status change — side effects 5–10: negative statuses & automatic changes

## Purpose

The side effects that change the order itself beyond its status: what a negative status resets and releases, the system return auto-recorded on cancelling / refunding a committed sale, the reversal lock that follows, the draft flag being stripped, the automatic fulfilment of digital lines, and the auto-promotion to `Completed`.

## Where to find it

The side effects are not surfaced as a single UI block — the merchant observes them across multiple surfaces: a history row appears in [[orders-history]], a customer-notification email may arrive, stock may decrement on the affected variants ([[products-inventory]]), an invoice may be auto-generated ([[orders-invoice]]), and the `order.updated` webhook fires ([[settings-hooks]]).

## What the merchant can do here

Nothing directly — these run automatically. Use the rules below to explain "the cancelled order shows a return", "I can't move the cancelled order back to Paid" or "the order went to Completed by itself".

## Settings & fields

- [[settings-cart]] — `order_complete` (auto-promotion).

## Business rules

### Side effect 5 — Negative-status auto-effects

When the merchant moves an order to ANY NEGATIVE status (`Cancelled`, `Voided`, `Refunded`, `Failed`, `Disputed`, `Chargebacked`, `Timeouted`), the platform resets fulfillment to `not_fulfilled` if it was `fulfilled`, releases any payment authorisation at the gateway, and restocks per the rule above. See [[orders-status-change-fulfillment-gate]] for the fulfillment + authorization mechanics.

### Side effect 6 — Cancelling / refunding a committed order auto-creates a return

Moving an order to **`Cancelled` or `Refunded`** — and only those two of the seven negative statuses — auto-records a **system return** when the order was a committed sale (already invoiced, or coming from a positive status such as `Paid`). The return is created straight as `returned`, with source `refund`, created by the system, covering the whole remaining quantity. No credit note is needed, and it is idempotent.

Merchant-visible consequence: these are real return records, so cancelled paid orders show up in return reporting even though no goods came back. See [[orders-returns-lifecycle]].

### Side effect 7 — The reversal lock closes the order

Once that return record exists — or once a credit number has been issued — the cancelled / refunded order's status is **locked**. From then on the only accepted change is a toggle between `Cancelled` and `Refunded`; anything else is refused with *"The order is locked after a cancellation/refund — its status can no longer be changed."*

So an order cancelled by mistake **after** it was paid or invoiced cannot simply be flipped back to Paid. A plain cancel of a never-committed order has no return record and stays reversible. See [[orders-status-change-transition-rules]].

### Side effect 8 — Draft flag stripped on first non-Cancelled status

If the order still carries the `is_draft` meta when the merchant changes status, that flag is silently removed as part of the change — EXCEPT when the target is `Cancelled` (which doesn't strip the draft flag). So a draft can be promoted to a live order simply by setting any non-Cancelled status on it.

### Side effect 9 — Paid + digital products = auto-fulfillment record

When the merchant marks an order `Paid` AND the order contains digital products AND fulfillment is not already complete, the platform auto-creates a fulfillment record covering the digital line items (so the file-download email can fire). The merchant doesn't need to manually fulfill digital items. See [[orders-status-change-fulfillment-gate]] for the interplay with external-shipping orders.

### Side effect 10 — Auto-promotion to Completed

If the resulting state is `Paid` + `fulfilled` (e.g. via the digital auto-fulfillment above) AND [[settings-cart]] `order_complete` is set, the order is promoted to `Completed` **before** the change event fires. So the merchant gets **one** history row, **one** webhook and **one** email, all reading `Completed` — not a Paid pair followed by a Completed pair.

When the promotion instead comes from adding a fulfilment to an already-`Paid` order, it is applied silently as the order is saved: **no** status-change event at all, so no history row, no email and no `order.updated`. See [[order-status-auto-transitions]].

## Related

- [[orders-status-change]] — hub.
- [[orders-status-change-side-effects]] — the chain order and cross-cutting rules.
- [[orders-status-change-side-effects-core]] — side effects 1–4.
- [[orders-status-change-transition-rules]] — the reversal lock as a transition rule.
- [[orders-status-change-fulfillment-gate]] — fulfillment + payment-authorization auto-effects.
- [[orders-returns-lifecycle]] — the system return auto-recorded on cancel / refund.
- [[orders-credit]] — the credit number arms the reversal lock.
- [[order-status-auto-transitions]] — the auto-promotion to Completed, including the silent fulfilment route.

## Open questions

None.
