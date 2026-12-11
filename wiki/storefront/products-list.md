---
type: storefront-page
route_name: products.list
route_path: /products
themes_using: [all]
tags: [storefront, products, catalogue, filters, listing]
created: 2026-06-08
updated: 2026-12-11
source_count: 3
---

# Storefront — Products listing (`/products`)

## Purpose

The `/products` page is the **whole-catalogue listing surface** — every active product in the store, filterable by category, vendor, brand-model, custom property, variant option, price range, "new", "sale", and "featured" flags, sortable by the merchant's configured sort options, and paginated.

`/products` shares the `products/list.tpl` template and the same listing pipeline with [[storefront-category]], [[tag]], [[storefront-vendor]], [[selection]], [[storefront-bundles-list]], and [[search]] — each just seeds a different filter scope.

The route carries the `robots:noindex` middleware — `/products` is excluded from search engines because a flat catalogue dump is poor SEO (category pages are the canonical landing targets).

## Aspect pages

- [[products-list-javascript]] — the JavaScript hooks, custom event and AJAX endpoints of the listing.
- [[products-list-card-buttons]] — the card's Buy button and Quick view per kind of product.

## URL & route

- **Route name**: `products.list`
- **Route path**: `/products`
- **Middleware**: `robots:noindex` (the page emits `X-Robots-Tag: noindex`).
- **Search redirect**: a request with `?search=...` 301-redirects to `/search?query=...` — kept for legacy theme URLs.

Query-string filters (applied by the search-engine driver):

- `?page=N` — pagination page; `?order_by=<key>&order_direction=asc|desc` — the shopper's sort ([[design-module-product-filters-sorting]]); `?per_page=N` — page size override.
- `?categories=slug1,slug2`, `?vendors=...`, `?price_from=...`, `?price_to=...`, `?p_<property>=...`, `?v_<variant>=...`, `?new=1`, `?sale=1`, `?featured=1` — facet selections (verify exact param names per filter type).

## How it loads

1. Emits the products-list SEO meta (`sf.products.seo_title`, `sf.products.seo_description` with product count, `sf.products.seo_keywords`).
2. Runs the listing pipeline:
   - Reads the merchant's filter settings (which filters to display, per-page count, sort order, "show facet counts" toggle).
   - Asks the active **product-listing driver** (the search-engine abstraction — the search engine in the modern stack, the database in fallback mode) to paginate the catalogue with the active filters applied.
   - Hydrates the filter sidebar models for brand-model, categories, category-properties, vendors, price-ranges, sale, new, featured, and variants.
3. Renders `themes/<active-theme>/templates/products/list.tpl` via Smarty.

## What the customer sees

(Base `flair` theme.)

- **Breadcrumb** — "Home → Products"; the breadcrumb module is shared with category / vendor / tag pages and reflects whichever filter scope is active.
- **Page heading** — the products-or-bundles title (e.g., "Products"); arriving via a selection click shows the selection name instead.
- **Sub-category tile strip** — rendered only on [[storefront-category]] when the category has children; empty on `/products` proper.
- **Sidebar toggle** — `js-sidebar-toggler` button that opens/closes the filter sidebar on mobile and toggles the desktop sidebar between 9-col and 12-col layout; state persisted in a `sidebar` cookie (365 days).
- **Sort dropdown** (`.js-order-by-select`, `.js-order-by-link`) and **per-page dropdown** (`.js-per-page-by-select`, `.js-per-page-by-link`). On `/search` the sort dropdown is hidden unless Aura Search's **Show sort dropdown on the search results page** is on ([[search]]).
- **Filter sidebar** (left, col-md-3): brand-model filter (if the BrandModel app is installed and the filter is enabled), categories tree (arrow-collapse), vendors (collapsible "Show all"), category properties (checkboxes for list-type, slider for range-type), variants (radios / colour swatches / image swatches), "New" / "Sale" flags, and price range slider.
- **Product grid** (right, col-md-9 with sidebar open, col-md-12 closed) — tile per product, image srcset 300x300 (≥992px) / 600x600 (mobile). Tile images carry the theme's ribbons (New, Sale, discount, custom labels, and Smart UCF's red **0% лихва** when its 0% label is on and a promotional 0% offer applies; see [[smart-ucf-storefront]]).
- **The variant a tile shows** — with a variant filter ticked (**Цвят: Бял**), a product shows the matching variant's photo, even when its main image shows another.
- **Filter counts** — when shown, exact up to 5,000 products a value; above that an estimate, typically within a few per cent.
- **Pagination** — `.js-products-pagination`.

