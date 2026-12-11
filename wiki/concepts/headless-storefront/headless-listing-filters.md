---
type: concept
nav_path: "Concept → Headless storefronts → Listing filters and offers"
aliases: ["Storefront API filters", "ProductFilter", "marketingFilters", "MarketingFilterGroup", "anyOf", "productLabel", "productBanner", "productDiscount", "filters ids", "filterCapabilities", "smartFacetCounts", "Facet counts", "Offers page", "Promotions page", "Filter by label", "Filter by banner", "Filter by discount campaign", "Filter by tag", "isBundle", "Bundles listing", "collections productFilters", "children withProducts", "Subcategories with products", "Филтри в Nitrogen", "Филтър по етикет", "Филтър по банер", "Филтър по отстъпка", "Страница Оферти", "Страница Промоции", "Подкатегории с продукти"]
tags: [nitrogen, headless, storefront-api, catalogue, filters, facets, labels, banners, discounts, tags, collections, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 16
---

> Part of [[headless-storefront]].

# Headless — listing filters, offers and facets

## Definition

How a Nitrogen storefront narrows a product listing or a search through `/api/sf`, which filter groups it can draw with their counts, and how it finds the categories that hold the products it lists.

Since November 2026 a storefront can filter by the merchant's own **product labels**, **product banners** and **discount campaigns**, combine them with tags as "any of", and count them all in one request. An "Offers" or "Promotions" page is built from the API alone, with no id copied from the admin.

## Scope

Covered:

- What a listing's filters take, and how several filters combine.
- The merchant's offers (labels, banners, campaigns, tags): `marketingFilters` and `anyOf`.
- The sidebar's facets: `filters`, choosing groups, how exact the counts are.
- The categories and subcategories that hold a listing's products.
- Several lists of one collection in one request.
- A store on the older listing engine.

Not covered:

- The order of a listing — see [[headless-product-listing-order]].
- Search and Aura Search — see [[headless-search]].
- The 100-entry caps on lists — see [[headless-storefront-limits]].

## Contrasts

- **`filters` vs `marketingFilters`** — `filters` are the groups the merchant set for the store's own sidebar (categories, vendors, price, options, properties, brand and model), the same groups the classic storefront shows. `marketingFilters` are the merchant's labels, banners, campaigns and the tags a storefront names. They are never among `filters` and never appear on the classic storefront's sidebar.
- **`onSale` vs `productDiscount`** — `onSale` asks whether a product has any discount. `productDiscount` lists the products of one campaign.
- **`isNew` / `isFeatured` vs `productLabel`** — the platform's own "New" and "Featured" labels have no id (`ProductLabel.id` is null) and are filtered with `isNew` and `isFeatured`. `productLabel` takes the merchant's own labels.
- **Narrow vs widen** — separate filters narrow the list. Several values of one kind widen each other (any of them): vendors, tags, categories, labels, banners, campaigns, or values of one option or property. `anyOf` widens across labels, banners, campaigns and tags.

## Where it applies

### What a listing can be filtered by

`products`, a collection's, a brand's and a tag's `products` take `filters`; `search` takes `productFilters`. Each is a list of these:

| Filter | Lists |
|---|---|
| `available: true` | In-stock products only; `false` restricts nothing |
| `price` | A price range |
| `productVendor`, `brandModel`, `category` | A brand, a brand and model, a category |
| `tag` | A tag, by its text or its handle |
| `variantOption`, `productMetafield` | A variant option's value, a category property's value (best by `optionId`) |
| `onSale`, `isNew`, `isFeatured` | Discounted, new, featured products |
| `isBundle: true` | Only bundles ([[bundles-list]]), as the store's `/bundles` page lists them (with `category`, `/bundles/category/{handle}`); `false` restricts nothing |
| `productLabel` | One of the merchant's product labels |
| `productBanner` | One of the merchant's product banners |
| `productDiscount` | The products a discount campaign prices, for the visitor's customer group |
| `anyOf` | Products matching at least one of its filters ([[headless-listing-filters-offers]]) |

A label, banner, campaign, vendor, tag, option value or property value the store does not have lists nothing, never the whole catalogue. So does a `tag` filter from a token without the `read_product_tags` scope ([[headless-storefront-api-scopes]]). The ids are on a product (`ProductLabel.id`, `ProductBanner.id`, `ProductDiscount.id`) and in `marketingFilters`.

### Showing labels and banners

`Product.labels` gives each label a product carries, with `name`, `color` (background), `textColor` and `position` on the card; the platform's own "New" and "Featured" come with no id. `Product.banners` gives its banners. The CloudCart starter shows the labels as badges in the merchant's colours, on the product card and beside the product page's title; any other look is the storefront's own code.

### Offers, facets and categories with products

`marketingFilters` counts the merchant's labels, banners, campaigns and named tags as filter groups, and `anyOf` combines them as "any of". `filters` answers the sidebar's own groups with counts, and `withProducts: true` finds the categories that hold a listing's products.

Aspect pages:

- [[headless-listing-filters-offers]] — `marketingFilters`, `anyOf`, and how counts behave while values are ticked (`smartFacetCounts`).
- [[headless-listing-filters-facets-categories]] — the sidebar's facets (`filters`, `filterCapabilities`, how exact counts are) and the categories and subcategories that hold a listing's products.

### Several lists of one collection in one request

Aliases of one list under the same parent, with different arguments, each answer their own list: `all: products` and `offers: products(filters: …)` under one collection, or two `reviews(first:)` of one product. Until 2026-11-11 they all answered with one alias's list, with no error, so counting several filtered listings of a collection in one request gave the same count for each.

### A store on the older listing engine

Everything above runs on the platform's the search index listing engine. On the older database engine:

- `productLabel`, `productBanner`, `productDiscount` and `anyOf` are ignored, and the listing comes back unfiltered, as `onSale` does.
- `marketingFilters` is empty.
- `isBundle` is refused: *"The bundles filter needs the store's listing engine."*
- `productFilters` on `collections` and `children` is refused: *"productFilters is not available on this store: its listing engine cannot narrow which collections have products."*

Which engine a store runs is set by CloudCart for each store; the merchant has no setting for it, and CloudCart moves a store to the search index with its own indexing step ([[apps-listing-engine]]). A new store starts on the search index only while CloudCart's platform-wide switch for that is on; otherwise, and for any store with no engine set, the database engine answers.

A store on the search index also gets the database engine's answers, for the moment, when the search cluster cannot be reached: the rules above then apply, and `filterCapabilities.available` is false, so hide the filters.

## Related

- [[headless-storefront]] — hub.
- [[headless-listing-filters-offers]] — `marketingFilters` and `anyOf`.
- [[headless-listing-filters-facets-categories]] — sidebar facets and categories with products.
- [[headless-catalogue-reads]] — categories, linked products and the rest of the catalogue.
- [[headless-product-listing-order]] — the order of a listing, and smart collections.
- [[headless-search]] — search and Aura Search.
- [[headless-storefront-limits]] — the 100-entry caps.
- [[products-banners-labels]] — where labels and banners are made.
- [[marketing-discounts]] — discount campaigns.
- [[products-tags]] — tags.
- [[products-list]] — the classic storefront's sidebar.

## Open Questions

- Which stores run on the database engine today. It is a per-store record on the platform, and the platform-wide switch for new stores is a stored setting (off in the code's defaults); neither is in the code, and neither shows in the admin or the Storefront API.
