---
type: feature
nav_path: "Orders"
route_name: admin.orders
route_path: /admin/orders/list
aliases: ["Orders", "Order list", "Order management", "Поръчки", "Списък с поръчки"]
tags: [orders, list, core, smarty, hub]
plan_gates: ["orders_amount", "orders_revenue", "users_traffic", "abandoned_orders_info", "new_orders"]
created: 2026-05-21
updated: 2026-11-17
source_count: 13
---

# Orders

## Purpose

The **central order management** screen — the merchant's primary working surface for every order placed on the store. Lists every order with status, total, customer / shipping address, courier, payment status, and quick-access actions. The page lets the merchant search free-text, filter aggressively (22+ filter types — see [[orders-list-filters]]), bulk-archive / unarchive / mark-complete (see [[orders-list-bulk-actions]]), add a new manual order, and export the list (see [[orders-list-export]]). It is the canonical merchant order workflow; the modern Vue admin surfaces only ancillary order views (e.g. the customer-scoped order history in [[customers-details-orders]]).

When the store has **no orders at all**, the page replaces the whole filter bar + table + export button with an empty state reading *"You have not received any orders yet"* / *"Your store's orders will show up here"*, plus *"Having trouble with orders? Follow the link below."* and an **Orders help** link to the support site. This is an unfiltered check — a store that has orders but none matching the current filter sees an empty **table**, not this screen.

## Where to find it

Sidebar → **Orders**. Breadcrumb reads "Orders". Route `/admin/orders` (or `/admin/orders/list`), route name `admin.orders`.

## Sub-pages (in this cluster)

The Orders list is split into ten aspect pages. Each covers one well-scoped slice; drill into the aspect matching the question rather than reading every page.

- [[orders-list-columns]] — the 8 (+1 conditional) list columns, which five are sortable, the comment icon, and the header actions (**+ Add order**, **Export**, **Enable Bulk print**).
- [[orders-list-filters]] — the free-text search box, the 22+ filter types, saved filter presets, session persistence, the numeric operator encoding, and the two filter combinations that silently return the wrong rows.
- [[orders-list-bulk-actions]] — bulk Archive / Unarchive / Mark as completed: the exact confirmation strings, customer-notification side-effect, the archive status gate, and why a mixed selection aborts the whole batch (and why a bulk status change can report success while changing nothing).
- [[orders-list-status-taxonomy]] — the 11 hard-coded canonical statuses (positive flow + `NEGATIVE_STATUS` array), the bulk-status dropdown restriction (5 statuses removed), and how custom statuses from [[settings-statuses]] layer as sub-labels.
- [[orders-list-default-visibility]] — the silent default exclusion (cancelled / voided / archived hidden until ANY filter is applied), the default sort by order ID descending, and the implication for "count of orders" tickets.
- [[orders-list-export]] — the 2FA-gated export, its two outcomes (inline download vs queued + emailed), what it contains, and why it does NOT hide the same rows the list hides.
- [[orders-list-locking]] — the **Lock orders** moderator-collision protection (7-minute window, owner bypass), the auto-promotion to `completed` on save side-effect, and the "any save fires the full pipeline" caveat.
- [[orders-list-search]] — the free-text search box (what each input matches) and saved filter presets.
- [[orders-list-archive-permissions]] — the list as the daily working surface, archive as the only (status-gated) cleanup, the older UI, the orders permission.
- [[orders-list-api-plan-gates]] — JSON-API v2 access (no create / delete) and the five plan gates, including what `orders_amount` really counts.

## What the merchant can do here

In one screen: scan all orders, search free-text, filter aggressively, save a filter set for reuse, sort by five columns, open one order ([[orders-details]]), add a manual order ([[orders-add]]), bulk-archive / bulk-unarchive / bulk-mark-completed, and export the list. Detail pages handle per-order editing (status, customer, addresses, payment, shipping, products, invoice, refund, returns) — none of those are reachable inline from the list.

Printing order slips, generating waybills and printing waybill labels for **many orders at once** is not done from this list. It needs the **Bulk print** app, whose **Enable Bulk print** button on this list opens a separate screen for it ([[apps-bulk-print]]).

