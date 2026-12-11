---
type: feature
nav_path: "Design → Modules → Products → Product Catalog Settings"
route_name: admin.storefront.widget
route_path: /admin/storefront/widgets/filters
aliases: ["Product Catalog Settings module", "Filters module", "filters module", "product.filters", "Product listing settings", "Catalog module", "Модул настройки на продуктов каталог", "Настройки на продуктов каталог", "Модул филтри"]
tags: [design, modules, products, catalog, filters]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

# Product module — Product Catalog Settings (`filters`)

> Part of [[design-modules-products]]. See the hub for the other product modules.

## Purpose

The **Product Catalog Settings** card (*Настройки на продуктов каталог*, instance `filters`, type `product.filters`) sets every product-listing page of the storefront: category, search, vendor, smart-collection and wishlist pages. It controls per-page count, products per row, sorting ([[design-module-product-filters-sorting]]; its default sort is not applied to search results, which follow relevance — [[search]]), the filter sidebar ([[design-module-product-filters-sidebar]]), price ranges, card visuals and out-of-stock handling ([[design-module-product-filters-out-of-stock]]). There is no per-page override.

## Where to find it

Sidebar → **Design** → **Modules** → **Products** tab → card labelled **"Product Catalog Settings"** (instance `filters`, type `product.filters`). Edit-panel URL: `/admin/storefront/widgets/filters`.

It drives the layout and filter sidebar of every product-listing page: `/category/...`, `/vendor/...`, `/search`, `/selection/...` (smart collections), `/wishlist`.

## What the merchant can do here

- Set products per page, the per-page options, and products per row on desktop and mobile.
- Set the default sort and the shopper's sort options — [[design-module-product-filters-sorting]].
- Choose the filter blocks — [[design-module-product-filters-sidebar]]. Define price ranges, or the slider step in slider mode.
- Toggle card elements (wishlist, compare, buy, price, quick view, badges) and out-of-stock handling; on new themes, the card template and its extras.

The same settings apply to all listings; a page of its own needs a Dynamic page ([[marketing-landing-pages]]).

## Settings & fields

| Setting key | Default | Allowed values / range | Notes |
|---|---|---|---|
| `per_row` | `3` | 1-5 | **Products per row** (*Продукти на ред*), desktop |
| `per_row_mobile` | `1` | 1-2 | **Products per row for mobile** (*Продукти на ред за мобилна версия*), screens narrower than 480 px |
| `per_page` | `15` | int 2-100 | Default; must be present in `per_page_options` |
| `per_page_options` | `[15, 30, 50]` | 2-10 entries, each 2-100 | Per-page picker options |
| `order_by` | `id` | one of the ticked `order_by_options` | Default sort — [[design-module-product-filters-sorting]] |
| `order_by_options` | all six | the six admin options | Sort options shown to the customer |
| `order_direction` | `asc` | `asc`, `desc` | Default direction |
| `products_price_ranges` | `[]` | 1-2 rows of `{from,to}` (verify) | Price-range chips (when NOT in slider mode) |
| `price_range_step` | — | positive int | Slider step (only with `mode: range_slider`) |
| `hide_sale` | `false` | on / off | Hide the SALE badge |
| `hide_featured` | `false` | on / off | Hide the FEATURED badge |
| `filters_options` | theme's list | 0-20 filter keys | Filter blocks in the sidebar — [[design-module-product-filters-sidebar]] |
| `listing_show_compare` | `true` | on / off | Compare icon on the card |
| `listing_show_wishlist` | `true` | on / off | Wishlist heart icon on the card |
| `listing_show_buy` | `true` | on / off | **Show "Add to cart" button** (BG: *Показване на бутон "Купи"*), [[products-list-card-buttons]] |
| `listing_show_price` | `true` | on / off | Card price |
| `show_quick_view` | `true` | on / off | **Show "Quick view" button** (BG: *Показване на "Бърз преглед"*) |
| `enable_category_properties` | `false` | on / off | **Показване на характеристики по категории**: characteristics on product cards |
| `category_properties_limit` | `3` | 0-100000 | **Брой характеристики по категории** (hidden field) |
| `show_short_description` | `false` | on / off | Short description on the card |
| `show_out_of_stock_products` | see Business rules | on / off | Include products that cannot be bought |
| `mark_out_of_stock_products` | `false` | on / off | Show OUT-OF-STOCK badge (when above is on) |
| `order_latest_out_of_stock` | `false` | on / off | Push out-of-stock products to the END |
| `list` | `lists/list-one.tpl` | theme-defined | **Позиция на филтрите**: Ляво / Отгоре / Дясно |
| `list_class` | `_list-one` | `_list-one`, `_list-two`, `_list-horizontal` | Card-template class |
| `list_horizontal_size` | `_list-horizontal-normal` | `_list-horizontal-small`, `_list-horizontal-normal`, `_list-horizontal-large` | Only when `list_class=_list-horizontal` |
| `second_image_show` | `false` | on / off | Swap to the second image on hover |
| `manufacturer_logo_show` | `false` | on / off | Brand-logo overlay on the card |
| `color_product_variants` | `[]` | colour parameter IDs | Colour variants to surface on the card |
| `variants` | `false` | on / off | Variant pickers on the card |
| `filters_sort_numbers` | `{sort:1, brand_model:2, categories:3, vendors:4, new:5, price_ranges:6, category_properties:7, variants:8}` | int per filter key | Per-filter sort order in the sidebar |
| `show_facet_counts` | `false` | on / off | Count next to each facet ("Red (12)") |

