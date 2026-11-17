---
type: feature
nav_path: "Settings → Payment methods → Smart UCF → Standard schemes / Promotional schemes → Import / Export"
route_name: apps.smart_ucf.schemes, apps.smart_ucf.promo-schemes
route_path: /admin/payment-providers/smart_ucf/schemes, /admin/payment-providers/smart_ucf/promo-schemes
aliases: ["UCF scheme import", "UCF scheme export", "Import UCF promotions file", "Smart UCF schemes spreadsheet", "Replace the list with the file", "Add the file's rows to the list", "Export the current list", "Импорт на схеми УКФ", "Експорт на схеми УКФ"]
tags: [paymentproviders, payment-providers, smart-ucf, ucfin, credit, installments, unicredit, bulgaria, import, export]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 1
---

> Part of [[payment-providers-smart-ucf]]; an aspect of the [[smart-ucf-schemes|scheme tabs]].

# Smart UCF — schemes import and export

## Purpose

How the **Standard schemes** and **Promotional schemes** lists are filled from a spreadsheet and exported: the file's columns, the two import choices, the errors a file can return, and what export gives.

## Where to find it

Settings → **Payment methods** → **Smart UCF** → **Standard schemes** (`/admin/payment-providers/smart_ucf/schemes`) or **Promotional schemes** (`/admin/payment-providers/smart_ucf/promo-schemes`) → **Import** / **Export**.

## What the merchant can do here

- **Export** the saved list as an Excel file.
- **Import** an.xlsx, .xls or.csv file into the list, replacing it or adding to it.

## Settings & fields

### Import

The **Import** window takes a file (**.xlsx, .xls or.csv**) and a choice: **Replace the list with the file** or **Add the file's rows to the list**. The first row holds the column names; **Export the current list** gives a file in the right layout.

| Column | Meaning |
|---|---|
| **product_id** or **sku**, and/or **category_id** | What the row applies to. A SKU is matched to its product. |
| **cop** | The online product code. |
| **months** | Terms separated by commas, e.g. 3,6,12. **Empty = every term SMART offers for the code.** |
| **amount_from**, **amount_to** | Optional amount range. |
| **valid_from**, **valid_to** | Optional dates, YYYY-MM-DD (DD.MM.YYYY is read too). |
| **mandatory_down_payment** | Promotional tab: yes or no. |
| **excluded** | Standard tab: yes to switch financing off for the product or category. |
| **active** | yes or no; empty = yes. |

The promotional tab also reads the **file of the old promotions import** (columns product_id, ucf_cop, variants, start_date, end_date).

## Business rules

### Import fills the list, the save checks it

An import never saves on its own. A file with a bad row imports nothing and lists the rows at fault, for example *"Row {row}: no product has SKU "{sku}"."*, *"Row {row}: give a product_id, a sku or a category_id."*, *"Row {row}: the terms must be numbers of months separated by commas, e.g. 3,6,12."*. A file over 5,000 rows is refused. After a good import: *"{count} rows loaded from the file. Review the changes and confirm to save them."* With **Replace**, a row identical to a saved one keeps its place, so re-importing an exported list shows only the real differences in the review.

**Export** gives the saved list, not unsaved edits, so it is greyed out while there are any. The SKU column is filled for products with a single SKU.

On a converted store the old **Category mapping** and **Promotions** imports are refused with *"This store uses UCFin schemes. Import the file in Payment providers → UCFin → Standard schemes or Promotional schemes."*: they wrote data the store no longer reads.

## Related

- [[payment-providers-smart-ucf]] — hub.
- [[smart-ucf-schemes]] — the scheme tabs: list, row editor, review and the SMART check on save.
- [[smart-ucf-codes]] — the codes a file's **cop** column must name.

## Open questions

- The Bulgarian labels of the import window: see the open question on [[smart-ucf-schemes]].
