---
type: concept
nav_path: "Concept → Headless storefronts → Search and Aura Search"
aliases: ["Storefront API search", "predictiveSearch", "Search results API", "Aura Search on Nitrogen", "Aura Search headless", "Shop.auraSearch", "AuraSearchSettings", "searchEventTrack", "SearchEventInput", "engine aura", "engine basic", "searchTerm", "Named variant in search", "Търсене в Nitrogen", "Аура търсене в Nitrogen", "Търсене през Storefront API", "Подсказки при търсене"]
tags: [nitrogen, headless, storefront-api, search, aura-search, analytics, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 8
---

> Part of [[headless-storefront]].

# Headless — search and Aura Search

## Definition

A Nitrogen storefront searches the store with two queries of `/api/sf`: `predictiveSearch`, the suggestions as the shopper types, and `search`, the results page. When the store runs [[apps-advanced-search]] (Aura Search), both answer through it, with the merchant's synonyms, weights and pins. The storefront can follow the merchant's Aura settings and feed the app's reports, as the classic storefront does.

## Scope

Covered:

- Which search answers (`engine`), and what Aura Search does for each query.
- What counts against the Aura Search plan.
- The merchant's settings, `Shop.auraSearch`.
- Reporting what the shopper does, `searchEventTrack`, and crediting an order to a search.
- Which variant a result shows, and results that stay in place.

Not covered:

- Filters and counts on search results — see [[headless-listing-filters]].
- The order of results with a `sortKey` — see [[headless-product-listing-order]].
- The app's admin screens — see [[apps-advanced-search]].

## Contrasts

- **`predictiveSearch` vs `search`** — the first is the dropdown: a few products, categories, brands, pages and articles. The second is the results page: products, then pages, then articles, paged, with filters and counts.
- **`aura` vs `basic`** — `aura` when the store runs Aura Search (installed and enabled) and the phrase has at least 2 characters; `basic`, the store's standard search, otherwise. Both queries answer `engine` by this one rule. `search` also answers `basic` when it searched no products.
- **Counted against the plan or not** — an Aura `predictiveSearch` counts as one search, as the classic dropdown does. `search` never counts, as the classic `/search` page does not ([[apps-advanced-search-plans]]).

## Where it applies

### Suggestions: `predictiveSearch`

- With `engine: aura`: the merchant's synonyms, field weights and pins, the matching categories and brands, and `productsFound`, the count behind a "See all results". Each answer counts against the month's searches. Past the quota it still answers, without the advanced and AI parts, as the classic dropdown does.
- With `basic`: `productsFound` is null and `vendors` is empty.
- With search analytics on, each phrase is recorded in the app's **Searches** tab ([[apps-advanced-search-analytics]]).
- `limit` defaults to 10, at most 25, for each type or in all (`limitScope`).

### Results: `search`

- `engine` says which search found the products.
- With `engine: aura` and search analytics on, the search is recorded once in the **Searches** tab, as the classic results page records it: on its first page only, since a page reached by a cursor is the same search.
- It is never counted against the plan.

### The merchant's settings: `Shop.auraSearch`

Null when the store does not run Aura Search, and the storefront keeps its standard search. Otherwise it carries the settings from **Apps → Aura Search → Settings** ([[apps-advanced-search-settings]]) that shape how search looks:

| Field | The setting |
|---|---|
| `highlightMatches` | **Highlight matched terms in suggestions** |
| `showPrice` | **Show products prices** |
| `showCompareAtPrice` | **Show strikethrough (old) price** |
| `showSort` | **Show sort dropdown on the search results page**. When off, results stay in relevance order, with no sort to choose. |
| `tracksEvents` | Search analytics and click tracking are both on |

A storefront may keep these for a minute after the merchant changes them.

### Reporting what the shopper does: `searchEventTrack`

The storefront reports each search's `IMPRESSION` (results shown) and each `CLICK` (a product opened), so the app's CTR, **No clicks** and click-based figures cover a Nitrogen storefront too.

- It records nothing unless the store runs Aura Search with click tracking on (`tracksEvents`), and always answers `true`. It is never counted against the plan.
- Report only searches answered with `engine: aura`, by `predictiveSearch` or `search`.
- A click's `position` counts from 1: the first product is 1, as the classic storefront counts it. A place of 0 is read as none.
- `searchId`, made up by the storefront for one search and sent with its impression and every click, lets the report count searches that led to a click. `elapsedMs` is the time from the search to the click.

### Crediting an order to a search

The storefront sends the last phrase Aura Search answered, by `predictiveSearch` or `search`, as `searchTerm` in the cart's attribution, with `searchedAt` (now when left out). The order then counts as coming after a search in the app's reports ([[apps-advanced-search-orders]]). Without `searchTerm`, `searchedAt` is ignored with a warning.

The classic storefront credits only searches from its dropdown. On a Nitrogen storefront, the storefront decides which phrase it sends.

### The variant a result shows

A product with variants shows the variant the shopper named:

- by the search's words, the merchant's synonyms included: *бели обувки* gives the white variant;
- or by a variant filter: **Цвят: Бял**.

Words of three letters or more match a value by its beginning (*бял* finds *Бяла*, *чер* finds *Черен*). Numbers and shorter words match only whole (*37* does not find *370*).

Through the API, `selectedOrFirstAvailableVariant` answers with that variant, its picture, price and link, unless options are selected. Elsewhere it is still the first available variant. Aura's suggestions keep the named variant too. The classic storefront shows the named variant's photo in the same cases ([[search]], [[products-list]]).

### Results that stay in place

One visitor's searches and listings are answered by the same copy of the search index, so products of near-equal rank no longer swap places between page loads, or repeat or go missing between pages (since 2026-11-05). A storefront that renders on its own server sends the shopper's address in `X-Storefront-Buyer-IP` ([[headless-storefront-limits]]), and this uses it too.

## Related

- [[headless-storefront]] — hub.
- [[headless-listing-filters]] — filters, offers and counts on search results.
- [[headless-product-listing-order]] — what each `sortKey` does.
- [[apps-advanced-search]] — the Aura Search app.
- [[apps-advanced-search-plans]] — what counts as one search.
- [[apps-advanced-search-analytics]] — the Searches tab and clicks.
- [[apps-advanced-search-orders]] — orders credited to a search.
- [[apps-advanced-search-settings]] — the settings `Shop.auraSearch` carries.
- [[search]] — the classic storefront's results page.

## Open Questions

_None._
