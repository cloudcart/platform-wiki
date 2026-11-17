---
type: feature
nav_path: "Customers → Export customers → CSV schema"
route_name: admin.core.export
route_path: /admin/api/core/export-import/export_customers
aliases: ["Customer export CSV columns", "Export column list", "Customer CSV schema", "Total Spent column", "Phone column resolution", "Customer export encoding", "Експорт на клиенти — колони"]
tags: [customers, export, csv, schema, encoding]
plan_gates: ["customer_export"]
created: 2026-06-10
updated: 2026-11-17
source_count: 4
---

> Part of [[customers-export]]. See the hub for the other aspects (trigger & 2FA, filter scope, sync vs async, plan & permissions).

# Export customers — CSV schema

## Purpose

This aspect documents **the exact contents of the exported file**: the fixed column list and order, the appended custom-field and metafield columns, how the Phone and Total Spent columns are resolved, the filename pattern, the encoding, and how a cell that looks like a spreadsheet formula is written.

## Where to find it

The columns are not configurable from any UI — they are fixed by the platform. The merchant simply opens the downloaded `.csv` (direct download for small sets, or the queued part files — see [[customers-export-sync-vs-async]]).

## What the merchant can do here

- Read the standard 19 columns plus one extra column per defined customer custom field, then one per customer metafield definition.
- Open the file in Excel, Google Sheets, or LibreOffice Calc (encoding caveats on [[customers-export-csv-encoding]]).

### What the merchant CANNOT do here

- Pick or reorder columns — the column set and order are fixed.
- Choose a non-CSV format — CSV only.
- Get every address per customer — only the **default shipping address** fields appear (one row per customer).

## Settings & fields

### CSV columns (fixed)

The exported CSV always contains these columns, in this order:

| # | Column | Source |
|---|--------|--------|
| 1 | **ID** | Customer record id |
| 2 | **Email Address** | `email` |
| 3 | **First Name** | `first_name` |
| 4 | **Last Name** | `last_name` |
| 5 | **Language** | Storefront language at export time |
| 6 | **Phone** | Customer phone (default shipping address phone, fallback billing, fallback `alternative_phone`) |
| 7 | **City** | Default shipping address city |
| 8 | **Postal Code** | Default shipping address post code |
| 9 | **Region** | Default shipping address state name |
| 10 | **Country** | Default shipping address country name |
| 11 | **Orders Count** | Completed orders count |
| 12 | **Total Spent** | Lifetime income (monetary value) |
| 13 | **Currency** | Store currency at export time |
| 14 | **Note** | Internal customer note |
| 15 | **Created** | `date_added` formatted `YYYY-MM-DD HH:MM:SS` |
| 16 | **Marketing** | `yes` / `no` |
| 17 | **Active** | `yes` / `no` |
| 18 | **Banned** | `yes` / `no` |
| 19 | **Customer Group** | Group name |
| 20+ | **Custom fields** | One column per defined custom field (see [[customers-custom-fields]]) |
| last | **Metafields** | One column per customer metafield definition, headed `namespace.key` (see [[metafields-metaobjects]]) |

If the store has defined customer custom fields, those columns are appended at the end in the merchant's `sort_order`. Multi-value option fields are joined with `; ` (semicolon + space); plain text and number fields are emitted as the raw stored value.

### Metafield columns

Since 3 November 2026 the export also carries the customers' [[metafields-metaobjects|metafields]]: one column per customer metafield definition, after the custom fields, in the order of the Metafields card on the customer's page. The header is the definition's `namespace.key`, and each cell holds the value as stored (a list or a reference as its raw text). A customer with no value gets an empty cell. Both the direct download and the queued file have them.

The columns appear only for an admin who may read customer metafields, that is the store owner or a staff member holding the whole **Customers** box ([[metafields-permissions]]). A staff member allowed to export through **Customers Export** alone gets the file without metafield columns. A store with no customer metafield definitions gets no extra columns.

### Filename pattern

`customers-` + the export timestamp (`Y-m-d-H-i-s`) + `.csv`. The format is local-server time (UTC by default), not the store's timezone — so two exports a minute apart will have unique filenames regardless of the merchant's timezone.

## Business rules

### What "Phone" really resolves to

The Phone column is taken from the customer's DEFAULT shipping address `phone_international` first, falling back to the DEFAULT billing address `phone_international`, falling back to the customer-level `alternative_phone`. Customers with no default-address phone but with phones on a non-default address will show as missing — the export does NOT walk all addresses to find a phone.

### Total Spent is reported in the store's current currency

The "Total Spent" column reflects the customer's `income` aggregate (lifetime revenue from completed orders) and the "Currency" column reflects the **store's current currency**, NOT the currency the orders were placed in. For EUR-currency stores, the `income` value is pre-converted from BGN orders at the fixed rate 1.95583 BGN/EUR before being summed (see [[customer]]). A customer with mixed-currency historical orders shows a single, store-currency-consistent lifetime number.

### Default shipping address only — one row per customer

Multiple addresses per customer are NOT exported — only the **default shipping address** fields. Customers with several addresses still get a single row. To export all addresses, use the API (see [[customers-export-plan-permissions]]).

### Encoding, empty cells and formula guard

The file is comma-separated, every cell double-quoted, CRLF line endings, UTF-8 with a byte-order mark on both paths since 4 November 2026; empty values are empty cells. A text cell starting with `=`, `+`, `-` or `@` gets an invisible tab in front.

Aspect pages:

- [[customers-export-csv-encoding]] — encoding, quotes, empty and `null` cells, and the formula guard (including phone numbers that start with `+`).

## Related

- [[customers-export]] — hub.
- [[customers-export-csv-encoding]] — encoding, empty cells and the formula guard.
- [[customers-custom-fields]] — definitions of custom fields included as extra columns.
- [[customers-custom-groups]] — group names appear in the `Customer Group` column.
- [[customer]] — entity page; the `income` aggregate + EUR/BGN conversion behind "Total Spent".
- [[customers-details]] — per-customer detail page (the export aggregates these fields per customer).
- [[metafields-permissions]] — who may read customer metafields, and so who gets their columns.
- [[csv-exports]] — the formula guard and the code step shared by every export.

## Open questions

(All resolved.)
