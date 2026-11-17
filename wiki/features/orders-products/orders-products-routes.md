---
type: feature
nav_path: "Orders → Order details → Products (CRUD) → Sub-routes"
route_name: admin.orders.products.list
route_path: /admin/orders/action/products/:order_id
aliases: ["Order products routes", "Order line item routes", "Order products sub-routes", "Add product to order route", "Per-line discount route"]
tags: [orders, products, line-items, crud, smarty, routes]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 11
---

> Part of [[orders-products]].

# Order products — sub-routes

## Purpose

The route map behind the order-products actions: which sub-route opens the picker, each modal, saves a line, removes a line or a discount, and shows the fulfilment popover. Use it to tell which action a merchant was in when a ticket names a URL.

## Where to find it

From [[orders-details]] → **Products table** in the order summary section. Per-row actions appear via the cog icon on each line (visible only on editable lines); the global Add action sits as a `+ Add product` button (or empty-state CTA) below the table. The full table layout + cog menu is documented on [[orders-details-products]].

## What the merchant can do here

### Sub-routes (`/admin/orders/action/products/{order_id}/`)

| Route name | Method | Purpose |
|---|---|---|
| `admin.orders.products.list` | GET | Open the product picker. |
| `admin.orders.products.add` | GET | Open the Add modal for a specific product. |
| `admin.orders.products.store` | POST | Save the new line. |
| `admin.orders.products.edit` | GET | Open the Edit modal. |
| `admin.orders.products.update` | POST | Save line changes. |
| `admin.orders.products.delete` | GET | Remove a line. |
| `admin.orders.products.add-discount` | GET | Open the per-line discount modal. |
| `admin.orders.products.store-discount` | POST | Save the per-line discount. |
| `admin.orders.products.delete-discount` | GET | Remove a per-line discount (specific or all). |
| `admin.orders.products.select-delete-discount` | GET | Pick which line discount to remove (when multiple). |
| `admin.orders.products.delete-modifications` | GET | Remove a line modification. |
| `admin.orders.products.fulfillment-popover` | GET | Show the per-line fulfillment popover. |

Each action is documented on its aspect page: Add ([[orders-products-add]]), Edit ([[orders-products-edit]]), Remove ([[orders-products-delete]]), per-line discount ([[orders-products-line-discount]]), fulfilment popover ([[orders-products-fulfillment-popover]]).

## Settings & fields

No settings — the routes are fixed. Field catalogues live on the aspect pages above.

## Business rules

- **Fulfilled lines lock changes** — void the waybill via [[orders-shipping-waybill]] first.
- **Per-line discounts are SEPARATE from order-level** — order-level discount flow is [[orders-discount-add]].
- Line-item changes are admin-panel-only: order line items are the **read-only** [[api-order-products]] resource on JSON-API v2 — see [[orders-products-side-effects]].

## Related

- [[orders-products]] — hub.
- [[orders-details-products]] — products table SECTION on the details page (cog menu lives there).
- [[orders-products-add]] — Add flow.
- [[orders-products-edit]] — Edit modal.
- [[orders-products-delete]] — Remove flow.
- [[orders-products-line-discount]] — per-line discount modal and picker.
- [[orders-products-fulfillment-popover]] — per-line fulfilment popover.
- [[api-order-products]] — read-only JSON-API v2 resource.
- [[orders-products-side-effects]] — the recalculation cascade, panel reloads and history action keys behind every save.

## Open questions

None.
