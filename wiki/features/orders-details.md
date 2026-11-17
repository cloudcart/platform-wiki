---
type: feature
nav_path: "Orders → Order details"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Order details", "Order edit", "Order view", "Детайли на поръчка", "Преглед на поръчка"]
tags: [orders, details, edit, smarty]
plan_gates: ["orders_amount", "orders_revenue", "users_traffic"]
created: 2026-05-21
updated: 2026-11-17
source_count: 23
---

# Order details

## Purpose

The **per-order edit page** — where the merchant does almost everything related to one order: see its summary (products + totals + comments), change its status, edit the customer / addresses, manage payments (mark paid, refund, capture, cancel authorisation), manage shipping (change courier, generate / re-issue waybills, request insurance, print labels), edit products on the order (add lines, change quantities, remove, apply per-line discounts), generate / download / send invoices and credit notes, print the order receipt, archive / unarchive, cancel, and mark as completed.

For draft orders the page also surfaces a guidance alert explaining what's missing (products, payment, shipping) before the order can be "created" (transitioned out of draft).

## Where to find it

From [[orders]] → click any order row → opens `/admin/orders/details/<order_id>`. Route name: `admin.orders.details`.

Also reachable from [[customers-details-orders]] (per-customer order history) by clicking an order in the customer's history.

## Sub-pages (in this cluster)

This page is split into eleven aspect pages. The page itself is a wide layout with a top header, a main column (summary + action rows), and a right sidebar — each aspect documents one slice of that surface.

- [[orders-details-header]] — top header / breadcrumb area: prev-next nav, status pill (and why it can read **Fulfilled**), draft alert, header-toolbar actions (View invoice, **Issue return**, Print, Copy checkout link, 3-dot menu with Cancel / Archive / Mark as completed).
- [[orders-details-products]] — main products table + per-line edits (quantity, override price, per-line discount, line options, remove). Pointer to the dedicated [[orders-products]] page for the full line-edit field catalogue.
- [[orders-details-addresses]] — shipping + billing address sidebar blocks: view, edit, add, swap saved address, office / locker pickup radio modes. Pointer to [[orders-address-edit]].
- [[orders-details-payment]] — Payment action row: provider, change provider, primary buttons + cog dropdown (mark paid, sync, capture / cancel authorisation, refund, manual confirm, lease, View more inline panel). Pointers to [[orders-payment-mark-paid]] / [[orders-payment-refund]] / [[orders-payment-capture]] / [[orders-payment-manual]].
- [[orders-details-shipping]] — Shipping action row: provider swap, **Fulfill products** (waybill), Print label, **Mark as unfulfilled**, EUR-variant waybill, courier-specific app rows. Pointer to [[orders-shipping-waybill]].
- [[orders-details-returns]] — the returns surface on this page: **Issue return**, the **Returns & exchanges** box, per-line return tags, and why a pending return hides the Fulfill-products button. Above it, the **Отказ от договора** box lists the customer's withdrawal requests, also on an unpaid order with no return ([[aftercare-withdrawals-admin]]).
- [[orders-details-history]] — audit-log surface on this page; pointer to the canonical [[orders-history]] page.
- [[orders-details-actions]] — right-rail actions and convenience surfaces: Notify customer toggle, admin Note textarea, Recalculate-lock, Convert-to-EUR, Banned-IP add, ERP / fiscal-printer rows. Pointers to [[orders-notify-customer]] / [[orders-invoice]] / [[orders-credit]] / [[orders-receipt]].
- [[orders-details-known-issues]] — by-design vs bug catalogue: opening the page LOCKS the order, auto-promotion to completed on save, status pill omits five statuses, draft pill only offers Cancelled, waybill EUR hard-error after 2026-01-01, the invoice edit-lock, customer-edit only allowed for some statuses, address-change does NOT propagate to the customer's saved addresses.
- [[orders-details-editability]] — the three edit gates, the early automatic invoice lock, the page's state inputs and the save pipeline.
- [[orders-details-api-plan-gates]] — JSON-API v2 read-mostly access and the three page-level plan gates.

## What the merchant can do here

In one screen: change status, edit customer + addresses, manage payment, manage shipping + waybill, edit line items, add / remove discount, issue a return, generate invoice / credit note / receipt, print order, archive / cancel / mark-completed, write admin note, toggle customer notifications. Each is covered on the aspect page above; the dedicated action pages (linked from each aspect) hold the field-by-field catalogue.

