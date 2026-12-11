---
type: concept
nav_path: "Concept → Headless storefronts → Data freshness and caching"
aliases: ["Nitrogen cache", "Storefront API cache", "CacheDefault", "CacheShort", "CacheSettings", "CacheLong", "CacheNone", "Nitrogen stale price", "Nitrogen change not showing", "Кеш на Nitrogen витрина"]
tags: [nitrogen, headless, storefront-api, caching, concepts]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 3
---

> Part of [[headless-storefront]].

# Headless — data freshness and caching

## Definition

How soon a change made in the admin shows on a Nitrogen storefront depends on two things: where the Storefront API reads the data, and how long the storefront keeps the answers it got. The second is set in the storefront's own code, through the Nitrogen SDK's cache strategies and its optional page cache.

## Scope

Covered:

- Where product reads come from.
- The SDK's cache of Storefront API answers, by strategy.
- The whole-page cache.

Not covered:

- Asset caching on Nova — see [[headless-nova-platform]].
- The classic storefront's caches — see [[storefront-arch-caching-invalidation]].

## Contrasts

- **Fresh vs stale** — within its fresh time an answer is reused as it is. After that it is still served once more while a new one is fetched, so a change shows to the visitor after the next one.
- **Shared vs per-visitor answers** — catalogue and settings answers are the same for everyone and are cached. A cart, a customer, an order or a return belongs to one visitor and is never cached.

## Where it applies

### Where the reads come from

`product` and `products` go through the store's listing engine, the same as the classic storefront's product listings and search ([[storefront-arch-search-read-side]]). A store that lists from its search index shows a product change once the index has it, on both storefronts alike.

### The SDK's cache of API answers

Each query the storefront's server sends can name a strategy. One that names none gets `CacheDefault`.

| Strategy | Fresh | Then served stale for up to | Meant for |
|---|---|---|---|
| `CacheDefault` | 5 minutes | about a day | Any query that names none |
| `CacheShort` | 1 second | 9 seconds | Prices and stock |
| `CacheSettings` | 1 minute | about a day | What the merchant edits: the shop's name, logo, contacts, policies, forms, redirects |
| `CacheLong` | 1 hour | 23 hours | Menus and lists that rarely change |
| `CacheNone` | — | — | Nothing kept |

A query that reads a cart, its checkout steps, a customer, an order, a draft order, a return or an upsell offer gets `CacheNone` whatever it names.

So, with no strategy named, a price, a stock level or a product's text can show up to about 5 minutes late. A metafield switched from active to draft is read the same way: the next fresh answer has it.

### The page cache

A storefront built with Nitrogen 2.1 or later may cache whole pages with `createPageCache` ([[headless-nova-platform]]). A page is kept 60 seconds, then served stale for up to a day while it is rendered again. It is rendered as for a visitor without cookies, so it holds nothing personal, and each build has its own copies: a new deploy starts with none.

A change in the admin can therefore wait for both: the page's 60 seconds and the answer's own strategy inside it.

## Related

- [[headless-storefront]] — hub.
- [[headless-nova-platform]] — asset and page caching on Nova.
- [[headless-storefront-api]] — the API itself.
- [[storefront-arch-search-read-side]] — the search index the listings read.
- [[headless-seo]] — redirects, cached as settings.

## Open Questions

_None._
