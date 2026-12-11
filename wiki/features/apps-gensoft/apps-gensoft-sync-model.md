---
type: feature
nav_path: "Apps → Gensoft → Sync model"
route_name: apps.gensoft.overview
route_path: /admin/apps/gensoft
aliases: ["Gensoft sync model", "Gensoft incremental import", "Gensoft last_import", "Gensoft sync frequency", "Gensoft order export", "Gensoft increment decrement", "Gensoft SOAP"]
tags: [apps, erp, gensoft, sync, soap, orders]
plan_gates: []
created: 2026-06-25
updated: 2026-12-11
source_count: 3
---

> Part of [[apps-gensoft]]. See the hub for the other aspects (settings, product matching, reset import, diagnostics).

# Gensoft — sync model

## Purpose

How Gensoft actually syncs: the SOAP pull, the **date-based incremental import**, the sweep frequencies, and how orders are pushed back (including the increment/decrement stock dance that follows the order lifecycle).

## Where to find it

No dedicated screen — this is the behaviour behind the **Status** tab (Start / Stop) and the **Orders** tab. The direction is set by **Action** on [[apps-gensoft-settings]].

## What the merchant can do here

Start / stop the sync, choose `Action` (import vs send-orders-only), and watch order pushes in the Orders tab.

## Settings & fields

No fields of its own — the levers (`Action`, `all_products`, `ten_minute_update`, send-all-products) are on [[apps-gensoft-settings]].

## Business rules

### CloudCart pulls Gensoft over SOAP

Unlike the XML-push ERPs, CloudCart **calls Gensoft's SOAP web service** to fetch articles, categories, prices and stock, and to push orders. The connection target is the `wsdl_url` ([[apps-gensoft-settings]]).

### Date-based incremental import (the `last_import` watermark)

The catalogue import is **incremental**: it asks Gensoft for articles **changed since the last import** (a stored `last_import` watermark; the paid fast sweep keeps its own `last_import_fast`). After a successful run the watermark advances, so each run only carries the delta. Which articles count as changed since that time is decided by Gensoft; a stock change reaches the store with the first run after Gensoft reports the article as changed. A first run (no watermark) pulls from the beginning. Clearing the watermark forces a full re-fetch — that is exactly what [[apps-gensoft-reset-import|Reset import]] does.

### Where the store quantity comes from

A variant's quantity is the **sum of its quantities across all Gensoft warehouses**; a negative sum is stored as 0. A product without batches takes the article's own warehouse sum. An article whose warehouse figure is 0 therefore imports quantity 0.

With the [[apps-stores]] app installed, each Gensoft warehouse is also written as a store of that app (created by name when missing) with its own quantity, so the per-store stock follows Gensoft's warehouses.

Which runs write the quantity: with **Import products and update**, every article in the run gets its price, quantity and weight from Gensoft; with **Update variant**, only if **Quantity** is ticked under **Fields to be updated on change in the ERP** ([[apps-gensoft-settings]]). A quantity edited by hand in the admin stays until Gensoft next reports that article as changed (or a [[apps-gensoft-reset-import|reset]] re-fetches everything); that run overwrites it.

### Sync frequency

- **Products** (`gensoft_products`) + **categories** (`gensoft_categories`) — every **4 hours**.
- **Fast sweep** (`gensoft_products_paid`) — every **10 minutes**, when **Update in 10 minutes** is on. It takes the place of the 4-hour product run (not in addition) and needs the plan feature `gensoft_update`.
- **Order resend** (`gensoft_resend_orders`) — every **6 hours**, resubmits orders that failed to push.

### Action mode

- **Import products and update** — create new products and update matched ones (+ order push).
- **Update variant** — update matched variants only, create nothing (+ order push).
- **Send orders only** — push orders, do **not** import the catalogue.

### Order export follows the order lifecycle (increment / decrement)

The order-event listener sends **decrement** instructions when the order is `pending`, `paid`, or `completed` (reduce Gensoft stock for items now sold), and **increment** for other statuses (e.g. `cancelled`, `refunded` — return stock). This is unusual among CloudCart ERPs (most push only final-state orders), so Gensoft stock tracks CloudCart's lifecycle closely. These statuses are fixed: the store's own **I want to decrease product quantity when the status is** setting (`order_status_for_quantity_decrease`, [[settings-cart-limits-and-decrement]]) governs only the store quantity, not what is sent to Gensoft. The reduced Gensoft stock comes back to the store through the import, once Gensoft reports the article as changed. **Send all products** (on [[apps-gensoft-settings]]) decides whether every order line is sent or only Gensoft-imported ones. An order can also be **cancelled** in Gensoft from CloudCart (failure: *"Could not cancel order [order] in Gensoft."*).

### Double-decrement guard

A `gensoft_order_created_request_send` meta key marks that a decrement was already sent for an order; if set, a further decrement event is skipped — preventing double-decrement as an order moves through multiple "sold" statuses.

### Mid-flight line-item edits also sync

On `OrderProductAdd` / `OrderProductEdit` / `OrderProductRemove`, the listener queues a product-change job, keeping Gensoft's view of the order's lines in sync with edits made in CloudCart after the initial push — another behaviour most ERPs skip.

### Plan-gated faster queue

When the plan has `gensoft_update` enabled, all Gensoft order jobs route to the faster `system8` queue; otherwise the default queue — prioritising order sync for higher tiers.

### Order-history + logging

Successful syncs log `send_erp_success` in [[orders-history]]; failures log `send_erp_error` with the upstream message. Every status change also writes an internal debug log (visible to CC support, not the merchant).

## Related

- [[apps-gensoft]] — hub.
- [[apps-gensoft-settings]] — `Action`, `all_products`, `ten_minute_update`, send-all-products.
- [[apps-gensoft-reset-import]] — clears the `last_import` watermark to force a full re-fetch.
- [[apps-gensoft-product-matching]] — order push needs each line's Gensoft id from the mapping.
- [[orders-history]] — the `send_erp_success` / `send_erp_error` events.

## Open questions

(none)