## Storefront behaviour

- **Filter, sort, and per-page changes trigger AJAX** — toggling a sidebar checkbox or changing a dropdown re-renders the product grid and filter sidebar in place, with no full page reload.
- **Pagination is AJAX-on-click** — the `js-products-pagination` element resolves to one of the `/ajax/*` endpoints below; the URL bar updates via `history.pushState` (verify).
- The loading state shows a `js-loading-products` spinner inside `js-product-list`; `js-products-container` is the swap target.
- **Sidebar collapse state is cookied** — `sidebar=open|closed` (365 days). **Sub-filter collapse state is cookied** per property — `products.list.filter.<name>=0|1`.

## JavaScript behaviour

The page's hook classes (sidebar toggler, sort / per-page dropdowns, pagination, product-tile actions), the `cc.filters.filters.after` event and the three AJAX endpoint trees are catalogued on [[products-list-javascript]].

## Customisations available to the merchant

| Behaviour | Where to configure |
|-----------|--------------------|
| Which filters appear, sort options offered, per-page choices | [[design-modules]] → Products filters module |
| Show / hide facet counts next to filter labels | [[design-modules]] → `show_facet_counts` |
| Products per row | Product Catalog Settings ([[design-module-product-filters]]) → `per_row` (desktop), `per_row_mobile` (phones) |
| Show "Quick view" button on tiles | Product Catalog Settings → `show_quick_view`, in every theme — [[products-list-card-buttons]] |
| Show "Buy" button on tiles | [[design-modules]] → `listing_show_buy` — what it does per product: [[products-list-card-buttons]] |
| Product card visuals (price / labels / etc.) | [[products-banners-labels]], [[design-theme-editor]] |
| SEO title / description for `/products` | Translation strings (`sf.products.seo_title` etc.) — not editable per-merchant |

## Theme variations

- `flair` is the base. Most child themes (`flair-*`, `motivation-*`, `summer*`, `jeans*`, another custom theme, `wonderland`, `zooland`, etc.) ship their own `products/list.tpl` with cosmetic differences (breadcrumb position, sidebar styling, masonry vs. uniform grid). Every theme must ship its own listing template.
- The `properties` and `jobs` themes have radically different listing UIs (facets specific to real-estate / jobs).
- See [[storefront-themes-catalog]] for the full catalogue.

## Known issues / by-design vs bug

- **By design**: `robots:noindex` hides `/products` from search engines; `?search=...` 301-redirects to `/search?query=...` (legacy theme URLs).
- **By design**: arriving via [[selection]] shows the selection name as the heading, but the URL stays on `/selection/{slug}` — the same template is reused.
- **By design**: filter counts show `0` next to checkboxes when the merchant disabled `show_facet_counts`.
- **By design (verify)**: the `sidebar` collapse-state cookie has a 365-day expiry — switching themes or clearing cookies resets the layout to the theme default.
- See [[storefront-known-issues]] for cross-page bugs.

## Related

- [[storefront-architecture]] — request lifecycle and three-tree AJAX contract.
- [[products-list-javascript]] — JavaScript hooks and AJAX endpoints of this page.
- [[storefront-themes-catalog]] — per-theme variations of `products/list.tpl`.
- Same template, different filter scope: [[storefront-category]], [[tag]], [[storefront-vendor]], [[selection]], [[storefront-bundles-list]], [[search]].
- [[product-detail]] — clicking a tile navigates here.
- [[storefront-cart]] — `js-add-to-cart` opens the cart drawer.
- [[design-modules]] — filter module, per-page, sort options.
- [[design-theme-editor]] — colours and typography.
- [[products-products]] — admin product list (what populates the storefront).
- [[products-categories]] — category tree; [[products-tags]], [[products-vendors]] — tag and vendor taxonomies.
- [[products-banners-labels]] — promotional labels on product tiles.
- [[headless-listing-filters]] — filters and counts on a headless (Nitrogen) storefront, labels, banners and campaigns included.
- [[storefront-known-issues]] — cross-storefront issue register.

## Open questions

- Exact param names for filter query strings (`?p_<slug>=`, `?v_<slug>=`, etc.) — to confirm against the search engine driver's URL conventions.
- Whether the `sidebar` cookie scope includes the path — i.e., does opening the sidebar on `/products` persist across to [[storefront-category]] pages too?
