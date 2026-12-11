---
type: feature
nav_path: "Products → Products → Editor"
route_name: products-edit
route_path: /admin/products/edit/:id
aliases: ["Product aside", "Product Statuses card", "Publish later", "Postponed publishing", "Active until", "Publish on specific date", "Create checkout link", "Checkout link", "Embed on a website", "Applied discounts", "Sort number", "Отложено публикуване на продукт", "Връзка за плащане на продукт"]
tags: [catalog, products, editor, aside, publishing, checkout-link]
plan_gates: ["products"]
created: 2026-11-17
updated: 2026-12-11
source_count: 4
---

> Part of [[products-editor]] (in [[products-products]]).

# Products — Editor: aside, header actions and windows

## Purpose

The right column of the product **Edit view** (the metadata controlling where and when the product surfaces), the header action menu, and the two windows opened from them: **Create a checkout link** and **Publish later**.

## Where to find it

Sidebar → Products → **Products** → click a product's name → right column and page header.

## What the merchant can do here

### Aside (right column)

- **Active and publish dates** (visible when set) — **Publish date** / **Active until** (set via the Publish later window).
- **Product Statuses** — **Published** switch (while on, **Postponed publishing** with a **Publish later** button), **Mark as new**, **Mark as featured**, **Hide from store**. When the plan's `hidden_products` limit is reached, **Hide from store** opens the plan-upgrade window and the switch goes back off.
- **Vendors** — pick a manufacturer; typing a new name offers to create it, as does **Add new vendor**.
- **Tags** — tag autocomplete; new tags are accepted, and a comma-separated paste adds several.
- **Smart Collections** — [[products-smart-collections]]: search to add the product to a collection, or **Create new collection**. Collections it joined by their rules carry a **By criteria** badge linking to the collections screen; the ones added by hand can be removed here.
- **Sort number** — counts only under **Ръчно сортиране**, in the saved direction ([[design-module-product-filters-sorting]]). A new product is saved with it blank; the platform assigns no number.
- **Applied discounts** (visible when any apply) — read-only — see Business rules.

### Header action menu

- **Duplicate** button — duplicates the product, shows *"Product duplicated successfully"* and opens the copy in a new tab. See [[products-known-issues]].
- **Preview** button (only when Published + not Draft) — opens the storefront `/product/<url_handle>` URL.
- Options dropdown (kebab): **Duplicate** (mobile only), **Embed on a website** (`/admin/buy-button/builder/<id>`, only when Published + not Draft), **Change log** (see [[products-change-log-link]]), **Create checkout link**.

### Checkout link modal

**Create checkout link** opens the **Create a checkout link** side window, listing every variant with its own `<host>/checkout-link/<variant_id>` deep link (clicking copies it); a product without variants shows one link. A variant not saved yet shows *"To generate a checkout link, you need to save your product first"*.

### Postponed publishing window — "Save and publish later"

While **Published** is on, the **Publish later** button opens a popup with two toggle + date-picker rows: **Publish on specific date** (saved as Draft, published automatically then) and **Active till** (auto-unpublishes then). Its **Save** saves the whole product straight away, and the dates then show on the **Active and publish dates** card. A date the server refuses reopens the popup with the error on the field. No background step switches the product: listings, search and the product page compare the two dates with the current time on each request, so the product appears or drops out from the minute set (a guest's cached page can lag — [[storefront-arch-caching-invalidation]]).

## Settings & fields

The main-area cards and the save bar are on [[products-editor]] and [[products-editor-save-and-validation]].

## Business rules

### Applied discounts card is read-only

The **Applied discounts** card lists the discounts applying now, each with a link, an **Amount** or **Percent** badge, its dates and *Visible to*. Discounts are created in the Discounts feature.

## Related

- [[products-editor]] — the editor's main area.
- [[products-editor-save-and-validation]] — save, validation, URL and image rules.
- [[products-products]] — hub.
- [[products-smart-collections]] / [[products-vendors]] — assigned / picked in the aside.
- [[products-change-log-link]] — Change log modal.
- [[design-module-product-filters-sorting]] — **Ръчно сортиране** and the sort direction.
- [[products-known-issues]] — Duplicate behaviour.

## Open questions

None.
