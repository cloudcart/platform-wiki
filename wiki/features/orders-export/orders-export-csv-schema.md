---
type: feature
nav_path: "Orders → Export → CSV schema"
route_name: admin.core.export
route_path: /admin/api/core/export-import/export_orders
aliases: ["Orders export columns", "Orders export schema", "Orders CSV columns", "Export column list", "Export ghost rows", "Export UTF-8 BOM", "Export CRLF"]
tags: [orders, export, csv, schema, columns]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[orders-export]]. See the hub for related aspects (trigger / 2FA, sync vs async, delivery, filter scope, permissions / plan).

# Orders export — CSV schema

## Purpose

The **fixed column set**, row layout, option rows, price basis, header language and encoding of the orders-export CSV. The schema cannot be customised.

## Where to find it

The CSV is produced by both the synchronous and asynchronous paths described in [[orders-export-sync-vs-async]]. The schema below applies to both; both files start with the UTF-8 BOM and use CRLF line endings.

## What the merchant can do here

- Open the file in Excel / Google Sheets / Numbers; headers are in the admin's language.

The merchant CANNOT add / remove / re-order columns from the export UI, choose XLSX / XML / JSON output, or merge the multi-row line-item layout into one row per order.

## Settings & fields

### Fixed column schema

The CSV uses a fixed column ordering across both sync and async paths. The full column list:

| # | Column |
|---|--------|
| 1 | Order ID |
| 2 | Created (date) |
| 3 | Product name |
| 4 | Variant option 1 |
| 5 | Variant option 2 |
| 6 | Variant option 3 |
| 7 | Product options (custom text / file labels) |
| 8 | SKU |
| 9 | Barcode |
| 10 | Product quantity |
| 11 | Vendor |
| 12 | Weight |
| 13 | Product price |
| 14 | Discounted price |
| 15 | Total price before discount |
| 16 | Total price after discount |
| 17 | Category |
| 18 | Customer name |
| 19 | Customer email |
| 20 | Phone |
| 21 | Shipping address |
| 22 | State |
| 23 | City |
| 24 | Total |
| 25 | Discount |
| 26 | Tax (BG *Такса*): every tax added on top of the prices: the fees, and the VAT when the prices are entered without VAT; VAT already included in the prices is not in it. 0.00 when none |
| 27 | Delivery method |
| 28 | Shipping price |
| 29 | Payment provider |
| 30 | Payment status |
| 31 | Payment provider reference ID |
| 32 | Order status — the status as the store names it (a renamed or custom status shows its own name); a fulfilled order in an open status reads as fulfilled, a draft as draft |
| 33 | Shipment status |
| 34 | Tracking number |
| 35 | Invoice number |
| 36 | Invoice create date |
| 37 | Credit number |
| 38 | Credit create date |
| 39 | Postal code |
| 40 | Billing address |
| 41 | Company MOL |
| 42 | Company name |
| 43 | Company Bulstat (EIK) |
| 44 | Company VAT |
| 45 | Admin note |
| 46 | Note from merchant |
| 46+ | Shipping hours receiving (when ShippingHoursManager app installed) |
| Last 8 | Referer, UTM campaign / medium / source, Discount code, Customer IP, VAT % (the line's own VAT rate; 0 when no VAT was charged, e.g. removed for a validated EU VAT number), Date fulfilled (when the waybill was created) |

### Row mode — one row per line item

A single order with N line items produces **N rows** (one per product line). **Total, Discount, Tax, Delivery method, Shipping price and Invoice number** are filled only on the order's first row and left empty on the others, so a column sum counts each order once. The other order fields (customer, email, phone, addresses, payment, statuses, tracking, invoice date, credit note, company, notes, UTM, date fulfilled) repeat on every row.

There is no separate country column and no currency column: the country is part of the Shipping address and Billing address text.

### Product-option ghost rows

For each order line with product options (custom text, file uploads, choices made at checkout), the export adds **one extra row per option** after the product line, carrying only the order ID, the date, the option name, its quantity and price.

## Business rules

### Headers translated per admin language

The export's column headers are translated based on the admin's current language (`site('language_cp')`). When the merchant has the admin UI set to Bulgarian, headers come in Bulgarian.

### UTF-8 BOM on both files

Both the direct download of a small export and the queued file start with the UTF-8 byte-order mark (EF BB BF), so Excel on Windows opens them as UTF-8: Bulgarian, Greek and other Cyrillic or accented text shows correctly on a double-click, with no import step.

### CRLF line endings

Both files use CRLF (`\r\n`) line endings on every row, including the header. This matches what Excel on Windows expects.

### Date formatting follows merchant preference

The date columns use the store's date format (e.g. `26.05.2026` for `d.m.Y`) and the store's timezone, on both paths.

### Currency formatting respects each order's currency

The price columns are in each **order's** currency, not the store's default, so a multi-currency store gets mixed currencies; the file has no currency column.

### The last columns

The file always ends with the same eight columns, in this order: Referer, UTM campaign, UTM medium, UTM source, Discount code, Customer IP, VAT %, Date fulfilled. The **Shipping hours receiving** column, present only when the Shipping Hours app is installed, sits just before them.

### Price columns

- **Product price** — the line's unit price before any discount.
- **Discounted price** — the unit price after the discounts the line carries (its product discount and a discount code applied to it).
- **Total price before discount** / **Total price after discount** — those two unit prices multiplied by the quantity.
- **Discount** — the order-level discount total, on the order's first row.

All of them hold the prices as the store keeps them: with VAT on a store whose prices include VAT, without VAT on a store whose prices exclude it. VAT that sits on top of the prices is in **Tax**; the file has no separate net-of-VAT price column, and **VAT %** gives the line's rate for working one out.

## Related

- [[orders-export]] — hub.
- [[orders-export-sync-vs-async]] — the two paths that both produce this same schema (same encoding on both).
- [[orders-export-delivery]] — where the file lands and how the merchant opens it.
- [[orders-export-filter-scope]] — which orders the export includes.
- [[order]] — entity page (the exported records).

## Open questions

None.
