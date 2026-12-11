---
type: concept
nav_path: "Concept → Order status workflow → Action gates → Refund & credit note"
aliases: ["Refund gate", "Credit note gate", "When can I issue a credit note", "Refund without invoice", "Кога мога да издам кредитно известие", "Възстановяване на плащане по поръчка"]
tags: [orders, statuses, gates, refund, credit-note, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 4
---

> Part of [[order-status-workflow]] — split from [[order-status-action-gates]], which keeps the action-availability table.

# Order status — action gates: refund and credit note

## Definition

The two gates that govern reversing a sale: the **refund** button, which follows the payment status rather than the order status, and the **credit note**, which needs an issued invoice number and, for the whole-order note, a `cancelled` / `refunded` status.

## Scope

Covered: the refund gate and the effects of a successful refund; the credit-note gate, the typical invoice → refund → credit-note flow, and the lock the credit note arms.

Not covered here: the full action-availability table and worked examples — see [[order-status-action-gates]]; the transitions themselves — see [[order-status-transitions]].

## Contrasts

- **Order-status-driven gate vs payment-status-driven gate** — Edit / Cancel / Mark as Completed / Issue credit note are gated by **order** status; **Refund** is gated by **payment** status ([[payment-status]]).
- **Credit-note gate** — every credit note requires `invoice_number` to be populated; the whole-order note (Full return) also requires the order in `cancelled` / `refunded`. A partial return's note does not depend on the order status.

## Where it applies

### Refund gate — driven by payment status, not order status

The **refund button** is gated by the **payment** status (see [[payment-status]]), not the order status. So an order can technically be refunded from any status where a payment record exists in `completed` state — including `pending` if a payment has been captured separately, or `completed` if the merchant paid out before completing the order.

After a successful refund:

- Order's `status` is set to `refunded`.
- Order's discount uses decrement (if the discount was counted at `paid`).
- Stock is restored (if it was decremented at `paid`) — see [[inventory-restock]].
- Customer notification fires (if enabled per [[settings-statuses]]).
- `order.updated` webhook fires ([[settings-hooks]]).
- The merchant can then issue a credit note via [[orders-credit]] — the credit-note gate (status in `cancelled` / `refunded` + invoice number populated) is now satisfied.

### Credit-note gate

Credit notes ([[orders-credit]]) are issued per return, and only when the order has an `invoice_number` already populated (an invoice was issued earlier). The whole-order note (Full return) also needs the order's `status` to be `cancelled` OR `refunded`; a partial return's note does not ([[orders-credit-eligibility]]).

Typical flow: issue the invoice while `paid` (populates `invoice_number`) → refund the order (status moves to `refunded`) → issue the credit note (gate now open). The credit note takes the next number of the store's own credit-note series, separate from invoice numbers ([[orders-credit-numbering]]).

Once the credit note is issued, the order can no longer be re-marked `paid` at all — the reversal lock closes it to everything except a `cancelled` ↔ `refunded` toggle. See [[order-status-negative-semantics]].

## Related

- [[order-status-action-gates]] — the action-availability table.
- [[order-status-workflow]] — hub.
- [[payment-status]] — separate field that gates the refund button.
- [[orders-credit]] — credit-note flow.
- [[settings-invoicing]] — credit-note numbering scheme.
- [[inventory-restock]] — stock restored on refund.
- [[settings-hooks]] — `order.updated` webhook.
- [[order-status-negative-semantics]] — the reversal lock.

## Open Questions

None.
