---
type: concept
nav_path: "Concept → Headless storefronts → Storefront API scopes"
aliases: ["Storefront API scopes", "Access scopes", "Storefront access scopes", "Token scopes", "Public scopes", "Private scopes", "Server only", "ACCESS_DENIED scope", "read_product_inventory", "read_product_tags", "read_discount_schedules", "read_customer_tags", "StoreStock.available", "CartLineWarning.quantityAvailable", "Stock counts on a headless storefront", "Права на токена", "Обхват на достъпа"]
tags: [nitrogen, headless, storefront-api, tokens, scopes, concepts]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 3
---

> Part of [[headless-storefront]]. The tokens themselves, the headers and the endpoint are on [[headless-storefront-api]].

# Headless — Storefront API scopes

## Definition

A **scope** names a part of the Storefront API (`/api/sf`) a token may read or change. Each Nitrogen storefront holds **two sets**, one for its public token and one for its private token, and the API checks the caller's set on every field. Since 10.12.2026 a field outside the set is refused; before, the scopes were stored and not checked.

The merchant sees and changes both sets in the **Access scopes** card of the storefront's **Storefront API** tab ([[nitrogen-storefront-api-tab]]). A saved change applies from the next API request: no deploy is needed.

## Scope

Covered:

- Each caller's set, the catalogue and its defaults, the fields each scope opens, refusals, the 10.12.2026 switch-over.

Not covered:

- The tokens, their headers and their rotation — see [[headless-storefront-api]].

## Contrasts

- **Public set vs private set** — the public token reaches visitors' browsers, so *"Anyone can read what the public token reads"*. The private token is sent only from the storefront's server, where a field such as an exact stock count is read.
- **A scope vs a customer token** — a scope says what the storefront may ask; the customer's access token ([[headless-customer-accounts]]) says whose account. A customer's own data needs both.

## Where it applies

### Which set a caller gets

| Caller | Set |
|---|---|
| A request with the public token | The public token's set, never with a scope marked **Server only**. |
| A request with the private token (from the storefront's server) | The private token's set. |
| A request with no token, on one of the store's own domains | The public defaults below, whatever the card says. |

### The scope catalogue

The card lists the scopes in groups, with a **Public** and a **Private** switch for each. The defaults are what a new storefront gets.

| Group | Scope | Name in the card | Opens | Public | Private |
|---|---|---|---|---|---|
| Products | `read_products` | Read products | Products, collections, brands, search | On | On |
| | `read_product_inventory` | Read product inventory | Stock counts | **Server only** | Off |
| | `read_product_tags` | Read product tags | Product tags | Off | On |
| | `read_discount_schedules` | Read discount schedules | Discount start and end dates | Off | Off |
| | `read_product_pickup_locations` | Read physical stores | Physical stores and availability in each | On | On |
| Reviews | `read_product_reviews` | Read reviews | Reviews, questions, review invitations | On | On |
| | `write_product_reviews` | Write reviews | Posting them | On | On |
| Content | `read_content` | Read content | Pages, blogs, articles | On | On |
| | `write_content_comments` | Write article comments | Article comments | On | On |
| | `read_metaobjects` | Read metaobjects and metafields | The merchant's own fields and content types | On | On |
| Cart and checkout | `read_checkouts` | Read carts | The cart, delivery options, offers | On | On |
| | `write_checkouts` | Write carts | Changing the cart, placing an order, Fast Order, express buttons | On | On |
| Customers | `read_customers` | Read customers | A signed-in customer's own data | On | On |
| | `write_customers` | Write customers | Sign-up, sign-in, changing own data | On | On |
| | `read_customer_tags` | Read customer tags | Customer tags | Off | Off |
| Orders | `read_orders` | Read orders | Orders by link or sign-in, tracking, returns, gift cards, paid files | On | On |
| | `write_orders` | Write orders | Draft order payment, payment confirmation, returns | On | On |
| Marketing and analytics | `write_marketing` | Marketing forms | Subscribe forms, subscriber links, campaign links, back-in-stock, contact form | On | On |
| | `write_analytics_events` | Analytics events | Analytics and pixel events | On | On |

`read_product_inventory` has no public switch: the card shows **Server only** in its place, and a public set never holds it. Saving a public set with it is refused: *"The %s scope cannot be given to the public token: whatever it reads, anyone can read."*

### Fields answered to every caller

The store's own settings and the buyer's legal rights need no scope: `shop`, `localization`, `translations`, `menu`, `policies`, `urlRedirects`, `analyticsSettings`, `checkoutSettings`, `cloudCartPayExpressSettings`, `cookieConsent`, `fastOrderSettings`, `listingIndexing`, `gdprRequestCreate` and `customerPolicyConsentAccept`. `node` and `nodes` answer each id by the scope of its type.

### Fields inside a type that need more

| Field | Scope |
|---|---|
| `Product.totalInventory`, `ProductVariant.quantityAvailable`, `StoreStock.quantity` | `read_product_inventory` |
| `Product.tags`, and a `tag` filter or the `TAG` group of `marketingFilters` | `read_product_tags` |
| `ProductDiscount.startDate`, `endDate`, `endsAt` | `read_discount_schedules`, unless the discount shows a countdown on the listing or the product page: then its dates are shown to everyone |
| `Product.stockByStore`, `ProductVariant.stockByStore` | `read_product_pickup_locations` |
| `metafield` and `metafields` on a product, a category or a customer | `read_metaobjects` |
| `Customer.tags` | `read_customer_tags` |

Without a scope, `StoreStock.available` says whether a physical store has the product, and `CartLineWarning.quantityAvailable` says how many pieces an `INSUFFICIENT_STOCK` line can be lowered to. A cart add asking for more than is left says *"Only 3 available for this variant."* only to a set with `read_product_inventory`; others get *"Not enough of this variant is in stock."*

### What a refusal looks like

A refused field answers null (or an empty list), with one error carrying the code `ACCESS_DENIED`, the scope, and the message *"Access denied for Product.totalInventory. Required access: read_product_inventory scope."* The rest of the query runs. `node` and `nodes` answer null for an id whose type needs a scope the caller lacks, with one such error for the type. A `tag` filter without `read_product_tags` lists nothing, as a tag the store does not have does ([[headless-listing-filters]]).

Nitrogen 2.4.13 and later sends the browser's own Storefront API calls with the public token only, and caches an answer whose only errors are `ACCESS_DENIED` refusals.

### The switch-over on 10.12.2026

For every storefront that existed then:

- the **private** set got every scope, so the storefront's server reads what it read before;
- the **public** token's set dropped to the public defaults.

A page that read stock counts, product tags, discount dates or customer tags in the browser with the public token gets null for them since. The storefront reads such a field on its server with the private token, or the merchant turns the scope on for the public token (stock counts excepted). Unused scopes can be turned off in the same card.

## Related

- [[headless-storefront]] — hub.
- [[headless-storefront-api]] — the endpoint, the headers and the two tokens.
- [[nitrogen-storefront-api-tab]] — the **Access scopes** card where the sets are changed.
- [[headless-catalogue-reads]] — product, discount and stock fields.
- [[headless-listing-filters-offers]] — the `TAG` group and tag filters.
- [[headless-cart-rules]] — cart warnings.
- [[metafields-nitrogen]] — metafields on a Nitrogen storefront.
- [[headless-email-link-pages]] — the pages behind the store's e-mail links, under `read_orders`, `write_marketing` and `write_checkouts`.

## Open Questions

- Whether the switch-over of existing storefronts has run on production, and on which date.
