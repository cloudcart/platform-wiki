---
type: entity
nav_path: "Entity → Order → Money & accounting documents"
aliases: ["Payment record on order", "Mark paid", "Invoice number on order", "Credit number on order", "Receipt number on order", "Order payment records"]
tags: [entity, orders, money, payments, invoices, accounting, credit-note]
created: 2026-11-17
updated: 2026-11-18
source_count: 5
---

> Part of [[order]]. Aspect of [[order-entity-money]] (totals, VAT flag, currency lock, discount counting, revenue attribution).

# Order — Payment records & accounting documents

## Identity

The payment-and-documents side of an Order's money picture: the **payment records** linked to the order (one or more, each with its own status — see [[payment-status]]), how the manual **Mark paid** action changes them, and the issued **accounting documents** (invoice number, credit number, receipt number) with the gating and locking rules that follow from them. Order status and payment status move independently.

## Aliases

- **Issued documents** — invoice / credit note / receipt with numbers + dates.
- **Mark paid** — informal label for the manual `paid` transition (offline payments only).

## Key Attributes

### Payment records (one-to-many)

Each Order has **zero or more payment records**, each carrying:

- `provider` — payment provider (Stripe, PayPal, Borica, COD, bank transfer, etc.).
- `amount` — payment amount (integer cents).
- `provider_reference_id` — gateway transaction reference, used to reconcile refunds / captures.
- `status` — one of the 14 [[payment-status]] enum values.

The **most recent payment's status** is what [[orders-details]] surfaces in the payment row — but the order's overall `status` is **independent** of it (see *Independent payment status* below).

**Payment amount after an order edit.** When an edit changes the total, the latest payment follows the new amount due only while it is open (cash on delivery not yet collected, bank transfer, unpaid online attempt, authorization hold). A **completed** or **refunded** payment keeps the amount actually paid, so the order can show a total that differs from the paid amount. See [[order-pipeline-recalculation]].

### Manual "Mark paid" — updates existing record, doesn't create new

When the merchant clicks **Mark paid** via [[orders-payment-mark-paid]], the platform:

1. Updates the **existing** payment record's `status` to `completed` (it does NOT create a new record).
2. Emits `order.updated` to [[settings-hooks]] subscribers.
3. Writes an [[orders-history]] row.

This action runs **only on offline payment types** (COD, bank transfer, ePay POS-pay-after-arrival). Other providers (Stripe, PayPal, Borica) sync through the gateway — never marked paid manually.

### Independent payment status

Concrete examples: an order can be `status = completed` while its payment is `refunded` (refund issued after completion), or `status = pending` while its payment is `authorized` (pre-auth held, awaiting capture). See [[order-status-workflow]] for the full Order × Payment matrix.

### Issued accounting documents

Each Order has THREE optional document attribute pairs:

| Pair | Issued via | Numbering rule |
|------|------------|----------------|
| `invoice_number` + `invoice_date` | [[orders-invoice]] | Per [[settings-invoicing]], assigned at issue time. Not editable from any admin screen, though both are writable through [[api-orders]]. |
| `credit_number` + `credit_date` | [[orders-credit]] | The **whole-order** credit note. A **partial** credit note is not stored here — it lives on the return that produced it. See [[orders-credit-numbering]]. |
| `receipt_number` + `receipt_date` | [[orders-receipt]] | Cash receipt number; generated on issuance. |

All three default to `null` and are populated **at issue time only**. An issued number is never re-used.

Once `invoice_number` is populated the order is **frozen**: it can no longer be edited ([[orders-details-products]]) and its prices can no longer be converted from BGN to EUR.

### Credit-note gating

A credit note is allowed only when `status IN (cancelled, refunded)` AND the order has an `invoice_number` populated (per [[orders-credit]]). Otherwise the action is hidden on [[orders-details]] — see [[order-status-action-gates]] for the broader action-gate matrix.

### A credit note is never auto-cleared — it LOCKS the order instead

There is no auto-clearing of `credit_number` on any status change. The real rule is the opposite: once a `cancelled` / `refunded` order carries a credit number (or a return record), it is **locked** — it can no longer be moved to any non-reversal status, only toggled between `cancelled` and `refunded`. See [[order-status-entity-edge-cases]].

## Where it appears

- [[orders-details]] — payment row, "Edit payment", invoice / credit / receipt rows.
- [[orders-payment-mark-paid]] — manual paid transition for offline payments.
- [[orders-payment-capture]] — capture-style gateways (Borica Way4, DSK Bank and others).
- [[orders-payment-refund]] — refund flow.
- [[orders-payment-manual]] — manual payment record entry.
- [[orders-invoice]] — invoice issuance.
- [[orders-credit]] — credit-note issuance (gated by `status IN (cancelled, refunded)` + `invoice_number`).
- [[orders-receipt]] — cash receipt issuance.
- [[settings-invoicing]] — numbering scheme + template.

## Related

- [[order]] — hub.
- [[order-entity-money]] — parent aspect: totals, VAT flag, currency lock, discount uses, source attribution.
- [[payment-status]] — the independent payment-side 14-value enum.
- [[payment-provider]] — every payment record carries one provider.
- [[invoice]] — accounting document issued against the order.
- [[credit-note]] — accounting document for refunds / reversals.
- [[order-status-action-gates]] — gating matrix for refund / credit / mark-paid.
- [[order-status-entity-edge-cases]] — the reversal lock on credited orders.

## Open Questions

- None specific to this aspect; the open money questions are tracked on [[order-entity-money]].
