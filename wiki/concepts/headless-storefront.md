---
type: concept
nav_path: "Concept → Headless storefronts"
route_name: ""
route_path: ""
aliases: ["Headless", "Headless storefront", "Headless commerce", "Decoupled storefront", "Nitrogen", "Nitrogen storefronts", "CloudCart Nitrogen", "Custom storefront", "API-driven storefront", "Headless e-commerce", "Безглав магазин", "Хедлес магазин", "Хедлес", "Витрина с Nitrogen", "Нитроген"]
tags: [nitrogen, headless, storefront-api, customer-account-api, deployments, concepts]
plan_gates: []
created: 2026-05-23
updated: 2026-12-11
source_count: 15
---

# Headless storefronts (Nitrogen)

## Definition

A **headless storefront** is a customer-facing storefront built and deployed apart from the CloudCart admin. The store's backend (catalogue, customers, orders, checkout, payments, settings) stays in CloudCart; the shopping experience is a custom application that reads CloudCart's APIs and renders everything the customer sees.

**Nitrogen** is CloudCart's official headless system: a React Router library (`@cloudcart/nitrogen`), a starter storefront ([[headless-starter]]), the `cloudcart` CLI, and:

- A managed hosting platform called **Nova** that serves the storefront at `{slug}.cloudcart.dev`, and on a store domain routed to it — see [[headless-nova-platform]].
- Per-storefront **Storefront API tokens** (public + private) for the `/api/sf` GraphQL endpoint, each with its own access scopes — see [[headless-storefront-api]] and [[headless-storefront-api-scopes]].
- Customer sign-in by a 6-digit e-mail code, an e-mailed link or Google — see [[headless-customer-accounts]] and [[headless-sign-in-methods]].
- Two locked-at-creation deployment methods, **Command line or CI/CD** and **GitHub** — see [[headless-deployment-methods]].
- Variables bound at deploy (read-only, custom, secret) — see [[headless-environment-variables]].
- A deployment history with commit, branch, status and address — see [[nitrogen-deployments]].

## Sub-pages (in this cluster)

**The storefront and its hosting**

- [[headless-starter]] — the starter a storefront is made from: what it holds, how to start, and the rule that an agent uses the `cloudcart-nitrogen` skill.
- [[headless-nitrogen-overview]] — handle format; the three platform caps; coexistence with the store's theme; permissions; plans; admin surfaces.
- [[headless-deployment-methods]] — command line vs GitHub; what is written to the repository; the `nova-deploy.yml` workflow; new vs existing repository; deployment tokens; the GitHub account row.
- [[headless-nova-platform]] — only production is served; the `{slug}.cloudcart.dev` address; routing a store domain and its refusals; asset and page caching; deleting a storefront.
- [[headless-environment-variables]] — read-only names (`PUBLIC_STOREFRONT_API_TOKEN`, `PRIVATE_STOREFRONT_API_TOKEN`, `PUBLIC_STORE_DOMAIN`, `PUBLIC_API_ORIGIN`, `SESSION_SECRET`); key rules; the 50-variable cap; `batchSetNitrogenEnvironmentVariables` and `env push`.
- [[headless-legacy-vs-nitrogen]] — the paths the platform keeps on a routed domain (`/robots.txt`, `/llms.txt`, sitemap, feeds, checkout, payments); 301 redirects; the primary-domain redirect; e-mail links; languages; the private store.
- [[headless-seo]] — titles, canonicals, `noindex`, structured data, robots.txt and 301s on the storefront itself.
- [[headless-api-caching]] — where product reads come from; how long the storefront keeps API answers and pages.

**The Storefront API**