### Validation strings the merchant may see

Save / Reset messages are the shared module ones ([[design-modules-products]]). An out-of-range number, a wrong count of per-page options or a value outside a field's list gets a field-level error.

### Which fields appear depends on the theme

The core fields (everything except the rows below) render on every theme with a listing page. These render **only on new themes**: `per_row_mobile`, `list`, `list_class`, `list_horizontal_size`, `second_image_show`, `manufacturer_logo_show`, `color_product_variants`, `variants`, `filters_sort_numbers`, `show_facet_counts`. `enable_category_properties` shows only on themes whose listing loads characteristics with the products; built-in themes do not print them on cards, and the sidebar facets do not depend on it ([[design-module-product-filters-sidebar]]). `price_range_step` appears only with `mode: range_slider` (see Business rules).

The new themes are Knowledge Freedom, Jobs and the Motivation family; all other themes (Zora, Themex, Echappe, Amber and the rest) expose only the core fields. On the new themes the mobile count applies below 480 px screen width; wider screens use the theme's own responsive columns up to the desktop count.

## Business rules

### `per_page` must be inside `per_page_options`

The default `per_page` must be one of the values in `per_page_options`; replacing the options with `9`, `18`, `36` while `per_page` is `15` makes the save ask for an allowed value.

### Price ranges OR slider step — never both

When the theme sets `"mode": "range_slider"` for the `filters` instance, the form shows `price_range_step` and hides `products_price_ranges`; otherwise it shows the price-ranges repeater. The mode is theme-controlled — not switchable from this form.

### Save and Reset

Guests see the change within 20 minutes ([[storefront-arch-caching-invalidation]]). Reset re-publishes the defaults.

### Out-of-stock handling

The three out-of-stock switches (hide, mark, push to the end), what counts as "cannot be bought", and the switch's state on a store that never saved this card: [[design-module-product-filters-out-of-stock]].

## Related

- [[design-modules-products]] — hub.
- [[design-module-product-filters-sorting]] / [[design-module-product-filters-sidebar]] / [[design-module-product-filters-out-of-stock]] — sorting; the filter sidebar; out-of-stock handling.
- [[design-themes]] — theme controls which fields render here.
- [[products-products]] — products that flow into the listings.
- [[products-categories]] — category pages this drives.
- [[products-smart-collections]] — smart-collection pages this drives.
- [[marketing-landing-pages]] — Dynamic pages for per-page overrides.

## Open questions

- 📡 **`color_product_variants` source.** The select pulls from colour-flagged parameter values — confirm the exact list on a real store.
