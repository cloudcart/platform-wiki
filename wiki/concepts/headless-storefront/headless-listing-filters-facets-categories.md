---
type: concept
nav_path: "Concept → Headless storefronts → Listing filters and offers → Facets and categories with products"
aliases: ["filters ids", "filterCapabilities", "Facet counts", "exactCounts", "collections productFilters", "children withProducts", "collections withProducts", "Subcategories with products", "Филтри в Nitrogen", "Подкатегории с продукти"]
tags: [nitrogen, headless, storefront-api, catalogue, filters, facets, collections, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 16
---

> Part of [[headless-storefront]], an aspect of [[headless-listing-filters]]. The sidebar's filter groups and their counts on a Nitrogen storefront, and how it finds the categories and subcategories that hold a listing's products.

# Headless — listing facets and categories with products

## Definition

`filters` answers the filter groups the merchant set for the store's sidebar, with values and counts, and `filterCapabilities` says what to rely on. `collections(withProducts: true)` and `Collection.children(withProducts: true)` list only the categories that hold products.

## Scope

Covered: choosing which facet groups to answer, how exact the counts are and what counting costs, and the categories and subcategories that hold a listing's products.

Not covered: the merchant's labels, banners, campaigns and tags — see [[headless-listing-filters-offers]]; the full filter list and the older listing engine — see [[headless-listing-filters]].

## Contrasts

- **`collections(withProducts: true)` vs the category facet** — the first is one search with no counts and includes parents whose products sit in a category under them; the category facet (`filter.p.category`) counts only a product's own categories and stops at 250 values.
- **Counted vs uncounted facets** — leaving `count` out skips the counting, most of a large listing's facet cost.

## Where it applies

### The sidebar's facets: `filters`

`filters` answers the groups the merchant set for the store's sidebar, with values and counts. `filterCapabilities` says what to rely on.

- **Only the groups drawn.** `filters(ids:)`, and `productFilters(ids:)` on search results, answers only the groups named by their id: `filter.p.category`, `filter.v.vendor`, `filter.v.price`, `filter.v.option.<id>`, `filter.p.property.<id>`, `filter.v.brand.<id>`. Each group answers as it would without the argument, except its position. An empty list answers none. At most 100 ids (*"At most 100 filter ids can be sent."*). `filterCapabilities(ids:)` takes the same ids, so the groups are counted once.
- **How exact a count is.** A value's count is exact up to 5,000 products. Above that it is the listing engine's estimate, typically within a few per cent. `filterCapabilities.exactCounts` is false when counts are not real, and also when the query does not ask for `count`.
- **Counting costs.** A storefront that shows no numbers leaves `count` out, and the listing skips the counting, most of a large listing's facet cost.

The same counting gives the numbers next to the classic storefront's filters ([[products-list]]).

### Categories that hold a listing's products

- `collections(withProducts: true)` lists the categories with products in them or in a category under them, as the listing engine counts them. With `kind: SMART_COLLECTION` it lists the smart collections with products of their own.
- `productFilters:` narrows that to the categories holding the products some filters list: a brand's categories for a brand page, a campaign's for an offers page. A parent is included when its products sit in a category under it. It takes the filters a listing takes, `anyOf` included, at most 100.
- `Collection.children(withProducts: true)` keeps the subcategories with products in them or under them, by the same rule, and `productFilters:` narrows them the same way. A smart collection has no children.
- Both are one search with no counts. A menu needs neither `productsCount` on every category nor the category facet (`filter.p.category`), which counts only a product's own categories and stops at 250 values.
- A page asking for the top level and its children with products, as the starter's categories page does, sends one search for both.
- `productFilters` without `withProducts` is refused: *"productFilters narrows withProducts: send it with withProducts: true."*

## Related

- [[headless-storefront]] — hub.
- [[headless-listing-filters]] — every listing filter, how filters combine, the older listing engine.
- [[headless-listing-filters-offers]] — `marketingFilters` and `anyOf`.
- [[headless-catalogue-reads]] — categories and the rest of the catalogue.
- [[products-list]] — the classic storefront's sidebar.

## Open Questions

None.
