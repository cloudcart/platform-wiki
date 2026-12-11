---
type: feature
nav_path: "Products → Products → Bulk actions"
route_name: products-index
route_path: /admin/products
aliases: ["Product bulk actions", "Products mass tools", "Bulk publish products", "Bulk duplicate products", "Bulk change vendor", "Bulk tag products", "Масови действия върху продукти"]
tags: [catalog, products, bulk, mass-actions, list]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[products-products]]. See the hub for the other aspects (list view, editor, variants matrix, AI content, change log, known issues).

# Products — Bulk actions

## Purpose

The bulk-action menu on [[products-list-view]] lets the merchant operate on **many products at once** with a single API call — flipping flags, reassigning category / vendor, tagging, setting quantity, sorting, changing status, or deleting. Without bulk actions, large catalog rearrangements (e.g. *"hide every Draft from the storefront before Black Friday"*) would require row-by-row editing.

## Where to find it

[[products-list-view]] → multi-select rows via the leftmost checkbox column → the **Tools** button above the table, which stays disabled until a row is selected, opens the bulk actions. On a phone the same actions unfold as a list under the button.

The header checkbox selects the rows of the page on screen, so one run covers at most one page: up to 100 products with the largest page size (10, 15, 20, 25, 50 or 100 rows). A bigger change is run page by page.

## What the merchant can do here

### Bulk-action catalogue

| Action | What it does |
|--------|--------------|
| **Publish** | Sets all selected to published. If any has no category, opens the **Publish products** popup instead. See "No-category guards" below. |
| **Unpublish** | Sets all selected to unpublished. |
| **Duplicate** | Creates copies of all selected products. See "Bulk duplicate verified specifics" below. |
| **Mark as new** | Toggles the NEW badge ON. |
| **Remove marked as new** | Toggles the NEW badge OFF. |
| **Show in store** | Sets the Hidden flag OFF. |
| **Hide from store** | Sets the Hidden flag ON: the product leaves listings, search and category pages but still opens by its direct link ([[product-visibility]]). Hiding counts against the plan's hidden-products limit; when the selected visible products do not fit, the plan-upgrade window opens and nothing is hidden. |
| **Activate track quantity** | Turns on stock tracking. Opens a popup to set the starting quantity, which is written to **every variant** of each selected product — products that already track stock included, so their stock is replaced by the entered number. |
| **Deactivate track quantity** | Turns off stock tracking. |
| **Set product tags** | Opens a popup to assign tags to all selected. |
| **Change main category** | Opens a popup to set one main category on all selected. Only the main category changes: each product's additional (**Show also in**) categories are kept. |
| **Change vendor** | Opens a popup to reassign all selected to a different vendor. |
| **Sort number** | Opens a popup for one number, written unchanged to every selected product (they are not numbered in sequence). |
| **Change product status "Available"** | Opens a popup to set the in-stock status ([[products-statuses]]) on every selected product. |
| **Change product status "Out of stock"** | Same for the out-of-stock status, written only on products with stock tracking on. |
| **Delete** | Confirmation modal *"Are you are sure you want to delete? Caution: This action cannot be undone."* Permanent. See [[products-known-issues]] for the cascade. |

### Bulk-action sub-popup

Many bulk actions open a small popup that captures one value (buttons **Cancel** / **Save**), then apply it to all selected products at once:

| Bulk action type | Popup field |
|------------------|-------------|
| **Set product tags** | Multi-tag autocomplete, where new tags are accepted, + a comma-separated paste shortcut (paste `a,b,c` → 3 tags added at once). |
| **Change main category** | Popup **Category**: single-select category from autocomplete. |
| **Change vendor** | Popup **Vendor**: single-select vendor from autocomplete. |
| **Sort number** | Numeric input (min 0). |
| **Change product status "Available"** | Popup **Product status in stock**: single-select from all the store's statuses ([[products-statuses]]). |
| **Change product status "Out of stock"** | Popup **Product status out of stock**: the same list; it affects products with tracking on. |
| **Activate track quantity** | Popup **Activate tracking for selected products**: numeric quantity input. |
| **Publish** | No input — but shows a warning info-box (see below) and silently drops uncategorised products from the batch. |

A popup value is required: the status popups set a status but cannot clear one. A product's status is cleared on its own editor (the two status pickers of the Inventory card can be emptied).

On success a message names the change (for example *"Category has been updated successfully"*, *"Sort order has been updated successfully"*) and the popup closes. Sort number and track quantity update the rows on screen; after a category, vendor, tag or status change the rows are not redrawn until the list reloads.

### Prices

The Tools menu has no price action. One price for many variants is set with **Change price** on Products → Inventory ([[products-inventory-price-editing]]); mass price edits go through the [[apps-google-sheets]] round-trip.

## Settings & fields

### No-category guards (Publish only)

The **Publish** bulk action has special handling for products without a category, in the **Publish products** popup:

- If SOME selected products have no category → the popup shows a warning info-box *"Some of the products are with NO SELECTED CATEGORY, so they cannot be published via the mass tools!"* and silently drops the uncategorised products from the batch. The categorised ones publish normally.
- If ALL selected products lack a category → the popup blocks the action entirely with *"All of the products don't have selected category. You can not publish them via the mass tools"*, offering only **Close**. Assign a category first (editor or **Change main category**).

## Business rules

### Bulk duplicate — verified specifics

When duplicating a product (single via the editor's **Duplicate** button, or bulk via this menu):

- Copy's name and URL handle = the original's + `"-Copy"` (cut at 191 chars).
- Copy is set to **Draft** (`active = no`) — never auto-publishes.
- Copy carries `app_import = duplicate_product-<original-id>` — searchable via the [[products-list-view|Imported with]] filter to find or undo duplications.
- **Categories, tags, tabs (custom info sections), files, brand-model links, smart-collection memberships, and category-property values are all copied.**

### Per-action side-effects fire on every product touched

Each bulk action re-indexes every affected product for storefront search and fires the `product.updated` webhook for each. The storefront full-page cache is not cleared by a save; see the side-effects rule on [[products-products]].

### Moderator restrictions apply

A moderator with restricted access (per [[settings-staff]]) can only run bulk actions on products in their permitted categories.


## Related

- [[products-products]] — hub.
- [[products-list-view]] — where bulk-action multi-select lives.
- [[products-known-issues]] — bulk-delete cascade, hard-delete irreversibility.
- [[products-statuses]] — drives the Change-status bulk popups.
- [[products-categories]] — drives Change-main-category.
- [[products-vendors]] — drives Change-vendor.
- [[settings-hooks]] — `product.updated` webhook fired per touched product.
- [[settings-staff]] — moderator restrictions that scope the visible (and therefore selectable) products.

## Open questions

None.
