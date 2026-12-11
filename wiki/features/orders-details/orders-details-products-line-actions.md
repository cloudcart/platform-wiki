---
type: feature
nav_path: "Orders → Details → Products → Line actions & discounts"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Per-row cog menu", "Replace product on order", "Замяна на продукт", "Per-line discount", "Add order discount", "Remove product from order"]
tags: [orders, order-details, products, line-edit, discount]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 4
---

> Part of [[orders-details]]. Aspect of [[orders-details-products]] (the products section).

# Order details — Products: line actions & discounts

## Purpose

What the per-row settings cog on the order's products table offers and when each item appears, the separate order-level **Add order discount** modal, and how line and order discounts are stored and removed.

## Where to find it

The middle of `/admin/orders/details/<order_id>`, below the header and above the action rows (Payment, Shipping, Fulfillment) — the products table.

## What the merchant can do here

### Per-row cog menu

| Menu item | When visible | What it does |
|---|---|---|
| **Edit** | Always (when the cog is visible — i.e. the order is **not invoiced**, is pending / paid / authorized, and not fulfilled) | Opens the [[orders-products]] edit modal — quantity, price override, per-line options, per-order options. |
| **Replace** (*Замяна*) | Always (cog visible) | Opens the product picker, titled **Replace product** (*Замяна на продукт*). The picked product takes this line's place in one step, so totals and the wallet reconcile once. The new line is created exactly as by **Add product** — same price rule, stock take and add-side effects ([[orders-products-add]]) — and the old line is then removed as by **Remove product**, its stock returned. Because the new line is added before the old one goes, Replace also works on an order's only line, which **Remove product** refuses. Toast: *"Product replaced successfully"* (*"Продуктът е заменен успешно"*). |
| **Add product discount** | Line has NO existing manual discount AND isn't MSRP | Opens the line-discount modal — see [[orders-products]] for the full field catalogue (type: flat / percent, amount mask). |
| **Remove product discount** | Line has ≥1 discount | If line has multiple stacked discounts, opens a picker panel asking WHICH to remove. If single discount, fires a direct delete confirmation. |
| **Remove product** | Always (cog visible) | Deletes the line. Restocks the line's variant if it had been decremented — see [[inventory-restock]]. |
| **Fulfillment popover** | Line has fulfillment metadata | Opens a small modal showing the fulfilment details for ONE specific line (read-only — no partial-fulfilment controls). |

### Order-level discount slot

A `+` button on the order summary opens **Add order discount** — a separate modal (NOT the line-discount modal):

- **Choose discount** (BG: *Избери отстъпка*) select: *(blank)* / **This discount already exists** (*Съществуваща отстъпка*) / **Manual discount** (*Създай нова отстъпка*).
- **Existing discount target** — the store's discounts that fit (visible only when source = Existing): no-code "order over" discounts whose threshold the order's subtotal reaches, and coded discounts of the kinds "order over", "all products" and **free shipping**. So a shipping discount can be added to a placed order only by picking an existing free-shipping discount that has a code. With none, a *"No discounts available"* alert shows.
- **Manual discount type** — **Flat type** (*Сума*) / **Percent type** (*Процент*) (visible only when source = Manual); there is no manual free-shipping type.
- **Manual discount value** — currency / percent mask input.

Visibility: only when no existing order-level discount AND no shipping discount. Full flow: [[orders-discount-add]].

## Settings & fields

Per-product price overrides, per-item option price overrides, and per-order option price overrides are all set on the line-edit modal. Discount values (flat vs percent) and amounts are set on the line-discount modal. The full field catalogue is on [[orders-products]].

## Business rules

The cog appears only when the line can be edited at all — see [[orders-details-products-edit-rules]].

### Manual discount vs existing discount

The **Existing discount picker is currently commented out in the code** for the per-line discount modal — only manual line discounts are exposed today. The merchant can still pick existing campaigns from the order-level discount modal.

### Discount "modifications" — cascading line entries

When an order-level discount is applied, the platform creates cascading line-level entries (called "modifications") that mirror the discount across individual lines. Removing a single line's discount entry is handled by the `delete-modification` route; removing the parent discount uses `delete-discount`. The merchant doesn't see the distinction directly — the cog menu picks the right route automatically. See [[orders-discount-add]] for the full flow.

## Related

- [[orders-details]] — hub.
- [[orders-details-products]] — the products section.
- [[orders-details-products-edit-rules]] — when the cog is shown and what a line save does.
- [[orders-products]] — full per-line edit field catalogue (canonical detail page).
- [[orders-discount-add]] — order-level + line-level discount flow.
- [[inventory-restock]] — when removing lines restocks the variant.
- [[marketing-discounts]] — definitions of the "existing discount" campaigns surfaced in the order-level picker.

## Open questions

None.
