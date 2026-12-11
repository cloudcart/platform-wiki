---
type: feature
nav_path: "Design → Modules → Products → Category showcase"
route_name: admin.storefront.widget
route_path: /admin/storefront/widgets/showcaseCategories
aliases: ["Category showcase module", "showcaseCategories module", "showcaseCategory module", "product.showcase category", "Витрина с категории", "Category tile row"]
tags: [design, modules, products, category, showcase]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

# Product module — Category showcase (`product.showcase` with `type=category`)

> Part of [[design-modules-products]]. See the category page for the other product modules.

## Purpose

The **Category showcase** module (type `product.showcase`, instance name typically `showcaseCategories` or `showcaseCategory`) renders a row of category tiles (category image + name) that link to the category listing pages. Used on the homepage to direct shoppers into curated top-level categories. Visually a sister to [[design-module-product-showcase-brand]] — same module type, just `type=category`.

## Where to find it

Sidebar → **Design** → **Modules** → **Products** tab — card labelled **"Category showcase"** or theme-specific equivalent.

Edit-panel URL: `/admin/storefront/widgets/{instance-name}` (e.g., `/admin/storefront/widgets/showcaseCategories`).

Renders as a homepage row (or theme-placed slot). Category IMAGE comes from the category record — see [[products-categories]].

## What the merchant can do here

- Master enable / disable toggle.
- Header text for the row.
- Toggle whether each tile shows the category NAME.
- Toggle whether each tile shows the category short DESCRIPTION.
- Pick the categories to surface (multi-select tree picker; the tile order comes from the categories, see Business rules).
- Toggle slider mode with arrows / pagination indicators.
- Pick arrow position (top / center).
- Pick tiles per row (1-12).

## What the merchant cannot do here

- Cannot pick more than 40 categories in a single showcase (`_max_filter_value_items = 40`).
- Cannot upload tile-specific images — the category's stored image is what renders. Edit the image on the category record in [[products-categories]].
- Cannot mix categories and vendors — `type=category` is fixed for this instance.
- Cannot exceed 12 tiles per row.
- Cannot pick non-existing categories — save validates existence.

## Settings & fields

Card label: **Витрина с категории** (*Category Showcase*). Field labels: Bulgarian admin / English admin.

| Label | Key | Default | Rules |
|---|---|---|---|
| on/off switch | `enabled` | on | Master on/off |
| **Заглавие на витрината** / *Title* | `header` | empty | 0-100 characters; row heading |
| **Вид** / *Type* — **Продуктова категория** / **Производител** | `type` | category | Fixed by the theme for this card |
| **Категории/Марки** / *Items* | `showcase` | empty | Category tree picker, up to 40; each must still exist |
| **Елементи на ред** / *Items per row* | `per_row` | 3 | 1-12 |
| **Показвай име** / *Show name* (box **Опции на елементите**) | `show_name` | on | Category name on each tile |
| **Показвай описание** / *Show description* | `show_description` | on | Category short description |
| **Покажи като слайдер** / *Enable carousel* (box *Slider Options*) | `enable_slider` | off | Carousel layout |
| **Позволи стрелки** / *Enable arrows* | `enable_arrows` | on | Slider arrows |
| **Позволи индикатор** / *Enable pagination* | `enable_pagination` | off | Slider dots |
| **Позиция на стрелките** — **Горе** / **Център** | `arrows_position` | **Горе** | Slider arrows position |

### Validation strings

| Scenario | Message |
|----------|---------|
| Save success | *"Widget successfully edited"* |
| Reset success | *"Widget successfully reset"* |
| Picked > 40 categories | *"More than {count} categories"* (i18n key `module.product.showcase.err.more_than_20_categories`) |
| Picked an unknown category ID | *"One or more categories no longer exist."* |
| `per_row` out of 1-12 | Field-level integer-range error |
| `header` longer than 100 chars | Field-level char-range error |

## All themes vs theme-specific

| Setting | All themes | Theme-specific notes |
|---------|-----------|----------------------|
| Core fields | yes | Universal across themes that ship a category-showcase slot |
| Number of category showcase instances | varies | Usually one (`showcaseCategories`); some themes ship sub-rows |
| Tile styling (image / overlay / hover) | theme | All theme-styled |

## Business rules

### Tile content comes from the category record

Each tile renders the category's stored IMAGE + name + (optional) short description. To change a tile, edit the category record in [[products-categories]] — the module just lays them out.

### Tiles follow the category order, not the picker order

The tiles are ordered by each category's own position number, ascending, across all picked categories. The order in which categories were picked or dragged in the picker is not used (the brand showcase, by contrast, keeps its picker order — [[design-module-product-showcase-brand]]). That number is the category's place among its siblings on the Categories **Organize** tab ([[products-categories-list-organize]]) and restarts at 1 under every parent. So tiles of two top-level categories follow their Organize order, but picked categories from different parents interleave: the first child of each parent comes before any second child. To change the tile order, reorder the categories on the Organize tab.

### Also a Page Builder block

The same showcase is offered as a block in the Page Builder ([[design-modules-page-builder]]), for example on a page set as the home page. The block opens the same settings panel, **Показвай име** included, and orders its tiles the same way.

### Cap at 40 categories

Hard-cap is 40. Picking more triggers the validation error. For deep navigation, link to category listing pages from elsewhere ([[design-navigation]]) rather than cramming.

### Empty showcase + enabled = renders placeholder

When `enabled=on` AND `showcase=[]`, the module renders default-content placeholder tiles ("Category title", "Category description" with stock images) so the merchant can see where the row will appear.

### Slider mode and phones

With the slider on, **Елементи на ред** tiles show at once on wide screens; up to 1199 px wide 3 show, up to 767 px 2, and up to 379 px 1. The slider advances by itself every 5 seconds and one arrow click moves it by one tile. With the slider off, the theme's own styles set the phone layout; the card has no separate phone value.

### Cache invalidation on save / reset

Standard — save / reset bump the per-site cache key.

## Related

- [[design-modules-products]] — hub.
- [[products-categories]] — category records supplying tile images.
- [[design-module-product-showcase-brand]] — same module TYPE with `type=vendor` for brand tiles.
- [[design-module-product-showcase]] — separate module for product rows.

## How it works (verified against backend)

### Save pipeline

`enable_slider` cast to 0/1. `showcase` exploded from CSV if string. Cap at 40 enforced by `_max_filter_value_items`. Existence validated via the platform code for `type=category`. Empty + enabled renders placeholder.

### Category query

the platform code — orders by the category natural `order` column.

### Template dispatch

`enable_slider=on` → the platform code (or global fallback). Off → the platform code.

## Open questions

- 📡 **Nested categories.** Whether the picker allows sub-categories and how nested tiles render — verify per-theme.
