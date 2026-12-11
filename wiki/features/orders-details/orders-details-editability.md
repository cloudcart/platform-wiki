---
type: feature
nav_path: "Orders → Order details → What is editable"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Order editability", "Why can't I edit this order", "Order edit gates", "Invoice lock on order", "Order save pipeline", "Редакция на поръчка"]
tags: [orders, details, edit, invoice-lock, state-gates]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 23
---

> Part of [[orders-details]].

# Order details — what is editable and what a save does

## Purpose

Which parts of an order can still be changed, and why: the three separate gates for line items, customer info and addresses, the invoice number that often locks the order earlier than merchants expect, the order states the page reacts to, and the order-event chain every save runs.

## Where to find it

From [[orders]] → click any order row → opens `/admin/orders/details/<order_id>`. Route name: `admin.orders.details`.

## What the merchant can do here

### What is editable — three separate gates

The page does **not** have one "is this order editable" rule. Three different surfaces use three different gates, which is why a merchant can often still change the shipping address on an order whose line items are already frozen:

| Surface | Blocked when |
|---|---|
| **Line items** (add product, per-row cog, quantity / price / line discount) | an **invoice number** exists — checked first, regardless of status; otherwise unless the status is `pending` / `paid` / `authorized` AND the order is not fulfilled. See [[orders-details-products]]. |
| **Customer info** (name / email on the order) | status is anything other than `pending`, `paid` or `disputed` — note `authorized` is NOT allowed — or the order is archived. **No invoice check.** See [[orders-details-actions]]. |
| **Addresses** | **Billing**: an invoice number exists, OR status is `completed`, OR the order is fulfilled. **Shipping**: only status `completed` or fulfilled — **an invoice does NOT block the shipping address**. See [[orders-details-addresses]]. |

### The invoice lock arrives earlier than merchants expect

With **default** invoicing settings the platform issues the invoice number **by itself** as soon as the order becomes `paid` or `completed`, as soon as it is fulfilled, or immediately for a fully-digital order. Nothing is clicked. An order buying a wallet top-up or a gift card never gets an invoice ([[virtual-wallet-vat-documents]]). So a `paid` order — nominally an "editable" status — is in practice **already invoiced and already locked**. Un-fulfilling does not re-open it; corrections go through a return / credit note ([[orders-details-returns]]) or a new order. Full detail and the setting that changes it: [[orders-details-known-issues]].

## Settings & fields

- [[settings-invoicing]] — invoice numbering (auto / manual / external), `print_body`.
- [[settings-hooks]] — the `order.updated` webhook fired on save.

## Business rules

The page is heavily **state-conditional** — buttons and rows appear / disappear based on `order.status`, `status_fulfillment`, `is_draft`, `is_confirmed`, payment-provider type, stock-sufficiency (`quantity_enough`), installed apps, and invoicing-numbering mode. See [[orders-details-known-issues]] for the full catalogue of state gates.

A gift card line shows status badges per card ([[apps-gift-card-cards]]); a wallet payment moves the emphasis to **Amount due** ([[virtual-wallet-checkout]]). When the order total changes after the payment was completed, the payment keeps the amount actually paid ([[orders-details-payment]]).

Every save — even editing just the admin note — runs the platform's order-event chain: stock recompute on canonical-status transitions, invoice / receipt number generation if configured, customer income totals recompute (async), discount usage counters increment, payment-authorisation auto-cancel on transition to a negative status, `order.updated` webhook (see [[settings-hooks]]), audit log row (see [[orders-history]]). Full pipeline on [[order-processing-pipeline]].

## Related

- [[orders-details]] — hub.
- [[orders-details-products]] — the line-item gate.
- [[orders-details-actions]] — the customer-info gate.
- [[orders-details-addresses]] — the address gates.
- [[orders-details-known-issues]] — the full catalogue of state gates and the invoice lock.
- [[orders-details-returns]] — corrections on an invoiced order.
- [[order-processing-pipeline]] — the save pipeline.
- [[order-pipeline-recalculation]] — why totals freeze once payment completes.

## Open questions

None.