- [[headless-storefront-api]] — `/api/sf` GraphQL endpoint (POST + GET + signed file links + playground); required headers; public vs private tokens.
- [[headless-storefront-api-scopes]] — what each token may read and change; stock counts server-only; `ACCESS_DENIED`.
- [[headless-email-link-pages]] — pages behind the store's e-mail links (order, unsubscribe, tracking, review invitation, carts, files) and campaign links.
- [[headless-storefront-limits]] — per-visitor limits and `THROTTLED`; list caps and their refusals; page sizes; the return flow's code; `X-Request-Id`.
- [[headless-customer-accounts]] — the 6-digit e-mail code; the customer token; registration through the API; sign-in refusals.
- [[headless-sign-in-methods]] — a code that says whether it went out; sign-in by e-mailed link and with Google; e-mail confirmation and change; sign-out.
- [[headless-account-pages]] — Buy again (`cartAddFromOrder`) and the Membership app's member pages.
- [[headless-wallet-gift-cards]] — gift cards by link, redeeming, the wallet's balance and activity, top-ups, paying a cart from the wallet.
- [[headless-customer-subscriptions]] — a signed-in customer's subscriptions: reading them, `allowedActions`, skip, move, pause, resume, cancel and changing the products.
- [[headless-catalogue-reads]] — linked and related products, product tabs, quantity tiers, categories, `node`, import ids; what is left out; the private store and prices for signed-in customers.
- [[headless-product-recommendations]] — `productRecommendations`: the kinds, `first`, `context`, `fallback`.
- [[headless-product-listing-order]] — the default order of product listings, what each `sortKey` does, listing smart collections, `listingIndexing`.
- [[headless-listing-filters]] — filters by label, banner, campaign and tag; `anyOf`; `marketingFilters` for an "Offers" page; facet counts; categories with a listing's products.
- [[headless-search]] — `predictiveSearch`, `search` and Aura Search: `engine`, `Shop.auraSearch`, click reports, search credit, the variant shown.
- [[headless-cart-rules]] — warnings; required and measured customizations; swaps; the 50-line rule and 250-line cap; a customization's file; who the buyer is; discounts on the cart.
- [[headless-offers]] — cross-sell and up-sell: `offerHistory`, taking an offer, counting views and dismissals.
- [[headless-checkout-delivery-payment]] — delivery address, courier quotes, pickup points, slots and payment methods on the storefront's own checkout.
- [[headless-checkout-submit]] — `checkoutUrl`, `cartSubmitForCompletion`, consents, retries; after the order; CloudCart Pay's embedded form; fast order.
- [[headless-cloudcart-pay]] — CloudCart Pay's express buttons: when to show them, Apple Pay and `X-Storefront-Host`, the wallet e-mail rule, settling a cart.
- [[headless-analytics-consent]] — `analyticsEventPublish`, event ids, what a refusal stops, the `cookieConsent` banner.
- [[headless-marketing-pixels]] — the pixels in the browser, the Google Ads and Meta purchase, Google Consent Mode v2.

## Why it matters to the merchant

**Nitrogen is built for full design freedom, and a merchant who wants a design of their own goes here**, not to a theme's templates ([[nitrogen-vs-themes]]). Together with metafields and metaobjects ([[metafields-metaobjects]]), it gives a fully custom, interactive store on modern technology, whose content the merchant still manages from the admin. Two scenarios lead merchants to it:

- **Custom UX requirements standard themes cannot deliver** — non-standard catalogue layouts, interactive components (configurator, comparison tool), heavy frontend integrations, or a modern frontend stack the merchant's team already uses.
- **Multi-touchpoint commerce** — one CloudCart backend behind several surfaces: a website, a native app, an in-store screen, a chatbot. Each consumes the same Storefront API — see [[headless-storefront-api]].

The trade-off is that the storefront is code: it starts from the starter ([[headless-starter]]), and an AI agent with the `cloudcart-nitrogen` skill or a developer changes it. A merchant who wants no code, agent or developer installs a standard theme.

## Scope

What this cluster covers:

- Nitrogen as CloudCart's official headless system, and Nova hosting.
- The Storefront API: tokens, sign-in, limits, and the rules of its catalogue, filters, search, cart, offers, checkout and analytics.
- Deployment methods, variables and deployment history.
- Coexistence with the store's theme, and what a routed domain keeps on the platform.

What it does NOT cover:

- How to write the storefront's code — that is the `cloudcart-nitrogen` skill's job ([[headless-starter]]).
- The Storefront API's GraphQL types and field lists — introspection answers those.

## Contrasts

- **Nitrogen vs standard theme** — see [[nitrogen-vs-themes]] for the comparison, [[headless-nitrogen-overview]] for coexistence rules and [[headless-legacy-vs-nitrogen]] for the surface gap map.
- **Storefront API tokens vs deployment tokens** — different tabs, different rules. See [[headless-storefront-api]] vs [[headless-deployment-methods]].
- **Command line vs GitHub** — locked at creation, can't switch. See [[headless-deployment-methods]].
- **A pull request vs a deploy** — only production is served, and a pull request is built, never deployed (by the workflow written since 14.10.2026). See [[headless-deployment-methods]].

## Where it applies

- **Admin surfaces** — [[nitrogen]], [[nitrogen-storefronts]], [[nitrogen-create-storefront]], [[nitrogen-storefront-overview]], [[nitrogen-deployments]].
- **Outside the admin** — the `cloudcart` CLI, the merchant's GitHub repository, the storefront's `{slug}.cloudcart.dev` address or a routed domain, the merchant's local environment.
- **Cross-feature** — [[customer]] (sign-in), [[domain]] and [[settings-domains]] (a domain joins the store before it is routed), [[seo-handling]], [[plan-gates]], [[multi-language]] (each language is its own store).

## Related

- [[nitrogen-vs-themes]] — Nitrogen compared with a standard theme.
- [[nitrogen]] — Nitrogen admin hub.
- [[settings-domains]] — where a domain joins the store.
- [[metafields-metaobjects]] — the store's own fields and content types, shown on Nitrogen storefronts.
- [[metafields-nitrogen]] — reading metafields and metaobjects on a Nitrogen storefront.
- [[json-api-v2]] — the OTHER GraphQL endpoint and how it differs.

## Open Questions

_None._ Aspect-specific open questions are on each sub-page.
