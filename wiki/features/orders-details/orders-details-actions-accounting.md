---
type: feature
nav_path: "Orders → Details → Right-rail actions → Convert to EUR, invoice & ERP rows"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Convert to EUR", "Convert prices to EUR", "Manual invoice number", "ERP rows", "Fiscal printer rows", "SmartBill", "FGO", "Profisc", "IMOS-3D Download XML"]
tags: [orders, order-details, sidebar, eur-conversion, invoice, erp]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 5
---

> Part of [[orders-details]]. Aspect of [[orders-details-actions]] (the right-rail actions).

# Order details — Convert to EUR, invoice / receipt actions & ERP rows

## Purpose

The accounting-side actions around the order-details sidebar: the one-way **Convert prices to EUR** button for BGN orders, where the invoice / receipt / credit-note actions now live, the manual-invoice-number modal, and the conditional ERP / fiscal-printer rows (SmartBill, FGO, Profisc, IMOS-3D).

## Where to find it

Sidebar: right column of `/admin/orders/details/<order_id>` — **Convert prices to EUR** appears after the info cards when applicable. The invoice / receipt actions sit in the header toolbar and the product-table action rows; ERP rows appear when those apps are installed and active.

## What the merchant can do here

### Convert-to-EUR button (Bulgarian transition)

Visible only when the site currency is `EUR` but the order's currency is `BGN`. It is **not** a display toggle: on confirm, the order's stored amounts — products, subtotals, discounts, option prices, totals, taxes, shipping and payments — are all divided by the fixed rate and written back, and the order's currency becomes `EUR`. The summary reloads and the button disappears. **The action cannot be undone from the admin.**

The confirmation dialog says exactly that ("This action cannot be undone"), and names the invoice number when the order has one — but naming it is not permission: **an order that already has an invoice number is rejected outright** with *"Cannot convert order with existing invoice number"*, and nothing is changed. So the conversion must happen **before** the invoice is issued; an invoiced BGN order stays in BGN permanently. An order whose currency is not BGN is likewise rejected.

The same conversion is needed before generating a waybill for a BGN order after 2026-01-01 — see [[orders-details-shipping-fulfill]]. The two rules together mean that a BGN order which already has an invoice number cannot get a courier waybill from the order page: the conversion is refused because of the invoice, and **Fulfill products** with a courier integration ends in *"Orders in BGN cannot be shipped after 01.01.2026. Please convert the order to EUR."* The manual fulfil form of a shipping method without a courier integration is not blocked. Every converted value is recorded in the order's history ([[orders-details-history]]).

### Invoice / Receipt / Credit-note actions (back-references)

From the **header toolbar** (Print order PDF, **Issue return** — see [[orders-details-header]]) and the action rows below Payment and Shipping: **Create Invoice** (row **Invoicing**) ([[orders-invoice]]), **Generate receipt** ([[orders-receipt]]). The credit note is no longer a toolbar action — it is issued from a return in the **Returns & exchanges** box ([[orders-details-returns]] → [[orders-credit]]).

### Manual-invoice-number modal

Triggered by the **Create invoice** action row when the invoicing app uses "manual numbering" (`generate_order_type == 'manual'`). A small modal asks for the **Invoice number** (`invoice_number`, empty by default), then saves via `admin.orders.generate.invoice`. In **auto-numbered** mode no modal opens — the next number is reserved automatically. In **external-API** mode the button saves directly and calls the external service.

### ERP / fiscal-printer per-app rows (conditional)

When these apps are installed and active, extra action rows appear:

| App | Row | Action |
|---|---|---|
| **SmartBill** | "SmartBill <document type>: <number>" | **Create manual document** (no document yet) OR **Cancel document** (one exists). |
| **FGO** | "FGO <document type>: <number>" | **Create manual document** / **Cancel document**. |
| **Profisc** | "Profisc" | **Create manual document**. Only for `completed` / `paid` orders with no existing Profisc invoice ID. |
| **IMOS-3D** | Toolbar — **Download XML** | Only when a product on the order has `imos3d` metadata. |

## Settings & fields

- [[settings-invoicing]] — invoice numbering mode (auto / manual / external), driving the manual-number modal.

## Business rules

### Convert-to-EUR is one-way

There is no "Convert back to BGN" path; the conversion cannot be undone.

## Related

- [[orders-details]] — hub.
- [[orders-details-actions]] — the other right-rail actions.
- [[orders-details-shipping]] — the EUR conversion needed before a BGN waybill after 2026-01-01.
- [[orders-details-history]] — converted values recorded in history.
- [[orders-details-header]] — header toolbar (Print, Issue return).
- [[orders-invoice]] — invoice creation flow.
- [[orders-receipt]] — receipt + Print order flow.
- [[orders-credit]] — credit-note flow.
- [[orders-details-returns]] — the Returns box, which now issues credit notes.
- [[settings-invoicing]] — invoice numbering mode.

## Open questions

None.
