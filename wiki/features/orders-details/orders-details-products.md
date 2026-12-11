---
type: feature
nav_path: "Orders → Details → Products"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Order products section", "Ед. цена", "Междинна сума", "Безплатна доставка", "Order summary products", "Order line items", "Order line edit", "Per-line discount", "Add product to order"]
tags: [orders, order-details, products, line-edit, discount]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[orders-details]]. See the hub for the other aspects (header, addresses, payment, shipping, history, actions, known issues).

# Order details — Products section

## Purpose

The main content area of the order details page — the products table that lists every line item on the order, with per-row actions to edit quantity, override price, replace the product, add or remove a line-level discount, edit per-item / per-order options, and remove the line. A `+` button under the table opens the **Add product** picker. Below the table sit the comments and totals panels and the order-level discount slot.

This page documents the SECTION as it appears on order details. The full field-by-field reference for line edits, additions, deletions, and the per-line discount modal lives on [[orders-products]].

## Where to find it

The middle of `/admin/orders/details/<order_id>`, below the header and above the action rows (Payment, Shipping, Fulfillment).

## Aspect pages

- [[orders-details-products-line-actions]] — the per-row cog menu, the order-level discount modal, line vs order discount mechanics.
- [[orders-details-products-edit-rules]] — the invoice edit-lock, the status / fulfilment gate, stock effects of adding and removing lines, side effects of a line save.

## What the merchant can do here

### Products table

A three-row layout per line:

- **Image + name** — click either to open the product editor in [[products-products]].
- **Import-source icon** — a line whose product originated from an import shows a small icon next to its name: an **XML** badge (tooltip = the source feed name) for products brought in via [[apps-xml-import|XML Import]] / [[apps-xml-sync|XML Sync]], or an app-keyed badge (tooltip = the import source) for products from another app import. Manually-added / catalogue products show no icon — so the icon is a quick "where did this product come from" cue on the order.
- **Single price, quantity, line total** — read-only columns.
- **Per-row metadata** — SKU, barcode, variant parameters, line-level options (length / square / engraving / gift-wrap), digital files, applied discounts, fulfillment status indicator (see [[orders-details-shipping]] for the badge states).
- **Per-row settings cog** — appears only for **non-invoiced**, non-fulfilled pending / paid / authorized orders with non-fulfilled, non-digital lines. The cog opens a menu (see below). **An invoiced order has no cog at all** — see Business rules.

### Per-row cog menu and order-level discount

The cog offers **Edit**, **Replace**, **Add / Remove product discount**, **Remove product** and the **Fulfillment popover**; a separate `+` on the order summary opens **Add order discount** (existing or manual). Visibility per item and the discount mechanics are on [[orders-details-products-line-actions]].

### Add product (below the table)

The `+` button under the products table opens an **Add product** browser (a wide window, or a side panel in preview mode): a searchable grid of catalog products with a quantity and **Add** per row. For a product with variants the merchant picks the variant; every variant is listed, whatever its parameter's **Active** switch says. The line appears at once. Full field catalogue: [[orders-products]].

### Two-column footer below the table

- **Comments** (admin-only note) — see [[orders-details-actions]] for the Save flow.
- **Totals** — subtotal + shipping + discount + tax + total. A small lock / unlock icon next to the shipping subtotal toggles the **Recalculate lock** — see [[orders-details-actions]].

### How a line and the totals read

| Element | What it shows (EN / BG) |
|---|---|
| Unit-price column, **Unit price** (*Ед. цена*) | Price per unit after the line's discounts, with length / area options included; on a discounted line the price before the discount is shown beside it. |
| Quantity, e.g. `1 / 18` | Ordered quantity / stock left of that variant now (with [[apps-store-locations]] and a delivery zone: stock in that zone's shops). `/ ∞` when stock is not tracked; *"Not available"* (*"Няма наличност"* / *"Недостатъчно количество"*) when stock is short. |
| Discount under the name (red) | Per-unit amount, then the name: `-<amount> (Discount: <name>)` / *(Отстъпка: …)*; a cross-sell discount reads *Cross Sell* / *Крос продажби*; a code adds *"Discount code: "* / *"Код за отстъпка: "*. |
| Other options | One sub-row each: *Option name: value*, the option's price, quantity (1, or the line's quantity for a per-item option) and a total for a once-per-line option. |
| Totals rows | The order's own rows, named in the store's language when the order was placed: **Subtotal** (*Междинна сума*), **Shipping: <method>** (*Доставка: …*), discount rows, tax rows, **Total** (*Общо*). A free-shipping row from a payment method or from a cart rule reads **Free Shipping (<name>)** (*Безплатна доставка (…)*) in both cases; only the name in brackets tells the source. |

Line prices are the product prices copied onto the order, so they are with or without VAT exactly as the store's catalogue prices are ([[tax-pricing-models]]); the Price field of the line **Edit** window works in the same basis. Control labels: **Add product** (*Добави продукт*), **Edit** (*Редактирай*), **Replace** (*Замяна*), **Delete** (*Изтриване*), **Add product discount** (*Добави отстъпка към продукта*), **Add order discount** (*Добави отстъпка към поръчката*).

## Settings & fields

The products section reads from the order's line items. The fields on each line are NOT directly editable from this page's table — every edit goes through the per-row cog → modal flow on [[orders-products]].

Per-product price overrides, per-item option price overrides, and per-order option price overrides are all set on the line-edit modal. Discount values (flat vs percent) and amounts are set on the line-discount modal. The current values are reflected on the line row after save.

## Business rules

The editing UI exists only when there is **no invoice number** AND the status is `pending` / `paid` / `authorized` AND the order is not fulfilled — an invoiced order loses all line editing, whatever its status or fulfilment. Removing a line restocks; an added line decrements only if the status already qualifies; every line save recomputes totals and fires `order.updated`. Detail on [[orders-details-products-edit-rules]]. Discount rules (manual-only line discounts, cascading "modifications") are on [[orders-details-products-line-actions]].

## Related

- [[orders-details]] — hub.
- [[orders-products]] — full per-line edit field catalogue (canonical detail page).
- [[orders-discount-add]] — order-level + line-level discount flow.
- [[orders-ordered-products]] — the cross-order ordered-products report.
- [[products-products]] — clicking a product image / name opens the product editor here.
- [[inventory-decrement-timing]] — when adding / editing lines affects stock.
- [[inventory-restock]] — when removing lines restocks the variant.
- [[products-change-log]] — line-edit audit trail on the product side.
- [[marketing-discounts]] — definitions of the "existing discount" campaigns surfaced in the order-level picker.

## Open questions

None.
