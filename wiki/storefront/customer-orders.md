---
type: storefront-page
route_name: site.account.orders / site.account.order
route_path: /account/orders, /account/order-view/{order_id}
themes_using: [all]
tags: [storefront, customer, account, orders, invoices]
created: 2026-06-08
updated: 2026-12-11
source_count: 5
---

# Customer orders & invoices

## Purpose

Shows the signed-in customer their full order history. Each row is a one-line summary; expanding a row (or clicking through) loads the detail view with line items, addresses, totals, payment + shipment status, tracking, digital-file downloads, invoice download/print links, and a "Re-order" button that pushes the past order's variants into the cart.

## URL & route

- List: `site.account.orders` → `GET /account/orders`
- Detail (by id or `increment_hash`): `site.account.order` → `GET /account/order-view/{order_id}`
- Re-order (turns a past order into a cart payload): `site.account.order.reorder` → `GET /account/order-reorder/{increment_hash}`
- Public-by-hash variants (link from emails): `site.account.order.hash` → `GET /account/order/{hash}`, `site.account.order.inh` → `GET /account/order/i/{hash}` — in the same `customer` middleware group but reachable by guests via the middleware allow-list (`site.account.order.hash, site.account.order.reorder, site.account.order.inh, invoice.display.hash, invoice.download.hash`).
- Invoice routes (separate controller, see [[settings-invoicing]]): `invoice.display` (`{order_id}`), `invoice.display.hash` (`{hash}`), `invoice.download` (`{order_id}`), `invoice.download.hash` (`{hash}`).

## How it loads

1. List: paginates the signed-in customer's own orders into the account layout.
2. Detail: resolves an order matching `id == intval(order_id)` OR `increment_hash` on the customer's own orders, then renders the detail partial — reused inside an AJAX panel when expanded inline from the list.
3. Hash-by-link entry points decrypt the hash and render the same detail view — used by the "view your order" links in transactional emails so a guest can land directly on the page.

## What the customer sees

List view (`cc-account-table-orders`), columns: order number, date, total, status and shipment status (both colour-classed), then actions:

- Chevron down / up (`js-load-order`, `js-load-order-remove`) → expand or collapse the detail inline
- Repeat icon (`cc-repurchase`) → Re-order
- Truck icon (only when the order is fulfilled and its fulfilment has a tracking URL) → opens the tracking URL in a new tab. A fulfilment with a tracking number only shows no truck icon; its number still links to 17track in the detail view

If the customer has no orders, an empty-state `_notification` paragraph reads `sf.account.orders.warn.no_orders_made`.

Pagination uses a shared paging partial. There is **no built-in filter by status or date range** — every order belongs to the page-size scroll. (verify whether any theme adds a filter module)

Detail view (`cc-order-details`):