**Cannot** from this list:
- **Delete orders — in bulk or one at a time.** There is no order-delete action anywhere in the admin panel, and none on the order detail page either; the JSON-API v2 orders resource excludes DELETE as well. Orders are **archived** ([[orders-archive]]).
- Edit individual order fields inline. All editing happens in the order's detail page.
- Switch to card / Kanban / calendar view. The list is table-only.

### Free-text search

A single keyword box above the filter bar matches order / invoice / receipt numbers, SKUs, barcodes, phones, customer names and emails, product names and waybill numbers — the fastest way to find one order. Using it reveals archived / cancelled / voided orders too. Detail: [[orders-list-search]].

## Settings & fields

Sortable columns: **Order** (`number`), **Date** (`date_added`), **Fulfillment**, **Receiving**, **Total** (`price_total`) — plus **Shipping date** when the Shipping Hours app is installed. Address, Status and Comment are display-only. See [[orders-list-columns]].

Bulk action routes: Archive / Unarchive use `admin.orders.archive-bulk` (action `yes` / `no`); Mark as completed uses `admin.orders.bulk-status` (status `completed`). See [[orders-list-bulk-actions]].

Per-aspect configuration (column toggles, available filters, alert thresholds) lives on the linked aspect pages above.

## Business rules

- **Archive is the only cleanup path** — there is no delete, and archiving accepts only `completed` / `cancelled` orders (drafts excepted); one ineligible order aborts a bulk archive. Permissions, moderator restrictions and the older-UI note are on [[orders-list-archive-permissions]].
- API access and the plan gates (`orders_amount` is cumulative turnover, not an order count) are on [[orders-list-api-plan-gates]].

## Related

- [[orders-subscriptions]] — recurring / subscription orders (separate listing).
- [[orders-abandoned]] — abandoned-orders companion list.
- [[orders-details]] — per-order detail / edit page.
- [[orders-add]] — manual-order add flow (the side-panel from the header).
- [[orders-export]] — legacy export entry point (also reached from this list).
- [[orders-archive]] — archive toggle flow.
- [[customers-details-orders]] — per-customer-scoped order view (in modern Vue).
- [[settings-statuses]] — order / payment / shipping / fulfillment status taxonomies.
- [[settings-banned-ip]] — order-rejection blacklist.
- [[settings-payment-providers]] — payment providers used in the filter.
- [[shipping]] — shipping integrations used in the filter.
- [[settings-invoicing]] — invoice template + numbering for the invoice / credit-note flows.
- [[apps-bulk-print]] — the Bulk print app: order slips, waybills and labels for many orders at once (`/admin/orders/bulk-print`).
- [[virtual-wallet-transactions]] — **Virtual Wallet transactions**: the store-credit list under this sidebar area, with approvals. Hub: [[virtual-wallet]].
- [[orders-returns]] — the order-return process (full / partial, restock, refund, credit note) issued from an order.
- [[apps-aftercare]] — the EU "Withdraw from contract" (right-of-withdrawal) app; its withdrawal-requests inbox lives under Orders (`/admin/orders/aftercare`).
- [[marketing-discounts]] — discount codes used in the filter.
- [[settings-hooks]] — `order.created` / `order.updated` / `order.deleted` webhook events.
- [[api-orders]] — JSON-API v2 endpoint.
- [[json-api-v2]] — API overview + auth + rate limit.
- [[order]] — entity page.
- [[order-processing-pipeline]] — end-to-end side-effects fired across the order lifecycle (placement, status change, fulfillment, edits, refunds).
- [[order-status-workflow]] — the 11 canonical statuses, allowed transitions, custom statuses, and the auto-promotion rules behind the status pill.
- [[order-totals-pipeline]] — how the order Total is composed (subtotal → discounts → VAT → shipping → VAT-on-shipping → total).
- [[cart-vs-order-lifecycle]] — entity-level difference between a cart and the order it becomes.
- [[fulfillment-and-warehouse]] — the fulfillment status used in the list filters + the native fulfillment lifecycle.

## Open questions

None.