**Cannot** from this page: bulk-edit multiple orders (use [[orders]] list), convert a completed / paid / refunded order back to `pending` (status pill omits the path), delete the order (there is no delete action anywhere — orders are archived, see [[orders-archive]]), edit anything on the order once an **invoice number** has been issued (see below), or send arbitrary email content to the customer (the notify-customer route uses the per-status template — see [[orders-notify-customer]]).
Editing runs through **three separate gates** (line items, customer info, addresses), and with default invoicing the invoice number — which freezes line items — is often issued automatically on `paid`. See [[orders-details-editability]].

## Settings & fields

The page itself does not own settings — it surfaces actions backed by other settings pages:

- [[settings-cart]] — `manual_order_payments`, `order_complete`, Google Maps API key.
- [[settings-general-operational-toggles]] — `lock_orders` + `lock_orders_time` (the moderator lock; **Settings → General**, not Cart).
- [[settings-statuses]] — the order-status taxonomy (custom statuses). Note: statuses carry only a name — there is no per-status customer-notification toggle.
- [[settings-invoicing]] — invoice numbering (auto / manual / external), `print_body`.
- [[settings-hooks]] — `order.updated` / `order.deleted` webhook events fired on save.

Per-aspect editable surfaces live on the linked aspect / detail pages.

## Business rules

The page is heavily state-conditional, and every save runs the order-event chain — detail on [[orders-details-editability]]; by-design catalogue on [[orders-details-known-issues]].

## Programmatic access and plan gates

The order is exposed read-mostly through JSON-API v2 ([[api-orders]]); rich actions are admin-panel-only. The page path carries three plan gates (`orders_amount`, `orders_revenue`, `users_traffic`), of which only two can fire. Detail on [[orders-details-api-plan-gates]].

## Related

- [[orders]] — parent list.
- [[customers-details]] — sidebar "View customer profile" link.
- [[apps-mydata-documents]] — the **myDATA** sidebar card on a Greek store.
- [[customers-details-orders]] — alternate way to reach this page (from the customer's order history).
- [[settings-statuses]] — the order-status taxonomy (custom statuses); no per-status notification config exists.
- [[settings-payment-providers]] — providers selectable on the order.
- [[shipping]] — shipping integrations + waybill behaviour.
- [[settings-invoicing]] — invoice template + numbering for the View Invoice / Credit Note actions.
- [[settings-cart]] — Google Maps API key for the sidebar map; `manual_order_payments` restriction; `order_complete` auto-promotion.
- [[settings-general-operational-toggles]] — `lock_orders` / `lock_orders_time` moderator lock.
- [[orders-details-returns]] — the returns surface on this page.
- [[settings-hooks]] — `order.updated` / `order.deleted` webhook events.
- [[settings-banned-ip]] — auto-cancel mechanism uses this page's status pipeline.
- [[products-products]] — product editor (click product on the order).
- [[marketing-discounts]] — order-level + line-level discounts.
- [[api-orders]] — JSON-API v2 endpoint (read + limited PATCH).
- [[json-api-v2]] — API overview.
- [[order]] — entity page.
- [[orders-returns]] — issue / process a return (full or partial) on this order — restock, refund, credit note.
- [[order-processing-pipeline]] — every history row on this page maps to an event from the pipeline.
- [[order-status-workflow]] — the status taxonomy + allowed transitions behind the status pill.
- [[order-totals-pipeline]] — how the order summary total is composed (subtotal → discounts → VAT → shipping → total).
- [[order-pipeline-recalculation]] — the Recalculate-lock + why totals freeze once payment completes / fulfilment is confirmed.
- [[payment-provider-mechanism]] — the model behind the Payment row (mark paid, capture, refund, sync).
- [[shipping-provider-mechanism]] — the model behind the Shipping row + waybill generation.
- [[multi-currency]] — the Convert-to-EUR action + the EUR-variant waybill.
- [[invoicing-and-accounting]] — the invoice / credit-note / receipt model behind those header actions.
- [[orders-add]] — manual-order-add page; produces the draft state this page edits.
- [[orders-status-change]] — status-pill change flow.
- [[orders-sync-cod]] — COD-sync sub-action.
- [[orders-user-files]] — per-order file attachments.

## Open questions

None.
