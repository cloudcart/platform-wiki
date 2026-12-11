---
type: feature
nav_path: "Orders → Details → Products → Edit rules"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Why can't I edit order products", "Invoiced order line lock", "Order line edit gate", "Add product stock decrement", "Remove product restock", "Line save side effects"]
tags: [orders, order-details, products, line-edit, invoice-lock, inventory]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 4
---

> Part of [[orders-details]]. Aspect of [[orders-details-products]] (the products section).

# Order details — Products: edit rules & stock effects

## Purpose

When the order's line items can still be edited (and why an invoiced order's lines and discounts cannot), what adding or removing a line does to stock, and what every line save triggers.

## Where to find it

The middle of `/admin/orders/details/<order_id>`, below the header and above the action rows (Payment, Shipping, Fulfillment) — the products table.

## What the merchant can do here

Edit, add or remove lines only while the conditions below hold; after an invoice, correct through a return / credit note or a new order.

## Settings & fields

- `order_status_for_quantity_decrease` on [[settings-cart]] — decides when an added line's stock comes off.
- [[settings-invoicing]] — whether the invoice number (which locks editing) is issued automatically.

## Business rules

### An INVOICED order's lines and discounts can no longer be edited

**Once an invoice number has been issued for the order, the line-item editing UI disappears entirely** — no per-row cog, no **Add product**, no **Add order discount** / **Remove order discount** (the order-level discount sits in the same **+** menu). The customer's name / email and the shipping address stay editable under their own gates; the billing address locks with the invoice ([[orders-details-editability]]). This is a fiscal rule (Наредба Н-18): the fiscal document is already out, so quantities, prices, and discounts can no longer be changed on the order itself. **It applies regardless of the order's status (paid or unpaid) and regardless of fulfilment** — so **un-fulfilling / marking the order as not shipped does NOT re-open editing**, because the block is the invoice, not the fulfilment state.

The same lock applies to line and discount changes made through the admin API or GraphQL: they are refused with *"The order is invoiced and can no longer be edited. Correct it with a credit note or a return."*

To change what the customer actually receives after an invoice exists, the correction goes through a **credit note / return** ([[orders-returns]] → [[orders-credit]]), not an order edit. An overcharge with no goods coming back is refunded with **Refund an amount** ([[orders-returns-amount-refund]]). To sell an additional item, create a **new order** for it (it gets its own invoice).

### Line edit is otherwise gated on status + fulfilment

When the order is **not** invoiced, the per-row cog is rendered ONLY for **pending / paid / authorized** orders that are NOT fulfilled, with non-digital, non-fulfilled lines. For completed / cancelled / refunded / archived orders the table is read-only.

So the full condition for the editing UI is: **no invoice number** AND status ∈ `pending` / `paid` / `authorized` AND the order is not fulfilled.

### Removing a line restocks the variant

When the merchant removes a line via the cog → **Remove product**, the platform calls the restock path — if the line had been decremented from stock (per [[inventory-decrement-timing]]), its variant `quantity` is incremented back. The change is recorded on the product's [[products-change-log]] with `action = order` so the merchant can trace it.

### Adding a line does NOT auto-decrement at submit

The platform's standard decrement timing (set via `order_status_for_quantity_decrease` on [[settings-cart]]) decides when stock comes off — and it gates the add, too. **The added line decrements its stock immediately ONLY if the order's current status already qualifies** under the setting (or the order is already fulfilled): with `order_status_for_quantity_decrease = paid` the order must be `paid` / `authorized` / `completed`; with `= pending` those plus `pending`. Otherwise the new line is left undecremented (`tracked = no`) and comes off later when the order reaches a qualifying status. So adding a line to a `pending` order on a "decrement at `paid`" store does NOT touch stock yet; adding it to an already-`paid` order does so on the spot. See [[inventory-decrement-timing]].

### Side effects of line save

Every per-line save (edit / add / remove / add-discount / remove-discount) reloads `#order_preview`, `#order_summary`, `#order_history` panels. The save also runs the order's totals recompute (unless the **Recalculate lock** is engaged — see [[orders-details-actions]]) and fires the `order.updated` webhook via [[settings-hooks]].

## Related

- [[orders-details]] — hub.
- [[orders-details-products]] — the products section.
- [[orders-details-products-line-actions]] — the cog menu and discounts.
- [[orders-details-editability]] — the three edit gates side by side.
- [[orders-returns]] / [[orders-credit]] — correcting an invoiced order.
- [[inventory-decrement-timing]] — when adding / editing lines affects stock.
- [[inventory-restock]] — when removing lines restocks the variant.
- [[products-change-log]] — line-edit audit trail on the product side.
- [[settings-hooks]] — `order.updated` webhook.

## Open questions

None.
