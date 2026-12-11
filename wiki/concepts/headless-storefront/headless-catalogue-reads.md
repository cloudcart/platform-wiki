---
type: concept
nav_path: "Concept → Headless storefronts → Catalogue reads"
aliases: ["Storefront API catalogue", "linkedProducts", "relatedProducts", "productRecommendations", "Product.tabs", "quantityDiscounts", "quantityTierPrice", "topLevel", "withProducts", "node", "nodes", "requiresCustomerLogin", "pricesRequireLogin", "Свързани продукти Nitrogen", "Каталог през Storefront API", "Табове на продукт API", "Частен магазин Nitrogen"]
tags: [nitrogen, headless, storefront-api, catalogue, products, collections, concepts]
plan_gates: []
created: 2026-11-03
updated: 2026-12-11
source_count: 6
---

> Part of [[headless-storefront]].

# Headless — catalogue reads

## Definition

The rules behind what a Nitrogen storefront reads from the catalogue through `/api/sf`: what a list contains, in what order, and what it leaves out. The field lists themselves are answered by introspection. These are the behaviours a schema cannot show, or states only briefly.

## Scope

Covered:

- Linked and related products, product tabs, quantity tiers.
- Listing categories; `node` and `nodes`.
- What the API leaves out: Membership pages, stores turned off.
- A product's import id.
- The private store, credit plans, menu ids and customer orders.

Not covered:

- The default order of product listings, and listing smart collections — see [[headless-product-listing-order]].
- Filters, offers (labels, banners, campaigns, tags) and facet counts — see [[headless-listing-filters]].
- Search — see [[headless-search]].
- Metafields and metaobjects — see [[metafields-nitrogen]].
- Limits and page sizes — see [[headless-storefront-limits]].

## Contrasts

- **`linkedProducts` vs `relatedProducts` vs `productRecommendations`** — the first is the merchant's list alone. The second is that list and then the category's products, to page through. The third is one list chosen by a kind, with no cursor ([[headless-product-recommendations]]).

## Where it applies

### Linked products

`linkedProducts` is the merchant's list, in the merchant's order, read as the storefront shows them: no draft, no product outside its dates, and the merchant's first 250.

`unavailableProducts: HIDE` leaves out what cannot be bought, and `LAST` lists it after the others. Left out, the store's settings decide. A store that hides such products keeps them hidden whatever is asked.

### Related products

`relatedProducts` gives up to 50 linked products, then the products of the main category and the categories under it, without this product or the linked ones.

- `first` defaults to 25, at most 100. Forward only.
- `filters` is empty on this connection.
- `linked: false` leaves out the linked part, and still every linked product: for a storefront that shows `linkedProducts` apart.

See [[metafields-use-case-related-products]] for a merchant's own lists.

### Product tabs

`Product.tabs` gives each tab's title and HTML, in the order the merchant dragged them in the product editor. Older tabs keep the order they were added in. The web storefront's own sections (stock per shop, reviews) are not among them. `descriptionTitle` is the name given to the description's tab, or null when there is none: show your own.

### Quantity tiers

- `ProductVariant.quantityDiscounts`: its own tiers, or the product's when it has none, for the buyer's customer group.
- `Product.quantityDiscounts`: the default variant's.
- `Product.quantityTierPrice(lines:)`: what the given pieces cost by the cart's rule. By default each line reaches a tier with its own quantity. With the discount's `quantity_count_all_lines` on, the pieces of all lines add up. Each line takes its own variant's price at the tier reached. It answers null when a line is another product's, a quantity is under one, or there are over 100 lines.

See [[quantity-discount-line-counting]] for the switch and [[quantity-discount-tier-evaluation]] for the rule, bundle lines included.

### Discount on a product

`Product.discount` is the one the shown variant is priced from, dated and limited to the buyer's customer group, so an ended discount no longer shows. `endsAt` is the end of its last day in the store's timezone, in UTC; `endDate` is deprecated. The dates answer only to a token with the `read_discount_schedules` scope, unless the discount shows a countdown ([[headless-storefront-api-scopes]]). With a manufacturer's suggested retail price, the compare-at price is that price.

### Listing categories

