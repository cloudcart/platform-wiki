---
type: feature
nav_path: "Design → Modules → Products → Product showcase"
route_name: admin.storefront.widget
route_path: /admin/storefront/widgets/showcaseProducts
aliases: ["Product showcase module", "showcaseProducts module", "product.productShowcase", "Homepage product row", "Витрина с продукти", "Promotions row", "Best sellers row", "Заглавие на витрината", "Продукти на ред", "Покажи като слайдер", "Позиция на стрелките"]
tags: [design, modules, products, showcase, homepage]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

# Product module — Product showcase (`product.productShowcase`)

> Part of [[design-modules-products]]. See the category page for the other product modules.

## Purpose

The **Product showcase** module (type `product.productShowcase`) renders a horizontal row of products on the homepage, on a page-builder Dynamic page, or wherever the theme has placed the slot. Instance names are theme-declared (e.g. `showcaseProducts`, `showcaseProductsFirst`–`showcaseProductsFourth`, `showcaseBestSellersProducts`, `Promotions`). It is the workhorse for "Featured", "New arrivals", "Bestsellers" and "Promotions" strips — it decides what products appear in each homepage row.

## Where to find it

Sidebar → **Design** → **Modules** → **Products** tab. Each named instance appears as its own card; the display name is the theme-declared label (e.g. **"Products Showcase - First Row"**, **"Promotions"**).

Edit-panel URL: `/admin/storefront/widgets/{instance-name}` (e.g. `/admin/storefront/widgets/showcaseBestSellersProducts`).

Position on the storefront is theme-controlled — typically the first numbered variant renders highest and later variants stack below.

## What the merchant can do here

- Title the row.
- Pick a product source — all products, category, vendor, hand-picked list, tag list, or a Smart Collection.
- Filter the source by the **New**, **Sale**, **Featured** flags (independent toggles), and by product type (all, physically, digital, bundle).
- Set how many products to fetch and how many per row.
- Switch the row to a slider (carousel) and pick arrow position (top / center).
- Set spacing between cards on desktop and mobile, and a color and icon for the section header (theme-dependent).
- Sort by id, name, or random, and pick the direction.
- Save / Reset / Cancel.

## What the merchant cannot do here

- Fetch more than 96 products in one showcase, or show more than 6 per row.
- Mix several sources in one row: `filter` takes one source. Two rows need two instances.

## Settings & fields

Labels: Bulgarian admin / English admin. The page-builder block uses the same form.

| Label | Key | Default | Rules |
|---|---|---|---|
| on/off switch | `enabled` | on | Master on/off |
| **Заглавие на витрината** / *Title* | `title` | empty | 0-100 characters; heading above the row |
| **Брой на продукти** / *Products count* | `products` | 4 | 1-96 |
| **Продукти на ред** / *Products per row* | `per_row` | 3 | 1-6; phones: see [[design-module-product-showcase-display]] |
| **Покажи като слайдер** / *Enable carousel* | `enable_slider` | off | Carousel instead of a grid |
| **Позиция на стрелките** / *Arrows Position* — **Горе** / **Център** | `arrows_position` | **Горе** | Slider only |
| **Подреди по** / *Order by* — **Подреди по дата**, **Подреди по име**, **Подреди по случаен принцип** | `order_by` | date | |
| **Посока на подредба** / *Order direction* | `order_direction` | descending | Hidden for random order |
| **Нови продукти** / *New* | `new` | both | yes / no / both |
| **На разпродажба** / *Sale* | `sale` | both | yes: only products with an active discount for the visitor's customer group; no: only without one ([[product-entity-business-rules]]) |
| **Препоръчан** / *Featured* | `featured` | — | yes / no / both; not on every theme |
| **Филтри** / *Filters* — **Всички**, **Филтрирай по категория**, **Филтрирай по производител**, **Филтрирай по продукт**, **Филтрирай по таг**, Smart Collection | `filter` | **Всички** | Product source |
| **Избери продуктови категории** / **Избери марки** / **Избери продукти** / **Избери тагове** | `filter_value` | empty | Required when the source is not **Всички**; every pick must still exist |
| **Вид** / *Type* — **Физически**, **Дигитален**, **Пакет** | `type` | all | Product type |
| **Разстояние между продуктите в слайдера в px** (and **… за мобилна версия в px**) | `space_between`, `space_between_mobile` | 0 | 0-40; some themes |
| **Изберете цвят за иконата**, **Избери икона за витрината** | `color`, `icon` | empty | Themes with decorated section headers |

### Validation strings

| Scenario | Message |
|----------|---------|
| Save success | *"Widget successfully edited"* |
| Reset success | *"Widget successfully reset"* |
| Save with `filter=category` and empty `filter_value` | *"Value is required."* |
| Save with `filter=product` and an unknown product ID | *"One or more products no longer exist."* |
| Save with `filter=vendor` and an unknown vendor ID | *"One or more vendors no longer exist."* |
| Save with `filter=tag` and an unknown tag | *"One or more tags no longer exist."* |
| Save with `filter=selection` and a deleted Smart Collection | *"Some product no longer exists."* |

## Business rules

How the row looks on the storefront — the card contents, phones, slider mode and which themes have which fields — is on [[design-module-product-showcase-display]].


### The row is fetched live on every visit

The list is rebuilt from the configured source each time the page is rendered (guests may get a cached page, see below), so new matching products appear without editing the row.

### Hand-picked order is preserved

When `filter=product`, the row renders in exactly the order of the chosen IDs — drag-reorder the autocomplete to control the sequence.

### Reset is per-instance

Each instance has its own saved settings. Reset clears one instance without touching the others. (Unlike `productsRelated`, this module does NOT share settings across instances.)

### Cache invalidation on save / reset

Save and Reset apply the new layout to pages rendered afterwards; guests may get a cached page for up to 20 minutes ([[storefront-arch-caching-invalidation]]).

### Bundle filter is independent of "in bundles" module

Setting `type=bundle` shows only bundle-type products in the row. This is DIFFERENT from [[design-module-product-in-bundles]], which shows the bundles that contain a specific product on the product detail page, and from the bundle-only [[design-module-product-bundle-showcase]] variant. For a related-products row on product detail (different fields), see [[design-module-product-related]].

### Smart Collection is the most powerful source

`filter=selection` reads from [[products-smart-collections]] — define a rule-based product set there once, then surface it as a homepage row without picking products. The row reads the collection's stored product list for the visitor's customer group; the rules are not evaluated on page load. New matching products appear once the collection's list is refreshed ([[smart-collection-entity-evaluation]]).

## Related

- [[design-modules-products]] — hub.
- [[design-module-product-showcase-display]] — cards, phones, slider, per-theme fields.
- [[products-smart-collections]] — source for `filter=selection`.
- [[products-products]] — products that the row surfaces.
- [[products-categories]] — source for `filter=category`.
- [[products-vendors]] — source for `filter=vendor`.
- [[products-tags]] — source for `filter=tag`.
- [[marketing-landing-pages]] — page-builder uses the same module for Dynamic pages.

## Open questions

- 📡 **`featured` field availability per theme.** The field is allowed but only rendered on some themes — a per-theme audit would confirm.
- 📡 **`icon` source.** The image picker pulls from store assets — confirm whether it allows external URLs.
