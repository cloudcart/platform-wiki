---
type: feature
nav_path: "Design → Modules → Products → Product showcase"
route_name: admin.storefront.widget
route_path: /admin/storefront/widgets/showcaseProducts
aliases: ["Product showcase on mobile", "Product showcase slider", "Showcase products per row on phone", "Showcase card price and Buy button", "Витрина с продукти на мобилен", "Продукти на ред", "Покажи като слайдер"]
tags: [design, modules, products, showcase, homepage, mobile, slider]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 2
---

# Product showcase — how the row is displayed

> Part of [[design-module-product-showcase]] (in [[design-modules-products]]). The fields and the product source are on that page.

## Purpose

How a **Product showcase** row (**Витрина с продукти**) looks on the storefront: what each product card shows, how many products a row shows on phones, how slider mode behaves, and which fields and instances each theme has.

## Where to find it

Sidebar → **Design** → **Modules** → **Products** tab → the showcase card (for example **Products Showcase - First Row**), or the showcase block's settings panel on a Dynamic page in the page builder. Card switches for price and Buy button: **Product Catalog Settings** on the same tab ([[design-module-product-filters]]).

## What the merchant can do here

- Set **Продукти на ред** (*Products per row*) and switch **Покажи като слайдер** (*Enable carousel*) on the showcase card.
- Set the phone column count and the card switches on Product Catalog Settings; they apply to showcase rows too.

## Settings & fields

| Control | Where | Effect on the row |
|---|---|---|
| **Продукти на ред** | showcase card | Products per row on wide screens; products visible at once in slider mode |
| **Покажи като слайдер** | showcase card | Carousel instead of a grid |
| **Позиция на стрелките** — **Горе** / **Център** | showcase card | Where the slider arrows sit |
| **Продукти на ред за мобилна версия** (1 or 2, default 1) | Product Catalog Settings | Products per row on phones |
| Card switches (price, Buy button, wishlist, compare, quick view) | Product Catalog Settings | What each card shows |

## Business rules

### What each card shows

The row uses the same product card as the theme's listing pages, so the card switches of Product Catalog Settings ([[design-module-product-filters]]) apply: price, Buy button, wishlist, compare and quick view show or hide here as they do on category pages. The showcase has no card switches of its own. A one-product row on a Dynamic page shows the same card.

### Rows on phones

On the Motivation themes a grid row (slider off) follows **Продукти на ред** on wider screens; on phones under 480 px it shows the **Продукти на ред за мобилна версия** value of Product Catalog Settings (1 or 2, default 1), the same as listing pages.

### Slider mode

With **Покажи като слайдер** on (Motivation themes), **Продукти на ред** is the number of products visible at once on wide screens; up to 1199 px wide 3 show, up to 767 px 2, and under 480 px the mobile per-row value. Previous / next arrows always show, at the top or the centre as set; there are no pagination dots and no switch to hide the arrows. One arrow click moves the row by one product, and it does not loop.

### Fields and instances per theme

Core fields are on every theme that ships a showcase row: `enabled`, `enable_slider`, `title`, `products`, `per_row`, `order_by`, `order_direction`, `new`, `sale`, `filter`, `filter_value`, `type`, `arrows_position`. Theme-dependent fields: `space_between` / `space_between_mobile` (a theme that ships it and a few modern themes), `color` / `icon` (themes with decorated section headers), and the `featured` filter (some legacy themes omit it).

Instance count also varies: a theme that ships it has four numbered rows (`showcaseProductsFirst`–`showcaseProductsFourth`) plus a `Promotions` instance; `delicious` and `happydreams` usually have two (`showcaseProducts1`, `showcaseProducts2`); many older themes have one (`showcaseProducts`).

## Related

- [[design-module-product-showcase]] — the module, its fields and sources.
- [[design-modules-products]] — hub.
- [[design-module-product-filters]] — Product Catalog Settings: mobile per-row value and card switches.
- [[design-module-product-related]] — the related-products carousel on the product page.
- [[home]] — the homepage rows.

## Open questions

- Phone behaviour on themes outside the Motivation family (`flair`, a theme that ships it) is drawn by each theme's own styles.