`collections` takes `topLevel` (no parent), `withProducts` (products in it or a category under it, as the listing engine counts them) and `sortKey: MANUAL` (the merchant's order among one parent's categories; `reverse` the other way). The store's own categories page is `topLevel: true, withProducts: true, sortKey: MANUAL`.

For `productFilters` and `Collection.children(withProducts: true)`, see [[headless-listing-filters-facets-categories]].

### `node` and `nodes`

They take the global ids of `Product`, `ProductVariant`, `Collection`, `Vendor`, `ProductTag`, `Page`, `Blog`, `Article`, `ArticleTag` and `StoreLocation`, under the same rules as the type's own lookup. An object the storefront does not show answers null, as does an id of another kind, a plain id, or an id whose type the token has no scope for. `nodes` takes at most 100 ids.

### What is left out

- **Pages:** `page`, `pages`, `node` and `search` leave out a page the Membership app made private, while the app is installed; the signed-in member opens it with `Customer.privatePage` ([[headless-account-pages]]). Menus, policies and legal pages keep it. An inactive page and a page-builder page are left out too. See [[page]].
- **A page's fields:** `title`, `handle`, `body` (HTML), `bodySummary`, `seo`, `createdAt` and `updatedAt`; no page type. An FAQ page ([[landing-pages-faq-editor]]) is returned with an empty `body`: its questions and answers are kept apart from the body, and the API does not return them.
- **A brand's fields** (`Vendor`): `title`, `handle`, `description`, `descriptionHtml`, `image` (the logo, null without one), `seo`, `onlineStoreUrl`, `products`, `createdAt` and `updatedAt`.
- **Store locations:** `storeLocation`, `storeLocations`, `node`, `nodes`, `Product.stockByStore` and `ProductVariant.stockByStore` leave out a store the merchant turned off, and `cartDeliveryAddressUpdate` refuses it as the pickup store. See [[apps-stores-main-locations]].
- **Stock counts:** `Product.totalInventory`, `ProductVariant.quantityAvailable` and `StoreStock.quantity` answer only to a token with the `read_product_inventory` scope, which the public token never has. `StoreStock.available` tells every caller whether a physical store has the product. See [[headless-storefront-api-scopes]].

### Private store and prices for signed-in customers

`Shop.requiresCustomerLogin` is true when the Private store app has "require registration" on, and false when the app is not installed, is off or does not require it. The classic storefront then sends a guest to its login page; through the API the storefront itself does so. See [[apps-private-store]].

`Shop.pricesRequireLogin` follows the cart setting "Show product price only for logged in users". The schema makes showing them the client's part: a client leaves prices out for a guest, as the web storefront does.

### Smaller rules

- **Credit plans:** `ProductCreditOffer.plans` lists the lowest monthly payment first, the shorter term first between equal. Fusion Pay is among the offers also with its TBI Calculator on ([[payment-providers-fusion-pay-settings]]).
- **Menus:** `Menu.id` and `MenuItem.id` are the store's numbers, not global ids, and each is unique only among its own kind. The resource an item links to is in `resourceId`.
- **Import ids:** `Product.externalId` is the product's id in the XML, CSV or app import it came from (an order line's `external_id` in the order API), and `externalSource` names that source (`xml`, `csv`, an app's name); null for a product made in the store. An id is not unique: `productsByExternalId(externalId, source)` lists the shown products with it, matched exactly, oldest first, at most 25. See [[apps-xml-import]].
- **Customer orders:** `Customer.orders` lists newest first by id, with cancelled orders left out. `sortKey` and `reverse` are accepted but do not change the order yet.
- **Images:** `Image.url` takes transforms through the store's image CDN.
- **Addresses:** customer addresses follow the store's address settings, with one `CustomerUserError` per field, and a VAT number is confirmed with VIES when asked.
- **Reviews:** settings and API names on [[apps-product-review-settings]], answers on [[apps-product-review-qa]].

## Related

- [[headless-storefront]] — hub.
- [[headless-product-listing-order]] — default order and smart collections.
- [[headless-listing-filters]] — filters, offers and categories with a listing's products.
- [[headless-storefront-limits]] — page sizes and list caps.
- [[headless-cart-rules]] — discounts in the cart.
- [[metafields-nitrogen]] — metafields and metaobjects.
- [[apps-private-store]] — the Private store app.
- [[quantity-discount-line-counting]] — counting per line or across lines.

## Open Questions

_None._
