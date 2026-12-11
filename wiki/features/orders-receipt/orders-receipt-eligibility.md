---
type: feature
nav_path: "Orders → Order details → Receipt → Eligibility"
route_name: admin.orders.receipt
route_path: /admin/orders/receipt/:order_id
aliases: ["Receipt eligibility", "isReadyForReceipt", "When is a receipt generated", "Receipt 404", "Receipt requires N18 Audit", "Receipt only for paid orders"]
tags: [orders, receipt, eligibility, invoicing, n18-audit]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---
> Part of [[orders-receipt]]. See the hub for the other aspects (surfaces, numbering, rendering).

# Receipt — eligibility (per order)

## Purpose

Explains **the gates that decide whether a receipt exists for a given order** — the conditions an order must satisfy before the platform auto-assigns a receipt number and the link appears. This is the aspect to read for any *"why is there no receipt for this order / why does the receipt link return 404"* ticket.

## Where to find it

There is no merchant-facing settings screen for receipt eligibility — the number is driven by the N18 Audit app being installed ([[apps-n18-audit]]) and the order's status / fulfilment / content; opening the PDF goes through the active invoicing provider ([[settings-invoicing]]).

## What the merchant can do here

Indirectly, the merchant influences eligibility by:

- Installing the **N18 Audit** app ([[apps-n18-audit]]) — without it, no receipts are ever generated.
- Moving the order into a payable / fulfilled state (mark paid, fulfil, or sell digital products), which is what makes `isReadyForReceipt` return true.

## Settings & fields

No dedicated fields. Eligibility is computed, not configured. The relevant inputs are the order's `status`, its `status_fulfillment`, and whether it contains digital products — all visible on [[orders-details]].

## Business rules

### Receipt requires the N18 Audit app installed

Receipt generation is gated by the N18 Audit app being installed. Without this app the receipt action is unavailable and the route returns 404. Receipts are primarily for Bulgarian accounting compliance (the Наредба № Н-18 audit format); merchants in other countries typically rely on the invoice flow instead. See [[apps-n18-audit]].

### Receipt only for paid / completed / fulfilled / digital-only orders

The receipt is generated only when the order is in one of: `status_fulfillment = fulfilled` OR `status IN (paid, completed)` OR the order contains digital products. So the merchant CANNOT obtain a receipt for an unpaid order — the platform refuses until the order reaches a payable state.

### Same order-state test as the invoice, fewer gates

The receipt uses the invoice's order-state test (paid / completed, fulfilled, or digital content; a wallet top-up or gift-card purchase never qualifies). The invoice's other gates do **not** apply to the receipt number: it does not need the **Activate invoicing** switch, it does not need a billing address when `billing_invoicing` is on, and it does not wait for `invoice_generate` = automatic. With the N18 Audit app installed, the number is assigned automatically when a payment is confirmed, the status changes or the order is fulfilled — so an order can have a receipt number and no invoice number ([[orders-invoice-single-eligibility]]).

### Provider-gated visibility → 404

Opening the receipt goes through the active Invoicing provider; if it cannot produce a receipt for this order, the route returns HTTP 404 (no document available). So whether the PDF opens depends on:

- Whether the merchant has an active invoicing provider.
- Whether that provider supports receipts (some external apps do not).
- Whether the order is in a state that warrants a receipt (typically paid / completed / fulfilled / digital-only).

### Receipt is gated only on app + state, not on a plan feature

Unlike the invoice surface (gated by the `invoices` plan feature — see [[orders-invoice]]), the receipt has no plan-feature gate of its own. Its availability is governed by the N18 Audit app installation and the order-state eligibility above.

## Related

- [[orders-receipt]] — hub.
- [[apps-n18-audit]] — the app whose installation is the hard gate for receipts.
- [[settings-invoicing]] — the active provider that must support receipts.
- [[orders-invoice]] — the invoice flow whose `isReadyForInvoice` predicate the receipt reuses.
- [[order-status-workflow]] — the statuses (`paid`, `completed`) and fulfilment state that satisfy eligibility.
- [[order]] — entity carrying `status`, `status_fulfillment`.

## Open questions

None.
