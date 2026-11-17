---
type: feature
nav_path: "Products → Products → List view"
route_name: products-index
route_path: /admin/products
aliases: ["Add product", "Create product popup", "Select your Product Type", "Import products", "Import with CSV file", "CSV import wizard", "CSV Template", "Track importing progress", "Добавяне на продукт", "Импорт на продукти"]
tags: [catalog, products, list, create, import, csv]
plan_gates: ["products"]
created: 2026-11-17
updated: 2026-11-17
source_count: 4
---

> Part of [[products-list-view]] (in [[products-products]]).

# Products — List view: Add product and Import popups

## Purpose

The two entry points in the Products list header: **Add product** (a multi-screen type picker that creates the product and opens its editor) and **Import** (four import routes, including the 3-step CSV wizard), plus the plan cap that blocks both.

## Where to find it

Sidebar → Products → **Products** → header buttons **Add product** and **Import** (cloud-upload icon).

## What the merchant can do here

- Create a product through the type picker, or open it directly at `/admin/products#add-product`.
- Import products by CSV, the XML Import app, the XML Sync app, or the API.

## Settings & fields

### Create product popup — multi-screen type picker

The **Add product** button opens a popup that walks through three screens. The address `/admin/products#add-product` opens it directly.

1. **Select your Product Type** — **Physical product** (always) and **Digital product** (when the plan supports it). Digital expands to **Downloadable files** (digital file delivery) and **Landing pages** (membership / private content; requires the Subscriptions app — if missing, the popup detours to a Required App install screen).
2. **Fill name + category** — **Name** + **Category** single-select with autocomplete against [[products-categories]]. With *"Want to add a new category? Type the category name to create it."*, typing a new name offers *Create "<name>" category*, which opens the category window with the name filled in. **Create** stays disabled until both fields are filled.
3. **Create** — creates the product and opens its Edit page (`/admin/products/edit/:id?new=true`). A back-arrow returns to the type-picker.

### Import products popup — 4 entry options

The **Import** button shows an **Import products** popup with 4 option cards:

| Option | Action |
|--------|--------|
| **Import with CSV file** | Opens the 3-step CSV wizard (below). |
| **XML Import app** | Routes to [[apps-xml-import]]. |
| **XML Sync app** | Routes to [[apps-xml-sync]]. |
| **API import** | Opens the CloudCart developer center API tools page in a new tab. |

### CSV import wizard — 3-step modal flow

The CSV option opens the **Import with CSV file** side window: three steps and a success screen. It feeds the same import pipeline as the CSV Import app ([[apps-csv-import]]).

| # | Step | What the merchant does |
|---|---|---|
| **1** | **Upload file** | Drag-and-drop or select a CSV; another file type shows *"Invalid file type, please upload a valid csv file."* A **"CSV Template"** button downloads a sample CSV to fill in offline. **Next** without a file shows a "Please upload a CSV file" error. |
| **2** | **CSV file settings** (**General settings** + **Advanced settings** cards) | **General settings:** header-line toggle (`has_header_line`); *"The sign that splits the names of the categories"* (e.g. `>` makes `Apparel > Shirts` nested); *"Task ID number"* (`import_key`) — optional; it chains nothing, since a later upload never matches an earlier task's products (re-uploading duplicates); fixed-discount picker with a **Generate discount code** link. **Advanced settings:** *Publish imported products* (`publish_as_active`), *Publish products as featured* (`publish_as_featured`), *Publish products as new* (`publish_as_new`), *All imported products require shipping* (`require_shipping`), *The quantity of each imported product must be tracked* (`quantity_tracking`), *Continue selling* (`continue_sell`). |
| **3** | **Mapping** | For each product / variant field, pick the matching CSV column. Required: `product.name`, `product.id`, `variant.parent_id`. The button reads **Submit** — clicking it queues the import. If an earlier import is blocking this one, a recovery button appears beside **Back**; it clears the block and submits again. |
| _(success)_ | **Import task created** | Success screen: *"The file was successfully uploaded and the products import task was added to the queue. If you wish, you could track the uploading in the queued jobs."* with a **Track importing progress** button → CSV Import task list (`apps.csv_import.settings`) in a new tab. |

A Back button is on steps 2 and 3; refreshing mid-wizard resets to step 1.

## Business rules

### Plan-cap on create

When the plan's `products` quota is exhausted, **Add product** and **Import** open the plan-upgrade window with *"You have reached the maximum number of products you can create ({used} out of {current}). You must upgrade your plan to continue."* See "Plan gate" on [[products-products]].

## Related

- [[products-list-view]] — the list this popup opens from.
- [[products-products]] — hub.
- [[products-editor]] — where **Create** lands.
- [[products-categories]] — create-product category picker.
- [[apps-csv-import]] — backend for the CSV wizard launched here.
- [[apps-xml-import]] / [[apps-xml-sync]] — the other two Import-popup destinations.

## Open questions

None.
