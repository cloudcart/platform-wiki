---
type: concept
nav_path: "Concept → Headless storefronts → SEO on a Nitrogen storefront"
aliases: ["Nitrogen SEO", "Headless SEO", "Nitrogen meta title", "Nitrogen canonical", "homePageSeo", "listingIndexing", "storefrontRedirect", "Nitrogen robots.txt", "Nitrogen noindex", "Nitrogen structured data", "SEO на Nitrogen витрина"]
tags: [nitrogen, headless, seo, robots, redirects, concepts]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 3
---

> Part of [[headless-storefront]].

# Headless — SEO on a Nitrogen storefront

## Definition

A Nitrogen storefront writes its own page titles, descriptions, canonical links, robots rules and structured data: the platform's SEO rules for the classic storefront ([[seo-handling]]) run only on the platform's pages. What the merchant enters in the admin reaches the storefront through the Storefront API, and the CloudCart starter ([[headless-starter]]) already puts it on its pages. A storefront built another way does what its own code does.

## Scope

Covered:

- The SEO values the Storefront API gives.
- What the starter does with them: titles, canonicals, `noindex`, structured data.
- `robots.txt` and `llms.txt` on the storefront's own address.
- 301 redirects through the SDK.

Not covered:

- What the platform keeps on a routed domain (`/robots.txt`, `/sitemap*`, feeds) — see [[headless-legacy-vs-nitrogen]].
- Metaobject entry pages — see [[metafields-nitrogen]].

## Contrasts

- **Routed domain vs `cloudcart.dev` address** — on a routed domain `/robots.txt`, `/llms.txt` and the sitemap are the platform's. On the storefront's own address the storefront answers them.
- **Merchant redirect rules vs renamed addresses** — `urlRedirects` gives the rules the merchant entered. The hidden 30-day history of renamed products and categories ([[marketing-seo-301-redirects]]) is not part of it.

## Where it applies

### SEO values in the Storefront API

- `seo { title, description }` on products, collections, brands (vendors), tags, pages, blogs and articles: the values of each one's SEO tab in the admin.
- `Shop.homePageSeo`: the title and description from the home page's SEO tab. Each is null when left empty, and the storefront then uses the shop's `name` and `description`, as the classic storefront does.
- `listingIndexing`: whether a product listing with the given filters, sort and search term may be indexed, by the store's setting **Deindex Filtered and Sorted pages** ([[marketing-seo-deindex]]).
- `Shop.primaryDomain`: the store's primary domain, for canonical links.

### What the starter does

- **Titles and descriptions** come from each item's `seo`, through the SDK's `getSeoMeta`, with the store's name as `og:site_name`. The home page reads `homePageSeo`.
- **Canonical links** point at the store's primary domain whichever host served the page. Each page of results is its own canonical.
- **Filtered and sorted listings** follow `listingIndexing`: a view the store does not let search engines index gets `noindex` and points at the listing's first page; one it allows is its own canonical.
- **`noindex`**: error pages, the cart, the account, sign-in and form pages.
- **Structured data**: the organisation on the home page, the product on its page, and breadcrumbs, built with the SDK's helpers.

### `robots.txt` and `llms.txt` on the storefront's address

The starter's `/robots.txt` is `User-agent: *` and `Disallow: /checkout`. On the store's domain it adds `Sitemap: {origin}/sitemap.xml`; when the store has an `llms.txt` text (`Shop.llmsTxt`) it adds `Llms: {origin}/llms.txt`, and its `/llms.txt` route serves that text. Every answer from a host other than the store's domain (`PUBLIC_STORE_DOMAIN`), the `cloudcart.dev` address and a development host included, carries `X-Robots-Tag: noindex` from the SDK's request handler, so only the store's domain is indexed. The address has no sign-in of its own: a storefront that wants one writes it in its own code; the store-wide Private store app reaches the storefront as `Shop.requiresCustomerLogin` ([[headless-legacy-vs-nitrogen]]).

### 301 redirects

On an address that matches no page, the SDK's `storefrontRedirect` asks `urlRedirects` for the path and answers with a 301 to the rule's target. It keeps the request's query parameters (tracking parameters such as `utm_*` or `gclid` among them) on the target, unless the storefront matches rules on the full address with `matchQueryParams`. A `?redirect=` or `?return_to=` to a path of the same store is followed too. The rules are cached as settings: a change shows within about a minute.

## Related

- [[headless-storefront]] — hub.
- [[headless-legacy-vs-nitrogen]] — what the platform keeps on a routed domain.
- [[headless-starter]] — the starter.
- [[seo-handling]] — the classic storefront's SEO.
- [[marketing-seo-301-redirects]] — the merchant's redirect rules.
- [[metafields-nitrogen]] — metaobject entry pages.

## Open Questions

_None._
