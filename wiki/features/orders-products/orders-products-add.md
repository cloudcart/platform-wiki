---
type: feature
nav_path: "Orders → Order details → Products → Add"
route_name: admin.orders.products.store
route_path: /admin/orders/action/products/:order_id/store
aliases: ["Add product to order", "Order add line item", "Order line add", "Product picker on order", "Dobavi produkt v porachka"]
tags: [orders, products, line-items, add, picker]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[orders-products]]. See the hub for the other aspects (edit, delete, line discount, fulfillment popover, stock effects, side effects).

# Order products — Add line

## Purpose

The flow for **adding a new product line to an existing order**: `+ Add product` under the products table on [[orders-details-products]], pick a product, variant and quantity (optionally overriding the unit price for this line), save. The same picker serves **Replace** in the row menu and draft-order construction on [[orders-add]].

## Where to find it

From [[orders-details]] → products table → `+ Add product` button below the table (or as an empty-state CTA if the order has no lines yet). The button opens the picker as a side-panel (in preview mode) or a wide modal.

## What the merchant can do here

- **Browse / search** the catalog via the standard products filter (vendor / category / status / tags / text search) — same controls as the main [[products-products]] list.
- **Pick a variant** when the product has one (one dropdown per parameter).
- **Fill in per-product fields** (custom checkboxes / text / textarea / radio / select / file / image / length / square / weight options).
- **Type a quantity** (supports fractional values — min 0.001).
- **Override the per-unit price** for this line only by ticking the `override_price` checkbox and typing a `price` value.
- **Save**.

## Settings & fields

### Picker (Modal 1)

| Element | Notes |
|---|---|
| **Filter bar** | Reuses the products list filter UI from [[products-products]]. |
| **Listing columns** | Image + name (`name`) — Parameters — Quantity (clickable, opens Add modal) — Edit icon. |
| **Empty state** | "No products to show" when the catalog is empty. |

The merchant clicks the quantity cell on a row → opens the Add modal below.

### Add modal (Modal 2 — `product/add.tpl`)

| Field | Element | Default | Notes |
|---|---|---|---|
| **Parameter selector(s)** | Dropdowns | — | One per product parameter. Picking the first enables the second. |
| **Per-product fields** | Variable | — | The product's options, two per row. |
| **Variant info table** | Read-only | — | Shown after parameters resolve: SKU / Barcode / Price (with discounted variant) / Quantity / Weight. |
| **Quantity** | Text input | `minimum_unit` from variant (default `1`) | Numeric, min 0.001 (fractional supported). When `grocery_store` app is installed AND variant has a unit configured, decimal step + min + step-divisibility come from the unit definition. |
| **Price override** (BG: *Промени цената*) | Checkbox (`override_price`) | **CHECKED** | The modal always opens with it ticked and the Price field empty. Ticked, the typed `price` is the line's unit price and a price must be entered to save; unticked, the variant's current catalog price is used. |
| **Price** | Text input (currency mask) | empty | Manual per-unit price; only honoured when `override_price` is checked. |

On save the order summary, customer and address panels reload.

### Pricing snapshot at add-time

The platform reads the variant's **current** catalog price at the moment of save and writes it to the line. A later catalog price change does NOT auto-propagate to existing order lines. See `## Pricing — snapshot` on the hub.

## Business rules

### Add is gated on order state

The `+ Add product` button shows only while the order has no invoice number, its status is `pending`, `paid` or `authorized`, and it is not fulfilled; any other status (completed, refunded, cancelled, custom), a fulfilled order or an invoiced one hides it. See [[orders-details]] header for the editable-state matrix.

### Length, weight and area options scale the line as in the cart

When the product has a **length**, **square** (area) or **weight** option, the line's price and weight are scaled by the value entered, exactly as the storefront cart does: a carpet priced per metre and added at 200 cm costs twice the per-metre price ([[products-options-pricing]]). A price typed under **Price override** counts as the price per such unit and is scaled the same way. A product discount, including a fixed-price one, is applied after the scaling, and the option's own price stays on the line.

### Stock validation — variant must have enough

When the variant has `tracking = yes` AND `continue_selling = no` AND the requested quantity exceeds available stock, the platform throws *"Not enough quantity for `<quantity>`"* and the line is NOT added. No auto-cap. When `continue_selling = yes`, oversell is allowed — see [[orders-products-stock-effects]].

### Saving re-quotes shipping; a courier error cancels the add

On an order with a shipping method the save asks for a fresh shipping price. If that fails, the popup shows the reason (for example the courier's *"Request cannot be modified after it has been sent!"*) and nothing is added. See [[orders-products-courier-requote]].

### Last product cannot be removed → adding is mandatory before delete

The platform requires every order to have at least one line. Combined with the delete-blocks-last-line rule (see [[orders-products-delete]]), the merchant must add a replacement before removing the last existing line.

### Adding a duplicate digital product to the same order is blocked

If the merchant tries to add a digital product that is ALREADY a line on the order, the platform rejects with *"Cannot add digital product already in cart"*. Digital products are unique per order — the same digital file cannot be sold twice in one order.

### Adding a digital product to an all-digital order auto-fulfils

When the order has products AND all existing products are digital (no physical lines), adding another digital product auto-creates a new fulfillment for the added line — digital products are fulfilled instantly. For mixed orders (physical + digital), the added digital line is NOT auto-fulfilled — the merchant runs the normal fulfillment flow on [[orders-shipping-waybill]].

### Customer notification fires on ADD only

The customer is emailed (per the order's `notify_customer` setting) only for an added product, never for an edit or removal; for those, use [[orders-notify-customer]].

### History entry — `order_product_added`

Adding a line writes a history entry with action key `order_product_added` (action code 24) on [[orders-history]] — see [[orders-products-side-effects]] for the full action-key map.

### Plan-feature gate — `multi_variants`

When the product has variants and the store is on a plan WITHOUT the `multi_variants` plan-feature, variant pickers are disabled / hidden. (verify)

## Related

- [[orders-products]] — hub.
- [[orders-products-edit]] — re-pricing or re-quantity an existing line.
- [[orders-products-delete]] — removing a line; cannot remove the last one.
- [[orders-products-line-discount]] — applying a manual per-line discount AFTER adding.
- [[orders-products-stock-effects]] — stock decrement timing on add.
- [[orders-products-side-effects]] — recalc cascade + panel reloads after save.
- [[orders-details-products]] — the products table section on order details.
- [[orders-add]] — manual order creation uses the same add flow.
- [[products-products]] — the catalog browsed by the picker.
- [[products-variants-options]] — variant parameters surfaced in the selector.
- [[settings-cart]] — `order_status_for_quantity_decrease` (stock decrement timing).
- [[inventory-decrement-timing]] — when add actually moves stock.

## Open questions

- Confirm `multi_variants` plan-feature gate on variant selectors (verify).
