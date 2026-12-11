---
type: feature
nav_path: "Products → Products → Variants matrix"
route_name: ""
route_path: "/admin/products/edit/:id (modal)"
aliases: ["Product with many variants", "Product with 200 variants", "Large variants matrix", "Product save with many variants", "The maximum allowed variants for a product is 500", "Maximum allowed of 500 exceeded", "Позволения максимум от 500 е надвишен", "Unexpected error. Please, try again later"]
tags: [catalog, products, variants, matrix, save, limits]
plan_gates: ["multi_variants"]
created: 2026-11-18
updated: 2026-11-18
source_count: 5
---

> Part of [[products-variants-matrix]] (in [[products-products]]).

# Products — Variants matrix: products with many variants

## Purpose

How the product editor behaves when one product carries a few hundred variants: how it opens, how it saves, which limits apply, what an error after saving means, and the other ways to change many variants at once.

## Where to find it

Sidebar → Products → **Products** → click the product's name → **Product type settings** → **Manage variants** (opens the **Edit Variant options** window).

## What the merchant can do here

- Work on up to **500 variants** of one product in the **Edit Variant options** window.
- Narrow the rows with **Search** and the value chips, and change many rows at once with **Tools** ([[products-variants-matrix]]).
- Change the stock or the price of many variants without opening the product, on [[products-inventory]].

## Settings & fields

### Limits

- A product has at most **3 variant parameters** and **500 variants**. Where each way of creating variants checks the 500 is on [[products-variants-data-model]].
- The platform sets **no lower "recommended" number**. Nothing changes at 100, 200 or 300 variants: the same screens, the same save, the same checks apply up to 500.

### How a large product opens

- Opening the product brings **all of its variants in one answer**; there is no "load more".
- The **Edit Variant options** window lists **every variant in one scrolling table**. It has no pages and no page-size choice.
- **Search** (value, SKU, barcode, price) and the value chips only narrow the rows shown. Clicking a value in the **Product variants** summary opens the window already narrowed to that value.

### How the save works

- Nothing typed in the window or applied through **Tools** is sent anywhere until the product is saved from the bottom bar.
- One save sends **the whole product with every variant row**, the unchanged ones too. The form cannot save only the changed rows, or the variants in parts.
- The server checks every row (unique combination, SKU and barcode length, price, quantity, weight) and writes the rows one by one inside **one all-or-nothing step**: either the product and all its rows are saved, or nothing is. The work a save does therefore grows with the number of rows.
- When a check fails, nothing is saved: an error about the variants as a whole (too many rows, a repeated combination) shows in the red box on the **Product type settings** card, and an error on a single row opens the window again.

## Business rules

### An error after pressing save does not say whether the save went through

A check that fails names its field. A server error shows only a general message (*"Unexpected error. Please, try again later"*), and the product may or may not be saved by then. The rule and what to do (reload the product and look before saving again) are on [[products-editor-save-and-validation]].

### More than 500 rows

A save with more than 500 variant rows is refused with *"The maximum allowed variants for a product is 500"* and nothing is saved. Remove options, or split the product into several products by one of its parameters (for example one product per colour).

### Other ways to change many variants

Each of these avoids sending the whole matrix through the product form:

- **Inventory screen** — tick the variants and use **Update quantities**, **Change price** or the selling actions; one action is one request for all ticked rows. See [[products-inventory-table]].
- **Google Sheets app** — Upload, edit the variant rows in the sheet, Download: price, quantity, SKU, barcode, weight and minimum quantity are written back per variant. See [[apps-google-sheets-download]].
- **The merchant's own AI agent or script** — the Admin GraphQL API updates or deletes up to 500 variants of one product in one background job. See [[admin-graphql-api-limits-refusals-jobs]] and [[ai-agent-capabilities]].

Fewer rows per product mean a smaller save: a product split by one parameter saves only that part of the matrix.

## Related

- [[products-variants-matrix]] — the Edit Variant options window, its columns and bulk actions.
- [[products-products]] — hub.
- [[products-editor-save-and-validation]] — what a save checks and how it ends.
- [[products-variants-data-model]] — the 3-parameter and 500-variant caps and where they are checked.
- [[variants-matrix-generation]] — how parameters and options multiply into rows.
- [[products-inventory]] — stock and price per variant, with bulk actions.
- [[apps-google-sheets-download]] — the Download back into the store; per variant it writes SKU, barcode, price, quantity, weight and minimum quantity (the variant values themselves cannot be changed from the sheet).
- [[admin-graphql-api-limits-refusals-jobs]] — bulk variant jobs through the Admin GraphQL API.

## Open questions

None.
