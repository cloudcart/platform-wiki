---
type: feature
nav_path: "Settings → Payment methods → Smart UCF → Standard schemes / Promotional schemes"
route_name: apps.smart_ucf.schemes, apps.smart_ucf.promo-schemes
route_path: /admin/payment-providers/smart_ucf/schemes, /admin/payment-providers/smart_ucf/promo-schemes
aliases: ["UCFin schemes", "UCF standard schemes", "UCF promotional schemes", "UCF 0% schemes", "UCF scheme import", "UCF scheme export", "Import UCF promotions file", "Schemes are not in use", "Rows need attention", "Стандартни схеми", "Промоционални схеми", "Добави схема", "Преглед на промените", "Потвърди и провери в SMART", "Импорт на схеми УКФ", "Експорт на схеми УКФ"]
tags: [paymentproviders, payment-providers, smart-ucf, ucfin, credit, installments, unicredit, bulgaria, import, export]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 1
---

> Part of [[payment-providers-smart-ucf]]. See the hub for the other tabs.

# Smart UCF — Standard and Promotional schemes tabs

## Purpose

The two scheme tabs say which online product code (КОП) finances which category or product, for which terms, amounts and dates. **Standard schemes** drive the normal offer (**Купи на изплащане**); **Promotional schemes** drive the separate 0% offer (**Купи на изплащане 0%**). Both tabs are the same screen with the same tools: a list, a row editor, a review step, a check with UCF's system (SMART) on save, and spreadsheet export and import.

### Aspect pages

- [[smart-ucf-schemes-import-export]] — the spreadsheet columns, the import choices and errors, and what export gives.

## Where to find it

Settings → **Payment methods** → **Smart UCF** → **Standard schemes** (`/admin/payment-providers/smart_ucf/schemes`) or **Promotional schemes** (`/admin/payment-providers/smart_ucf/promo-schemes`). A store not yet converted from the old category mapping and promotions sees **Convert to schemes** first.

## What the merchant can do here

- **Add scheme**, edit a row, switch a row **Active**, or remove it.
- **Review changes**, then **Confirm and check with SMART** to save the whole list; or **Discard changes**.
- **Export** the saved list as an Excel file.
- **Import** an.xlsx, .xls or.csv file into the list, replacing it or adding to it.

## Settings & fields

### The list

Columns: **Applies to** (category and/or product), **Code** (or **No financing**), **Terms (months)**, **Amount**, **Valid**, **Problems**, **Active**.

### The row editor (Add scheme / Edit scheme)

| Field | What it does | Notes |
|---|---|---|
| **Category**, **Product** | What the row applies to: a category, a product, or both. | A product row wins over its category's rows. |
| **No financing for this category / product** | Standard tab only. Hides both the standard and the promotional offer there, whatever the default code is. | |
| **Online product code** | The code that finances it. | Only active codes SMART offers are listed. |
| **Terms (months)** | The terms offered. | Only the code's SMART terms are listed; changing the code drops the others. |
| **Amount from**, **Amount to** | The price range the row covers. | Empty "Amount to" = up to the maximum financed amount. |
| **Mandatory down payment** | Promotional tab only. The customer pays the price divided by the number of months up front and cannot change it. | |
| **Valid from**, **Valid to** | Dates the row is in force. | From 00:00:00 on the first day to 23:59:59 on the last. Empty = no limit. |
| **Active** | Whether the row is used. | |

### Import and export

The lists can be exported as an Excel file and filled from an.xlsx, .xls or.csv file, replacing the list or adding to it; an import never saves on its own. The columns, the import choices and the file errors are on [[smart-ucf-schemes-import-export]].

## Business rules

### Which row a product gets

A product row wins over category rows. Otherwise the product's own category is looked at first, then its parent categories, nearest first: the first level with a row that applies (active, in its dates, covering the price) decides. Among several rows on that level, the one with the **longest term** is offered; a **No financing** row on that level switches off both offers. With no row at all, the default code applies only in default mode or with **Use the default code for products no scheme covers** on. Rows reach the storefront only in scheme mode; see below.

### Nothing is saved until SMART agrees

Edits, imports and removals change only the list on screen. **Review changes** lists what is **Added**, **Changed** and **Removed**; **Confirm and check with SMART** checks the whole list against the platform limits, overlaps and what SMART offers the store, and saves all of it or nothing. A refused save keeps the draft and marks the rows: *"Nothing was saved. Fix the rows marked below and review the changes again."* Typical messages: *"SMART has no code "{cop}" for this merchant."*, *"SMART does not offer {terms} months for code "{cop}". It offers {offered}."*, *"Overlaps another active row for the same product, amounts and period (terms {terms})."*, *"Clashes with an exclusion for the same category, amounts and period."*, *"This product no longer exists."*

### When the rows are not used

- In default-code mode the tabs show **Schemes are not in use**: every product is financed with the default code, so customers do not see these rows. The fix is **Schemes by category and product** on the [[smart-ucf-financing|Financing]] tab (**Open the Financing tab**).
- With promotional financing off, the Promotional schemes tab shows **Promotional financing is switched off**: switch on **Offer promotional financing** there.

### Rows that need attention

On every load the saved rows are checked against SMART. When UCF has dropped a code or a term, the tab shows *"{count} rows need attention"* and the **Problems** column says what is wrong. A dropped code means **no credit offer** for the products the row covers; a dropped term means fewer terms. Edit the rows, then review and save. The same count shows on the [[smart-ucf-financing|Financing]] tab.

## Related

- [[payment-providers-smart-ucf]] — hub.
- [[smart-ucf-schemes-import-export]] — spreadsheet import and export of the scheme lists.
- [[smart-ucf-financing]] — working mode and promotional financing switch.
- [[smart-ucf-codes]] — the codes that can be chosen.
- [[smart-ucf-storefront]] — the buttons and calculator these rows feed.

## Open questions

- The Bulgarian labels of the import window and the row editor: not in the code or any translation seed; the admin reads them from its production translation table. The Bulgarian names in the aliases (**Стандартни схеми**, **Промоционални схеми**, **Добави схема**, **Преглед на промените**, **Потвърди и провери в SMART**) are the wording of CloudCart's Bulgarian help article for the module, not confirmed against the screen.
