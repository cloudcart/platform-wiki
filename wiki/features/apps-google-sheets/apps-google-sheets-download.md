---
type: feature
nav_path: "Apps → Google Sheets → Download"
route_name: apps.google_sheets.tasks
route_path: /admin/apps/google_sheets/tasks
aliases: ["Google Sheets download", "Sheets import products", "Sheets to CloudCart", "Sheets pull edits", "Изтегляне"]
tags: [apps, google, sheets, download, import, sync]
plan_gates: ["google_sheets"]
created: 2026-06-10
updated: 2026-12-11
source_count: 8
---
# Google Sheets → Download

> Part of [[apps-google-sheets]]. See the hub for related aspects (upload, sync pipeline, OAuth, columns & filters).

## Purpose

The **Download** task writes the spreadsheet's contents **back into CloudCart** (Sheets → CloudCart): names, prices, stock, descriptions, brands, categories and tags edited in the sheet are applied at once. It also creates new products from new rows.

## Where to find it

Sidebar → Apps → Google Sheets → **Tasks tab** → **Download** button (`/admin/apps/google_sheets/tasks`, down-arrow icon). The button UI is on [[apps-google-sheets-tasks]]; queue mechanics on [[apps-google-sheets-sync-pipeline]].

## What the merchant can do here

- Apply the sheet's edits to the matching products in one click.
- Add new products by adding rows with an empty Product ID; new category paths and brands typed in are created.

### What the merchant CANNOT do here

- Cancel a running Download: there is no button for it ([[apps-google-sheets-sync-pipeline]]).

## Settings & fields

Download has no settings of its own; it reads whatever is currently in the configured worksheet. The column meanings come from the catalogue on [[apps-google-sheets-columns-filters]].

## Business rules

### Download requires a prior successful upload

A Download is allowed only after at least one Upload has completed, so the sheet has the right columns. Error: *"You need at last one successful upload, before you can start a download task!"*

### How it runs

The task reads the whole sheet, groups the rows by `Product ID` and saves the products in parallel chunks of 50 ([[apps-google-sheets-sync-pipeline]]). The Download and Upload tasks also show on Settings → Queue ([[settings-queue-view]]). A product that fails to save is retried up to three times and then skipped; the failure is recorded in the platform's logs, not on the Tasks tab, and the task still ends as Completed.

### Conflict resolution: the spreadsheet wins

Download **overwrites** matching products with the sheet's values. A change made in CloudCart after the last Upload, a stock decrease from an order included, is replaced by the sheet's older value wherever the cell is filled. Re-running a Download applies the sheet's current state again.

### Matching rows to products and variants

- Rows are grouped by `Product ID`. A group with an **empty Product ID** (or one starting with `new-`) and a **Product name** creates a new product, with one variant.
- A Product ID that matches no product of the store is skipped: nothing is created and its images are not fetched.
- Variant rows are matched by **Variant ID** only. On an existing product, a row with an empty or unknown Variant ID is skipped: Download changes existing variants and adds none (variants are added in the product editor). SKU and Barcode are written to the matched variant, not used to find it.
- A product without variant options has one variant, so its single row carries its Barcode, SKU, Price, Quantity and Weight.

### Status flags, empty cells and missing columns

- **Featured** and **Hidden** are always written: *yes* turns the flag on, anything else (including an empty cell) turns it off.
- **Active** and **New** are written whenever the cell is not empty, so a sheet value of *yes* republishes a product deactivated in CloudCart after the last Upload. There is no Draft column; Download never changes draft status.
- Other product cells: an empty cell leaves the CloudCart value as it is; a column absent from the sheet is not read.
- **Quantity** and **Minimum quantity**: read the same way on every variant row. A number, including **0**, is saved; an empty cell leaves the stored value. A non-numeric Quantity is ignored, and a non-numeric Minimum quantity clears the minimum. (Until 10.12.2026 a 0 on any row after a product's first was dropped, so a sold-out size kept its old stock, and an empty Quantity on the first row set 0.) **Weight**: read in the store's weight unit (kg or lb, up to 3 decimals, as the admin form shows it). An empty Weight cell keeps the stored weight, but if any variant row of a product has an empty Weight, the product is set to not require shipping.
- A new row (empty Product ID) creates a product with only the given name before the row is applied (its publish defaults: verify).
- **Discount price** (with the Discount column): when a fixed discount is chosen on Settings, each product's rows in that discount (or in the discount whose id the row carries) are replaced from the sheet, one per variant row with a Discount price; the saving is the row's Price minus the Discount price.

Each saved change is logged in the product's change log under the app's name as the initiator. Tasks run only when started: from the Tasks tab, or through the Admin GraphQL mutation that creates a Sheets task; there is no schedule.

### Category and brand are created when missing

A `Category` path like "Apparel > Shirts > T-Shirts" is split, and each missing level is created; the cell sets the **main** category only. A `Brand` that matches no vendor creates one; existing names are reused.

### Description HTML round trip

A description cell is saved back as it reads, so formatting survives the round trip only if its HTML tags are left intact; plain text without tags saves as unformatted text. A description longer than 49,000 characters was cut on upload, and downloading that row saves the cut text (verify).

### Tags overwrite on download

A non-empty Tags cell **replaces** the product's tags with its comma-separated list; tags missing from the cell are removed.

### Images: the store's own addresses are skipped

The **Images** and **Variety images** cells hold addresses separated by commas; the Upload writes the product's images there as the store's own image addresses. On Download those own addresses are skipped, so they are not fetched again; only other addresses (e.g. external ones the merchant pasted) are fetched. Each is handed, after the product's data is saved, to the same background image fetch used for any image added from a URL, which starts one to five minutes later and runs hidden from Settings → Queue. A failed fetch is retried up to ten times about a minute apart; an address that answers 404 or "too many requests" is dropped at once. The product's other data stays saved, and nothing shows on the Tasks tab. A later Download sends every address still in the cell again; one already attached to the product is skipped.

**Download adds images, it never replaces them.** Images the product already has stay, even when their address is removed from the sheet; an address already imported for the product is not fetched again. To remove an image, delete it in the product editor.

## Related

- [[apps-google-sheets]] — hub.
- [[apps-google-sheets-upload]] — the prerequisite forward direction.
- [[apps-google-sheets-sync-pipeline]] — the parallel-batch + live-progress mechanics.
- [[apps-google-sheets-columns-filters]] — the meaning of each column being imported.

## Open questions

(None currently outstanding for this page.)
