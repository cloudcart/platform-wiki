---
type: storefront-page
route_name: selection
route_path: /selection/{slug}
themes_using: [all]
tags: [storefront, selection, smart-collection, listing, curated]
created: 2026-06-08
updated: 2026-12-11
source_count: 4
---

# Storefront — Selection (`/selection/{slug}`)

## Purpose

A **selection** is a rule-driven (smart) collection of products; to include specific products the merchant uses a **Products** rule (see [[smart-collections-rule-types]]), there is no separate hand-picked list. Each selection has its own URL of the form `/selection/<url_handle>` and renders as a product listing scoped to the products in that selection.

Selections are CloudCart's rule-based product collections — the merchant builds them via [[products-smart-collections]] (also reachable as the "Smart collections" admin screen) and surfaces them from menus, banners, or page-builder blocks. Use cases: "Summer sale 2026", "New arrivals", "Bestsellers under 50 EUR", "Curated gift ideas".

The page reuses `products/list.tpl` — the same template as [[products-list]] — with the listing scope set to the selection's products. The page heading shows the selection's name instead of "Products".

## URL & route

- **Route name**: `selection`
- **Route path**: `/selection/{slug}`
- **Middleware**: `uuid_generate`, `subscriber_uuid`, `TSStatistic:selection`

If the URL slug does not match the current `url_handle`, the controller 301-redirects to the canonical URL. If the slug resolves to no selection, the controller 404s with `sf.global.err.page_not_found`.

## How it loads

1. The selection controller resolves the slug via the smart-collection model's filter scope. Returns the active selection or 404.
2. Sets the filter module's "current selection" so the page heading and breadcrumbs reflect the selection's name.
3. Reads the shopper's customer group (a signed-in customer's own group, otherwise the guests group — see [[customer-group]]).
4. Loads the collection's products **as resolved for that customer group**, through the same listing pipeline as every product listing. (A collection whose **Discounts** or **Sale** rule matches group-limited discounts has a product set per customer group; no rule names a group itself, see [[products-smart-collections]].)
5. Renders the shared product-listing template, the same as [[products-list]].

## What the customer sees

- **Breadcrumb** — "Home → <Selection name>" (the breadcrumb module surfaces the selection in the trail).
- **Page heading** — the selection's name (shown instead of the generic products title).
- **Sort dropdown** + **Per-page dropdown** + **Filter sidebar** — all behave identically to [[products-list]].
- **Product grid** — paginated products in the selection (scoped to the customer group).
- **Pagination** — same as [[products-list]].

The page shows the collection's name as its heading in the themes that have a title block for it; the collection's description and image are not shown on the page. The description (set through the Admin API, not in the admin modal) is used only as the page's share description in the Open Graph and Twitter tags; the share image is the store's own share image or logo ([[smart-collections-editor]]).

## Storefront behaviour

- Identical AJAX behaviour to [[products-list]] — filter / sort / pagination changes swap content via AJAX.
- **Which members show**: the same conditions as every product listing apply on top of the collection's membership — the product is active, not a draft, not hidden, inside its publish window, available in the shopper's geo-zone, and (unless sold-out products are listed) in stock ([[product-visibility]]). A member that fails one of them is left out of the page.
- **Full-page cache**: guests get the page from the platform's full-page cache (up to 20 minutes, kept separately per customer group and geo-zone); signed-in customers always get it fresh ([[storefront-arch-caching-invalidation]]).
- **Customer-group scoping**: when a logged-in customer belongs to a group, the selection's product set may differ from the guest version when a Discounts or Sale rule matches discounts limited to customer groups. The page therefore varies per customer group.

## JavaScript behaviour

- Same hook set as [[products-list]] — `.js-sidebar-toggler`, `.js-products-container`, `.js-products-pagination`, `.js-order-by-select`, etc.
- AJAX endpoints called from this page:
  - `/ajax/selection/{url_handle}` — route `ajax.selection` (full HTML).
  - `/ajax-products/selection/{url_handle}` — route `ajax.products.selection` (products only).
  - `/filters-ts/selection/{url_handle}` — route `ajax.filters-ts.selection` (filters only).

## Customisations available to the merchant

| Aspect | Where to configure |
|--------|--------------------|
| Selection name, slug, products (rules, including a Products rule) | [[products-smart-collections]] |
| Customer-group difference in the product set | [[products-smart-collections]] — via Discounts / Sale rules and the discounts' customer groups |
| Selection's SEO title / description / canonical | the collection's SEO title (else its name) is the page `<title>`, its SEO description the meta description, its canonical URL the page's canonical — [[smart-collections-editor]] |
| Whether the selection appears in the storefront menu | [[design-navigation]] |
| Filter sidebar / sort / per-page in the listing | [[design-modules]] → Products filters module (shared across all listings) |
| Promote a selection on the home page | [[design-modules]] → Products showcase module (`showcaseProducts`) can target a selection |

## Theme variations

- All themes render `products.list` for this route — the structure is consistent with [[storefront-category]] / [[products-list]].
- See [[storefront-themes-catalog]].

## Known issues / by-design vs bug

- **By design**: the selection page reuses `products/list.tpl` — every cosmetic tweak made for [[products-list]] applies here.
- **By design**: scoping by customer group means the same `/selection/{slug}` URL can return different product sets for different customers — analytics / SEO scrapers see the guest-group version.
- **By design**: a renamed selection's old slug 301-redirects to the new canonical URL for 30 days, without a row on the 301 Redirects screen ([[seo-301-redirects-auto-tracking]]).
- **By design**: a deleted / unpublished selection 404s with the page-not-found message.
- See [[storefront-known-issues]] for cross-page bugs.

## Related

- [[storefront-architecture]] — request lifecycle.
- [[storefront-themes-catalog]] — per-theme variations.
- [[products-list]] — same template, no scope.
- [[storefront-category]] — same template, category scope.
- [[tag]] — same template, tag scope.
- [[storefront-vendor]] — same template, vendor scope.
- [[product-detail]] — destination of tile click.
- [[products-smart-collections]] — admin screen for creating selections.
- [[smart-collection]] — entity definition.
- [[customer-group]] — entity that scopes selection visibility.
- [[design-modules]] — Products showcase module can target a selection.
- [[design-navigation]] — selections in the storefront menu.
- [[storefront-known-issues]] — cross-storefront issue register.

## Open questions

- None at present.
