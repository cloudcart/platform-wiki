---
type: storefront-page
route_name: products.list
route_path: /products
themes_using: [all]
aliases: ["Products listing JavaScript", "Listing AJAX endpoints", "Filter sidebar hooks", "js-products-pagination", "filters-ts"]
tags: [storefront, products, catalogue, listing, javascript, ajax]
created: 2026-11-17
updated: 2026-11-18
source_count: 3
---

> Part of [[products-list]]. See the hub for the route, what the customer sees, customisations and known issues.

# Storefront — Products listing: JavaScript hooks and AJAX

## Purpose

The JavaScript hook classes, custom events and AJAX endpoints behind the `/products` listing (and the pages sharing its template). The visible page is described on [[products-list]].

## URL & route

`products.list` — `/products`; the AJAX endpoints below are separate routes. See [[products-list]].

## How it loads

The page loads server-side as described on [[products-list]]; the hooks below then drive in-place updates.

## What the customer sees

See [[products-list]].

## Storefront behaviour

Filter, sort, per-page and pagination changes swap the grid and sidebar in place without a full reload — see [[products-list]].

## JavaScript behaviour

Hooks on this page:

| Hook | Purpose |
|------|---------|
| `.js-sidebar-toggler` | Opens / closes the filter sidebar; toggles desktop col widths via `js-products-box`; persists state to `sidebar` cookie. |
| `.js-sidebar` | The sidebar container — gets `open` / `mobile-open` classes. |
| `.js-sidebar-buttons` | The mobile open / close button row inside the sidebar. |
| `.js-sidebar-ajax` | The container the filter-state AJAX response replaces. |
| `.js-sidebar-list-collapsing`, `.js-sidebar-list-all` | "Show all" collapse for long vendor lists. |
| `.js-products-box` | The main column — width swaps between `col-md-9` and `col-md-12`. |
| `.js-product-list` | Wrapper for the product grid + loader. |
| `.js-loading-products` | Spinner shown during AJAX swaps. |
| `.js-products-container` | The swap target the AJAX response writes into. |
| `.js-empty-on-ajax` | Marker — wrapper that should be emptied before AJAX replace. |
| `.js-order-by-select`, `.js-order-by-link` | Sort dropdown. |
| `.js-per-page-by-select`, `.js-per-page-by-link` | Per-page dropdown. |
| `.js-products-pagination` | Pagination AJAX trigger. |
| `.js-add-to-cart`, `.js-add-to-wishlist` | Product-tile actions (see [[storefront-cart]], [[product-detail]]). Quick view has no `js-` hook: it is the `a._product-quick-view` link with `data-ajax-modal` ([[products-list-card-buttons]]). |

Custom jQuery events:

- `cc.filters.filters.after` — fired on `document` after a filter AJAX response swaps in; the handler re-applies the per-property collapse state.

AJAX endpoints (one of three trees, depending on theme):

- `/ajax/category/{slug}` — full HTML (products + filters + pagination); route `ajax.category`.
- `/ajax-products/category/{slug}` — products-only HTML; route `ajax.products.category`.
- `/filters-ts/category/{slug}` — filter-sidebar HTML only; route `ajax.filters-ts.category`.

The modern theme stack typically uses `/ajax-products/*` and `/filters-ts/*` in parallel. See [[storefront-architecture]] for the three-tree contract.

## Customisations available to the merchant

See [[products-list]].

## Theme variations

Each theme ships its own `products/list.tpl`; see [[products-list]] and [[storefront-themes-catalog]].

## Known issues / by-design vs bug

See [[products-list]] and [[storefront-known-issues]].

## Related

- [[products-list]] — hub.
- [[storefront-architecture]] — request lifecycle and three-tree AJAX contract.
- [[storefront-cart]] — `js-add-to-cart` opens the cart drawer.
- [[product-detail]] — clicking a tile navigates here.

## Open questions

- Whether the modern theme stack always uses `/ajax-products/*` + `/filters-ts/*` in parallel, or whether some themes still use the legacy `/ajax/*` single-shot endpoint.
