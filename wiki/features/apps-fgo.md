---
type: feature
nav_path: "Apps → FGO"
route_name: apps.fgo.overview
route_path: /admin/apps/fgo
aliases: ["FGO", "FGO invoicing", "FGO accounting", "enable disable button", "app active toggle"]
tags: [apps, erp, invoicing, romania, accounting]
plan_gates: []
created: 2026-05-22
updated: 2026-12-11
source_count: 3
---
# FGO (Romanian invoicing)

## Purpose

**FGO** integration — FGO is a Romanian online invoicing service (`api.fgo.ro`). The app sends an order to FGO, which issues **its own document** with its own series and number; the link is kept on the order. It does **not** change the store's invoicing provider or switch off the platform's own invoices (unlike [[apps-szamlazz]]).

Handles document generation, cancellation and the PDF link.

> **Has an on/off control.** The app screen carries an **Enable / Disable** button, so the merchant can switch it off without uninstalling it. A disabled app stops working while keeping its settings — so *"the app is disabled"* IS a valid explanation to check here.

## Where to find it

Sidebar → Apps → install → **FGO**.

## What the merchant can do here

- See app status + configuration health.
- Configure FGO API credentials in Settings ([[apps-fgo-settings]]).
- Generate documents per order through orders-details / orders-invoice flow.

### What the merchant CANNOT do here
- Use FGO without a paid FGO subscription.

## Settings & fields

Connection, document and automation fields are on [[apps-fgo-settings]]. FGO identifies a document by **series + number**, unlike Szamlazz's single number.

## Business rules

### Compliance is FGO's

Numbering, retention and reporting of the documents FGO issues follow FGO's own rules, not CloudCart's.

### Series structure

An FGO document has both a `series` (prefix identifier, e.g., "A") and a `number` (sequential within the series). The merchant typically uses one series for normal invoices and another for credit notes.

### the configured check gate

Before issuing documents, the platform calls the configured check to verify credentials. If not, document generation is blocked.

### Side effects

Activation does not touch `invoicing_provider`: FGO never becomes the store's invoicing provider, and CloudCart's own invoices keep being issued. Document generation stores FGO's number, series, type and link on the order.

### What the FGO document carries

- One line per invoice row of the order, with its price including VAT, quantity, SKU and the **VAT rate of that row** as recorded on the order (the same rates as CloudCart's own invoice, so a category's own rate, for example 9 % on books, travels per line). FGO prints its document from these values.
- Discount and other before-tax totals as separate lines at 0 % VAT.
- The store's currency, the series and document type from Settings, and the buyer from the billing address (or the shipping address when there is none), always sent as a private person.

### Permission

Standard apps permission scope.

## Related

- [[apps]] — App Store.
- [[apps-fgo-settings]] — settings sub-page.
- [[apps-szamlazz]] — Hungarian counterpart.
- [[apps-smart-bill]] — Romanian counterpart.
- [[apps-flix-facts]] — additional markets.
- [[settings-invoicing]] — invoicing provider configuration.
- [[orders-invoice]] — invoice flow.
- [[orders-credit]] — credit note flow.

## How it works (verified against backend)

### Required settings (5 fields)

ALL five must be non-empty for the integration to fire:
- `password` — FGO API password.
- `merchant_name` — merchant identifier on FGO.
- `unique_code` — FGO unique code.
- `platform_url` — FGO platform URL (e.g., specific FGO instance).
- `environment` — likely production / staging toggle.

Missing any blocks document issuance.

### Document creation flow

When generating a document for an order:
1. The platform converts the order to FGO's expected payload.
2. Calls FGO's invoice-create endpoint.
3. FGO returns a response containing `Factura.Numar` (number), `Factura.Serie` (series), `Factura.Link` (PDF URL).
4. Stores on `order.meta`:
   - `fgo_document_number` — invoice number.
   - `fgo_document_seria` — series prefix.
   - `fgo_document_link` — URL to download the PDF from FGO.
   - `fgo_document_type` — from `invoice_type` setting (likely invoice / receipt / credit-note).
5. **On failure**: writes a `send_erp_error` action to the order's history with the FGO error details.

So **failures appear in [[orders-history]]** as ERP errors — same pattern as other ERP integrations.

### Cancellation flow (permanent removal from CloudCart's side)

When cancelling a document:
1. The platform calls FGO's invoice-delete endpoint with the number, series, and platform URL.
2. **On success**: DELETES the 4 meta keys (`fgo_document_number`, `_seria`, `_type`, `_link`) entirely — the order looks as if FGO was never invoked. Cancelled documents are seen in FGO itself.
3. **On failure**: throws exception.

Unlike Szamlazz, FGO cancellation removes the document data from the order and issues no credit-note counter-document in CloudCart.

### PDF stored as link, not base64

Unlike Szamlazz (which caches PDF base64 on `order.meta`), FGO stores only the LINK to the PDF on the FGO platform. The merchant clicks → opens FGO-hosted PDF. Pros: smaller order.meta footprint. Cons: PDF accessibility depends on FGO platform availability.

### Production vs test environments

FGO supports a `test` environment via the `environment` setting (allowed values: `production` / `test`). The same merchant credentials may behave differently in test vs production; the merchant can switch via the Settings page without re-installing.

### Document type is set globally per merchant (not per order)

The merchant picks ONE document type at the global level from FGO's taxonomy list. That type applies to ALL documents the integration creates for this merchant. The standard FGO types are:

| Code | Label |
|------|-------|
| `f` | Invoice (factura) |
| `t` | Reverse charge (taxare inversa) |
| `p` | Proforma invoice |
| `a` | Notice (aviz) |
| `s` | Exempt with deduction |
| `com` | Order |
| `u` | Services according to Art. 311 |
| `h` | Sales according to Art. 312 |
| `n` | Non-taxable operations |
| `x` | Special regime according to Art. 314–315 |
| `d` | Estimate |
| `c` | Receipt with tax code |
| `b` | Receipt |

(The types follow the Romanian tax code.)

### Auto-trigger conditions (4 cases)

FGO auto-fires when ALL of these are true:
- `automate_generate = 1` (the merchant enabled auto mode).
- The order's status matches one of these patterns:
  - On order create with status `new_order`.
  - On order status change to `completed` AND `order_status` setting = `completed`.
  - On order status change to `paid` AND `order_status` setting = `paid`.
  - On fulfillment add with order status `fulfilled`.
- If `is_billing_address = 1` AND the order has NO billing address → SKIP. Otherwise → fire document generation.

The merchant can disable auto-generation entirely (`automate_generate = 0`) and trigger document creation manually from the order page.

### Settings saved

Connection (`password`, `unique_code`, `merchant_name`, `platform_url`, `environment`), document (`invoice_type`, `seria`, `text`, `additional_text`) and automation (`automate_generate`, `order_status`, `is_billing_address`); see [[apps-fgo-settings]].

### No scheduled jobs

Documents are issued only by the automatic triggers above (order created, status changed to completed / paid, fulfillment added) or by a manual click; there is no scheduled sweep of unbilled orders.

## Open questions

None.
