---
type: feature
nav_path: "Customers → Export customers → CSV schema"
route_name: admin.core.export
route_path: /admin/api/core/export-import/export_customers
aliases: ["Customer export encoding", "Customer export broken Cyrillic", "Customer export null cells", "CSV byte-order mark", "CSV formula guard", "Tab before phone number in export"]
tags: [customers, export, csv, encoding]
plan_gates: ["customer_export"]
created: 2026-11-17
updated: 2026-11-17
source_count: 4
---

> Part of [[customers-export]], an aspect of [[customers-export-csv-schema]]. How the customer export file is encoded and quoted, what an empty cell holds, and why some cells (phone numbers included) start with an invisible tab.

# Export customers — encoding and formula guard

## Purpose

Explains the file format of the customer CSV export: separators, quotes, line endings, the UTF-8 byte-order mark and empty cells, and the tab written in front of any cell that looks like a spreadsheet formula.

## Where to find it

The format is fixed by the platform; the merchant opens the downloaded `.csv` (direct download for small sets, or the queued part files — see [[customers-export-sync-vs-async]]).

## What the merchant can do here

- Open the file in Excel by double-click, Cyrillic included.
- Re-export an older direct download that shows broken Cyrillic or `null` cells.
- Strip one leading tab from each cell part to restore guarded values exactly.

## Settings & fields

None — the encoding and the formula guard cannot be changed.

## Business rules

### Encoding, quotes and empty cells

The file is CSV: commas between cells, every cell in double quotes (a quote inside a value is doubled), lines ending in CRLF, UTF-8 with a byte-order mark. Both paths now open the same way in Excel by double-click, Cyrillic included: the direct (small) download has carried the byte-order mark since 4 November 2026, and the queued part files always had it. An older direct download without it may show broken Cyrillic in Excel; export again, or import it through Excel's text import as UTF-8.

An empty value is an empty cell. Until 3 November 2026 the direct download wrote the word `null` into cells with no value (a customer with no phone, no region, no group); the queued file left them empty. Files exported before that date may carry those `null` cells.

### Cells that look like a formula get a tab in front

Every CSV export of the admin guards its cells against spreadsheet formulas, because the values were typed by customers and staff. A text cell that starts with `=`, `+`, `-` or `@` (also after leading spaces, and the full-width forms of these signs) is written with an invisible **tab character** in front of it, inside the quotes. Excel then shows it as text instead of calculating it. What the merchant sees:

- In Excel the value looks unchanged, but the cell holds a leading tab. Copying it elsewhere, or importing the file into another system, carries the tab.
- **Phone numbers with spaces or dashes that start with `+`**, such as `+359 88 123 4567`, get the tab. A plain number, also with a sign or decimals (`+359881234567`, `-5`, `12.50`), stays exactly as it is.
- Inside one cell, each part after a `;` or a line break is checked on its own, so a custom field with several values such as `a; =b` gets a tab before `=b` only.
- A value that already starts with a tab gets one more, so removing one tab from the start of each part restores every value exactly.

The same rule covers every CSV export, see [[csv-exports]].

## Related

- [[customers-export]] — hub.
- [[customers-export-csv-schema]] — the fixed column list, metafield columns and filename.
- [[customers-export-sync-vs-async]] — direct download vs queued part files.
- [[csv-exports]] — the formula guard shared by every export.

## Open questions

None.
