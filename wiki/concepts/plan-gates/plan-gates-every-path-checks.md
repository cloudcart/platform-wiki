---
type: concept
nav_path: "Concept → Plan gates → Enforcement points & paywall → The same check on every path"
aliases: ["Plan limit via API", "Plan limit GraphQL", "The store's plan does not include the feature, or its limit is reached", "Plan gate on every path", "Plan gate on Nitrogen storefront", "hidden_products", "multi_variants", "301_redirect", "Достигнат лимит"]
tags: [billing, plans, gating, api, graphql, nitrogen, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 1
---

> Part of [[plan-gates]], an aspect of [[plan-gates-enforcement-points]]. One shared plan check on the admin, the admin GraphQL API, the JSON-API v2 and the storefronts: what each path answers and which checks now apply everywhere.

# Plan gates — the same check on every path

## Definition

A paid feature is checked by the same rule whichever way a change arrives, so an integration, an AI agent or a storefront cannot get round a gate the admin enforces.

## Scope

Covered: what each path answers, the table of checks that now apply on every path, and the storefront rules. The three enforcement points in the admin, the 402 payload and the paywall screen are on [[plan-gates-enforcement-points]].

## Contrasts

- **Before vs since November 2026** — before, several checks lived only in an admin screen; now one shared rule runs on every path.
- **A change into a gated state vs editing a product already in it** — only the change into the state is checked.

## Where it applies

### The same check on every path

Each paid feature is now checked by **one shared rule**, whichever way the change arrives: the admin screens, the **admin GraphQL API** (integrations and AI agents), the **JSON-API v2** (REST) and, where shoppers are concerned, the storefronts. Before November 2026 several checks lived only in an admin screen, so another path could get round them. What each path answers:

- **Admin**: the paywall described above (402, or the *"This feature is not enabled for your plan…"* message with the plans that include it).
- **Admin GraphQL API**: an error naming the feature, the allowance and how to buy it.
- **JSON-API v2**: HTTP **402** as a JSON:API error, *"The store's plan does not include the "{feature}" feature, or its limit is reached. Upgrade the plan or buy the feature."* ([[json-api-v2]]).

Checks that now apply on every path:

| Area | Rule |
|---|---|
| Discounts | Each kind needs its feature when it is created **and** when an edit turns a discount into another kind; switching a countdown timer on needs `urgency_timers`; the Code Pro batch size; the overall `total_discounts` count. See [[marketing-discounts]]. |
| Products | Making a product **hidden** takes one of the `hidden_products` slots (how many products may be hidden at once); making it **digital** needs `digital_products`; adding variant parameters needs `multi_variants`. Only a change *into* that state is checked, so a product kept after a downgrade can still be edited, shown or turned back. |
| Customer groups | The `customer_groups` count. A fault that refused every new group on plans with no group limit is fixed ([[customers-custom-groups-plan-gating]]). |
| Customer export | `customer_export` is checked again in the admin (the export screen had stopped passing the old check) and in the GraphQL API. |
| Product reviews | Adding reviews or questions by hand needs `product_reviews_added_rating`, in the GraphQL API as in the admin. |
| 301 redirects | Adding a redirect by hand needs `301_redirect`; an import adds new redirects only while the `301_automatic` limit has room, while rows that replace an existing redirect always go in ([[marketing-seo-301-redirects]]). |
| Orders (GraphQL) | Reading a single order is blocked, like the orders list, while the store is over its orders / revenue / traffic quota. |
| Blog | The `blog_categories` and `blog_articles` limits now count on every path (they were registered under wrong names before, so creation was not refused at the limit). |
| Paid page-builder blocks | Lookbook and Video Slider need their app's subscription ([[plan-gates-paid-apps]]). |

On the storefront:

- A **Nitrogen storefront** follows the plan's cart-and-checkout feature (`checkout`) like a classic theme: without it the cart and checkout answer that checkout is disabled.
- The **"Powered by CloudCart"** credit on a Nitrogen storefront follows the classic theme's rule: always shown while the plan does not include `brand_removal`, otherwise the merchant's choice ([[settings-general]]).
- At the plan's **customer limit**, a shopper registering on a Nitrogen storefront still gets through and the merchant gets an alert, as on a classic theme; before, registration and checkout failed there.

## Related

- [[plan-gates]] — hub.
- [[plan-gates-enforcement-points]] — enforcement points, the 402 payload and the paywall.
- [[plan-gates-paid-apps]] — paid apps and what happens when unpaid.
- [[json-api-v2]] — the REST API's 402 answer.
- [[admin-graphql-api]] — the admin GraphQL API.
- [[marketing-discounts]] — discount kinds.
- [[customers-custom-groups-plan-gating]] — customer group limits.
- [[marketing-seo-301-redirects]] — 301 redirects.
- [[settings-general]] — the "Powered by CloudCart" choice.

## Open Questions

None.
