---
type: feature
nav_path: "Apps → Microinvest → Sync model"
route_name: apps.microinvest.overview
route_path: /admin/apps/microinvest
aliases: ["Microinvest sync direction", "Microinvest conflict resolution", "Microinvest on-demand sync", "Microinvest order export", "Microinvest objects", "Microinvest multi-store", "Microinvest not invoicing"]
tags: [apps, erp, microinvest, sync, inventory]
plan_gates: []
created: 2026-06-25
updated: 2026-12-11
source_count: 3
---

> Part of [[apps-microinvest]]. See the hub for the other aspects (settings, product matching, reset import, sync debug).

# Microinvest — sync model

## Purpose

How the integration actually syncs: which side is authoritative for what, who starts each exchange, what the store sends back, and the boundaries.

## Where to find it

There is no dedicated screen. The levers are on [[apps-microinvest-settings]]; each exchange received is listed on its Tasks tab.

## What the merchant can do here

Choose which fields Microinvest may overwrite (**Fields to be updated on change in the ERP**) and whether products missing from an upload are disabled. Every exchange is started from the Microinvest side.

## Settings & fields

No fields of its own — the levers are `updates` and `disable_missings` on [[apps-microinvest-settings]].

## Business rules

### Direction of sync and conflict resolution

Microinvest is master for products, prices and stock; CloudCart is master for its orders. A products upload overwrites the fields chosen in **Fields to be updated on change in the ERP** on products already linked ([[apps-microinvest-product-matching]]); a store-quantities upload overwrites price, quantity and per-store quantities every time. A quantity CloudCart lowered for an order since the last upload is replaced by the next upload's figure, so the store follows Microinvest's count. There is no setting that sends CloudCart's products or stock to Microinvest; Microinvest can read the store's products through its own export call.

### Microinvest starts every exchange

CloudCart never connects to Microinvest and runs no schedule for it. The Microinvest program calls the store's addresses under `/apps/microinvest/` with the identifier and password saved on [[apps-microinvest-settings]], when and as often as it is set up to on the Microinvest side:

- **Products upload** and **store-quantities upload** — sent in parts; the last part starts the import in the background. Two uploads of the same kind must be a minimum interval apart; an earlier one is refused with *"There must be at least 12 hour between the imports"*.
- **Order export** — Microinvest asks for the orders changed since its last request. The store answers with orders in status paid, completed, cancelled, refunded or voided (pending too when stock is taken at pending, [[inventory-decrement-timing]]), or fulfilled. Because the store answers by last change time, an order that became paid through a payment gateway is included like any other. Cancelled, refunded and voided orders are marked not valid.
- **Order numbers back** — Microinvest sends the numbers it gave the orders; the store stores them in the background.
- **ID pairs** (`sync-ids`) — Microinvest sends which of its items is which CloudCart variant.

While the app is switched off, every call is answered *"The merchant turned off the app in the online shop"*; wrong credentials get *"Invalid credentials"*; when the paid app is not paid, *"Payment Required"*. Imports do not run while the store's plan has expired or the store is in maintenance.

### What an order carries

Per order: number, status, payment method (cash on delivery, bank transfer, card, other), delivery price, customer name, e-mail and group, shipping and billing address. Per line: the Microinvest item ID (or `cc-id-<variant ID>` when the variant is not linked), SKU, barcode, quantity, the unit price after discounts and the discount per unit. No VAT rate is sent, and the export is not an invoice.

### Multi-store source-of-stock

The store-quantities upload has one row per item and Microinvest object (`ObjectName`, `Qtty`), plus `TotalQtty`, `Price` and `DiscountPrice`. Every object in the upload becomes a store of the same name with its own quantity ([[apps-stores-main-stock]]); the product's own quantity is `TotalQtty` (or `Qtty` when there is no total), never below 0. Which objects are sent is set on the Microinvest side. One credential set per store.

### Microinvest is NOT an invoicing provider

The integration does not register as an invoicing provider on the store and issues no invoices; orders reach Microinvest only through its order export. The merchant can run it alongside an invoicing app such as [[apps-fgo]].

## Related

- [[apps-microinvest]] — hub.
- [[apps-microinvest-settings]] — the `updates`, `disable_missings` and Discount levers, credentials.
- [[apps-microinvest-product-matching]] — how synced products are matched / dedup'd.
- [[apps-fgo]] — pair for tax-compliant invoicing (Microinvest does not invoice).
- [[apps-polycomp]] — contrast: a cron-polled distributor ERP.

## Open questions

(none)
