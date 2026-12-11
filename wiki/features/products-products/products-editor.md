---
type: feature
nav_path: "Products → Products → Editor"
route_name: products-edit
route_path: /admin/products/edit/:id
aliases: ["Product editor", "Edit product", "Product edit form", "Edit page", "Product details page", "Product Statuses card", "Show also in", "Applied discounts", "Publish later", "Extend functionality by", "Add new tab", "Редактор на продукт", "Редактиране на продукт"]
tags: [catalog, products, editor, form, details]
plan_gates: ["products"]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[products-products]]. See the hub for the other aspects (list view, variants, bulk actions, etc.).

# Products — Editor

## Purpose

The single-product **Edit view** is a two-column form — the structural data the merchant writes in the main area, plus the metadata controlling where and when it surfaces in the aside. Route `products-edit`, at `/admin/products/edit/:id`. The page title is the product's name with its first image beside it, and a **Draft** badge while it is a draft.

## Where to find it

- From [[products-list-view]] — click a product's name.
- From the create-product popup — after Create, auto-navigated here with `?new=true`.
- From other admin screens that link to a product.

## Aspect pages

- [[products-editor-aside-and-actions]] — the aside cards (dates, Product Statuses, vendors, tags, smart collections, sort number, applied discounts), the header actions, the checkout-link and Publish later windows.
- [[products-editor-save-and-validation]] — the save bar and what Published does, validation messages, URL handle and storefront URL rules, image upload limits, the automatic default variant.

## What the merchant can do here

### Main area sections

- **Details** — **Product title** and a rich-text editor with a row of tabs: **Description** (can be renamed), **Files** (files shown on the product page), and extra tabs from **Add new tab**, which can be renamed (name up to 191 characters), removed and dragged into order; there is no limit on the number of tabs. The Description tab holds the product's description, which the Google Sheets **Description** column also writes ([[apps-google-sheets-download]]); the extra tabs are not filled by a bulk action, CSV or Google Sheets column — the [[apps-xml-import]] can (its **Tab name** / **Tab description** fields), **Duplicate** copies them, and the Admin GraphQL API adds one tab per call. The Description and tab editor is TinyMCE: Enter starts a new paragraph, Shift+Enter a line break; the toolbar holds undo / redo, paragraph and heading styles, font and size, bold, italic, underline, strikethrough, quote, alignment, lists, link, image (inserted inline, then resizable), table, video, line height, text and background colour, **Clear formatting**, the HTML **Source code** view, page break, anchor and full screen. **Add short description** reveals the **Short description** editor. The AI bar sits under the editors — see [[products-ai-content]].
- **Media** — image gallery: drag to reorder, first image is the thumbnail. **Add image**, **Add video** (one YouTube link per product: [[products-editor-video]]) and **Add 360° image** (up to 36 images; one per product). Selecting images enables **Tools**: **Set as primary** (one image) and **Delete**. Dropping more than 36 images keeps the first 36, with *"You can upload up to 36 images only!"*
- **Product setup** (digital products) — the download files or the pages, with pricing and inventory. See [[products-digital]].
- **Product type settings** (other products) — the **Simple Product** / **Product with variants** toggle, **Pricing**, the variants and the **Inventory** card. See [[products-variants-matrix]] and [[products-variants-options]].
- **Categories** — the main category, picked from a flat, searchable list (no tree view) where each entry shows its full path, `Parent > Child`, in creation order (verify); typing matches any part of the path, so a parent's name also lists its subcategories. With **Create new category** and *Edit "<name>" category*, both opening a category window (a category's Metafields card is on the window from [[products-categories]]). **Show also in**: up to 5 additional categories, one picker each (**Add additional category** adds the next), where the product appears on the storefront; a category picked twice among them is saved once. Discounts, widgets and automated selections go by the main category only. Below, the category properties of the **main** category from [[products-property]] (additional categories bring none), with **Manage category properties** and **Create new property**. **Manage category properties** opens only when the main category already has properties; otherwise it is greyed and a click points to **Create new property**.
- **Metafields** — right below Categories: the pinned definitions in order, then *Show all*, saved with the page's save bar. See [[metafields-definitions]].
- **Brand and model** (Brand-Model app) — models related to the product, with **Add new brand** and **Add new model**.
- **Suppliers** (Suppliers app) — *"Link suppliers to this product and compare the supplier price to the one in your store."*, with **Add supplier to this product**.
- **Imos3d** (Imos3d app) — **Catalogue**, **Product**, **indFile**.
- **SEO Configuration** — collapsible Google preview with title, description, URL handle (default `/product/<slug>`), and the AI bar.
- **Linked products** — manual cross-sell list of published products (see Business rules).
- **Extend functionality by:** — apps not yet installed (see Business rules).

### Aside, header actions and windows

The right column holds **Active and publish dates**, **Product Statuses** (Published, Mark as new, Mark as featured, Hide from store), **Vendors**, **Tags**, **Smart Collections**, **Sort number** and the read-only **Applied discounts**; the header carries **Duplicate**, **Preview** and the options menu (**Embed on a website**, **Change log**, **Create checkout link**). Full detail on [[products-editor-aside-and-actions]].

### What the merchant CANNOT do here

Edit several products at once (use [[products-bulk-actions]]); drag-reorder a category page (**Sort number** drives it); create a discount (**Applied discounts** is read-only); or give the product its own tax class or VAT rate — there is no such field, VAT follows the store's tax rules, which can differ by main category ([[settings-taxes-overrides]]).

## Settings & fields

The bottom bar's **Save and publish** commits in one action, and the **Published** switch decides whether the save publishes. Validation messages, URL handle and storefront URL rules, image upload limits and the automatic default variant are on [[products-editor-save-and-validation]].

## Business rules

### Linked products are NOT auto-derived

The Linked products list is picked by hand from published products; nothing is suggested. Each row has a **Two way connection** switch (on when added), a drag handle for the order, and a remove action (*"Remove linked product?"*).

### "Extend functionality by:" — apps that add cards

This card lists the apps from this set that the store doesn't have yet: Product Reviews, Suppliers, Brand-Model, Imos3d, Grocery store and Membership. **Install app** installs one, after checkout if it is paid, and the page scrolls to the card it adds. Installed apps add their cards to the page, marked **Extended**. See [[apps]].

## Related

- [[products-products]] — hub.
- [[products-editor-aside-and-actions]] — aside cards, header actions, checkout-link and Publish later windows.
- [[products-editor-save-and-validation]] — save, validation, URL and image rules.
- [[products-variants-matrix]] — **Product type settings**, the per-SKU window and the Inventory card (with the **Not for parcel lockers** switch, [[shipping-provider-mech-locker-fit]]).
- [[products-ai-content]] — the AI bar and its side panel.
- [[products-change-log-link]] — Change log modal.
- [[products-categories]] — Categories + category-property mapping.
- [[products-property]] — category-bound properties.
- [[products-smart-collections]] / [[products-vendors]] — assigned / picked in the aside.
- [[products-variants-options]] — variant parameter / option screen.
- [[products-digital]] — the **Product setup** card.
- [[metafields-definitions]] — the **Metafields** card.
- [[products-statuses]] — Inventory card.
- [[settings-cart]] — `order_status_for_quantity_decrease`, `product_threshold` (drive the stock-tracking guards).
- [[apps]] — install / re-install for the apps on **Extend functionality by:**.

## Open questions

None.
