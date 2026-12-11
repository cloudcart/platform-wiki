---
type: concept
nav_path: "Concept → Headless storefronts → Product recommendations"
aliases: ["productRecommendations", "ProductRecommendationIntent", "Recommendation kinds", "SIMILAR", "UPSELL", "ALTERNATIVE", "ACCESSORY", "BEST_SELLING", "TRENDING", "NEW_ARRIVALS", "TOP_RATED", "ProductRecommendationContextInput", "Recommendation fallback", "You may also like Nitrogen", "Препоръчани продукти Nitrogen", "Подобни продукти API", "Най-продавани API", "Нови продукти API"]
tags: [nitrogen, headless, storefront-api, catalogue, recommendations, products, concepts]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 2
---

# Headless — product recommendations

> Part of [[headless-storefront]]. The merchant's own linked products and the category list are on [[headless-catalogue-reads]].

## Definition

`productRecommendations` is the Storefront API query a Nitrogen storefront uses for blocks such as "You may also like", "Goes well with", "Best sellers", "Trending" or "New arrivals". The storefront names a **kind** (`intent`) and, for most kinds, a product. The platform answers with a list of products the storefront shows, in order, with no cursor.

The kinds below reached the platform on 18–20 November 2026. Before that the query gave at most ten products and fewer kinds.

## Scope

Covered:

- The kinds and what each lists.
- `first`, `context` and `fallback`.
- The deprecated kinds.

Not covered:

- `linkedProducts` and `relatedProducts` — see [[headless-catalogue-reads]].
- Cross-sell and up-sell offers in the cart — see [[headless-offers]].
- Personalisation that a storefront builds in the visitor's own browser — that is the storefront's code, not a platform setting.

## Contrasts

- **`productRecommendations` vs `relatedProducts`** — `relatedProducts` is the merchant's linked products and then the category's products, paged with a cursor. `productRecommendations` is one list chosen by a kind, without a cursor.
- **Kinds bound to a product vs kinds by a counter** — `SIMILAR`, `UPSELL`, `ALTERNATIVE` and `ACCESSORY` need a product. `BEST_SELLING`, `TRENDING`, `NEW_ARRIVALS` and `TOP_RATED` work with or without one: with a product they look within its categories, without one across the store.
- **`fallback: true` vs `false`** — with the default `true`, a kind that has nothing to go on answers another kind's list. With `false` it answers only from its own signal, so a block titled for that kind can hide when the list is empty.

## Where it applies

### Arguments

- `productId` or `productHandle`: the product the list is for. An unknown product gives an empty list.
- `intent`: the kind. Left out, it is `RELATED`.
- `first`: how many products, 10 unless given, at most 50. Fewer come back when the store has fewer to show.
- `context`: what the visitor's browser knows — viewed products, cart products, products never to recommend, a signed-in customer's bought products, and the categories, brands and option values the visitor leans to. The newer kinds take only the products never to recommend and the bought products from it, and leave those out of their list. The deprecated personal kinds read all of it.
- `fallback`: see above.

Only products the storefront shows are returned. The kinds bound to a product leave out its linked products (`Product.linkedProducts`), which a product page shows apart.

### The kinds

| Kind | Lists |
|---|---|
| `SIMILAR` | The products nearest to this one by the meaning of their texts |
| `UPSELL` | Like `SIMILAR`, priced above the product and at most half again its price |
| `ALTERNATIVE` | Like `SIMILAR`, in stock and within 30 % of the product's price: what to offer in place of a sold-out product |
| `ACCESSORY` | Like `SIMILAR`, from categories other than the product's: what goes with it |
| `BEST_SELLING` | The best sellers by orders |
| `TRENDING` | The most viewed in the last 7 days |
| `NEW_ARRIVALS` | The newest products |
| `TOP_RATED` | The best rated |
| `RELATED` | The product's linked products, or else its category's products |
| `COMPLEMENTARY` | The product's category's products |

The meaning-based kinds read an index the platform builds from the product texts. A product that index does not cover yet, or one without the price or category its kind needs, gets its category's products instead, in `relatedProducts(linked: false)` order. With `fallback: false` it gets nothing. `RELATED` and `COMPLEMENTARY` ignore `context` and `fallback`.

### Deprecated kinds

- `PERSONALIZED` and `CART` still answer from `context`, near the products the visitor viewed or has in the cart, and give the best sellers when there is nothing to go on. They are deprecated: a storefront builds the visitor's lists itself with `products`, filtered by the categories, brands and prices it knows the visitor leans to.
- `BOUGHT_TOGETHER` no longer has a list of its own, because the store stopped counting products bought together. It answers `ACCESSORY`'s list, or nothing with `fallback: false`.

### Where the merchant fits in

None of this has an admin setting. The merchant shapes the lists through the catalogue: linked products in the product editor ([[products-editor]]), categories, prices, stock and product texts. Reviews ([[apps-product-review]]) feed `TOP_RATED`, and orders feed `BEST_SELLING`.

## Related

- [[headless-storefront]] — hub.
- [[headless-catalogue-reads]] — linked and related products.
- [[headless-offers]] — cross-sell and up-sell in the cart.
- [[headless-storefront-limits]] — page sizes.
- [[headless-listing-filters]] — filtering `products` for lists a storefront builds itself.
- [[products-editor]] — the merchant's linked products.
- [[apps-product-review]] — product reviews.

## Open Questions

- Whether the counter and meaning-based kinds answer on a store that still runs the older database listing engine ([[headless-listing-filters]]). They read the platform's search index directly, and the code does not check which engine the store runs.