- Meta grid: order id, order date, order status, shipment status (with expedition date when fulfilled), shipping address + delivery date, billing address (falls back to shipping when absent), tracking number + delivery date, payment method(s).
- Address blocks (here and on the thank-you page, [[checkout-complete]]) show the address in the country's postal format: street and number or the courier office, the extra address lines, postcode, city, the region only where that country's postal format uses one (not in Bulgaria's), and the country. Recipient name, company and phone are not repeated there.
- No line says who pays the courier: delivery appears only as the Shipping row of the totals.
- Totals breakdown with `group=shipping` and `group=total` rows specially classed.
- Invoice actions (when invoicing is on): "Download invoice" + "Print invoice" via `invoice.download.hash` / `invoice.display.hash`, so they survive being shared.
- Proforma actions (bank transfer order, not invoiced yet, proformas on): "Download proforma invoice" + "Print proforma invoice" (*Изтегли / Принтирай проформа фактура*) via `proforma.download.hash` / `proforma.display.hash` — see [[proforma-invoice]].
- Per-line card: image, name, SKU, barcode, parameters, options (a file option links to the upload), quantity × price, weight, the product's attached files (`site.download.public` if published, else `site.download.private.hash` with the order hash), per-line discount / code / modifier rows.
- For membership / digital-page products ([[apps-membership]]): if the order is `paid` or `completed`, lists "access to" links to the private pages with expiry; otherwise prompts for payment.
- "Re-order" button at the bottom (`_button add-cart-product`), wired to the same `addToCart` JS. Hidden and refused for [[wallet-gift-instrument-checkout|top-up and gift card orders]].

## Storefront behaviour

- Re-order: finds the order from its link. It keeps only order products with a `variant_id` (skips bundle parents / freebies / line-only items) and merges them into the cart by `variant_id`: if the variant is already there, quantity is summed; otherwise added. Only variant and quantity come back: product option values and a subscription choice of the old line are not carried, so the shopper picks them again. On success the JS triggers `cc.ajax.reload` on `._cart-compact` so the header drawer reflects the new contents, then ends the spinner. Toastr error if the response carries `status` + `msg`.
- On a headless storefront, Buy again is `cartAddFromOrder`, which also brings a bundle back whole. See [[headless-account-pages]].
- Status display: the storefront only mirrors the order; returns recorded on it are listed under My account → Returns ([[customer-account]]). Status changes made in the admin appear on the customer's next reload.
- Tracking: the tracking number links to the fulfilment's tracking URL; without one, to the 17track universal tracker (a fixed address, not configurable).

## JavaScript behaviour

- Inline `<script>` block in the list template:
  - `addToCart(increment_hash)`: the re-order call described under Storefront behaviour (GET `site.account.order.reorder`).

## Customisations available to the merchant

- Invoicing is gated by the invoicing module configuration; without it, the "Download / Print invoice" actions disappear.
- Tracking links render only if the order's fulfilment carries a tracking URL (preferred) or number (17track fallback). A waybill made by a courier app stores both: DPD Bulgaria (Speedy), for example, stores the store's own `/tracking/{waybill}` page or DPD's site, per the app's tracking setting ([[apps-dpdbulgaria-speedy-shipments-tracking]]).
- Status colour-classes (`status-success`, `status-warning`, etc.) are themable via CSS.
- Translations through `sf.account.orders.*`, `sf.account.order.details.*`, `sf.global.*`.

## Theme variations

- All standard themes inherit the shared orders-list + order-detail templates, except the redesigned account on Motivation (`knowledge-freedom`): a table with data labels, on phones order cards with pictures (*More products:* / *Още продукти:*), a short summary in an opened row, and an order page grouped into **Payment**, **Delivery**, **Invoice** / **Плащане**, **Доставка**, **Фактура**.
- Themes restyle the order table via the `cc-account-table-orders` / `cc-order-details-*` class families.

## Known issues / by-design vs bug

- **By design**: re-order skips items without a `variant_id` (most simple products have one; bundle children / freebies do not). Customers occasionally complain that "one item is missing" — usually a bundle.
- **By design**: variants that are now archived / out-of-stock are still added to the cart; downstream cart validation handles availability messaging.
- **By design**: no filter / search inside the orders list — pagination only.
- **By design**: no **Cancel order** action for the customer, paid or unpaid. Leaving an online payment page by its cancel link cancels a still-open payment, and with it the order ([[payment-status-vs-order-status]]); an unpaid cash-on-delivery or bank-transfer order is cancelled by the merchant ([[order-status-action-gates]]). Returns: with [[apps-aftercare]] the customer files a withdrawal ([[storefront-withdrawal]]). The `/withdrawal` form takes any order whose number and e-mail match, whatever its status; the Pro countdown and shortcut on the account's order page show only for an order that can take a return (invoiced, paid, completed, shipped or digital) and still has lines to withdraw ([[aftercare-scenarios]]).

## Related

- [[storefront-architecture]]
- [[storefront-known-issues]]
- [[customer-account]]
- [[customer-addresses]]
- [[checkout]]
- [[settings-invoicing]]
- [[orders]]
- [[order-processing-pipeline]]
- **shipping-providers**
- [[apps-membership]]
- [[customers]]

## Open questions

- None at present.
