---
type: feature
nav_path: "Design → Nitrogen → (storefront)"
route_name: nitrogen.storefront.overview
route_path: /admin/nitrogen/:storefrontId, /admin/nitrogen/:storefrontId/general, /admin/nitrogen/:storefrontId/environment, /admin/nitrogen/:storefrontId/nova, /admin/nitrogen/:storefrontId/api, /admin/nitrogen/:storefrontId/domains
aliases: ["Nitrogen Domains tab", "Route to this storefront", "Back to the store theme", "Route a domain to Nitrogen", "DNS not managed by CloudCart", "Пренасочване на домейн към витрината"]
tags: [nitrogen, storefronts, headless, domains]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 4
---

> Part of [[nitrogen-storefront-overview]].

# Nitrogen storefront page — Domains tab

## Purpose

The **Domains** tab of a Nitrogen storefront: which of the store's domains this storefront or the theme serves, and how to route a domain to the storefront or send it back to the theme.

## Where to find it

**Design → Nitrogen** → a storefront's box ([[nitrogen-storefronts]]) → **Domains** (`/admin/nitrogen/:storefrontId/domains`).

## What the merchant can do here

- Route a store domain to the storefront with **Route to this storefront**.
- Send it back with **Back to the store theme**.

## Settings & fields

### Domains

*"Route a store domain to this storefront. The admin panel, images, checkout and payment callbacks keep working — they stay on the platform."* Columns **Domain**, with a **Primary** badge on the store's primary domain, and **Serves**. Empty: *"No domains found for this store."*

| Serves | Meaning | Action |
|---|---|---|
| **Routed to this storefront** | Visitors of the domain see this storefront. | **Back to the store theme** |
| **Store theme** | The theme serves it, and it can be routed. | **Route to this storefront** |
| **DNS not managed by CloudCart** | *"Move this domain's DNS to CloudCart (Cloudflare) before it can serve the storefront."* | None |
| **CloudCart service domain** | *"This is your CloudCart platform address. The storefront already has its own address on cloudcart.dev."* | None |

## Business rules

### Routing a domain

**Route to this storefront** opens a confirmation listing what keeps working on the same domain, and warns: *"Make sure the storefront covers your store URLs (products, categories, pages) before switching, and deploy it again after switching so it picks up the new domain."* It also warns about links in the store's e-mails ([[headless-legacy-vs-nitrogen]]). The refusals, `www.` handling and the variables that change are on [[headless-nova-platform]]. The paths the platform keeps are on [[headless-legacy-vs-nitrogen]].

**Back to the store theme**: *"will be served by the store's theme again. The Nitrogen storefront stays reachable on its own address."*

## Related

- [[nitrogen-storefront-overview]] — the storefront page and its other tabs.
- [[headless-nova-platform]] — hosting, address, routing a domain.
- [[headless-legacy-vs-nitrogen]] — the paths the platform keeps, links in e-mails.
- [[settings-domains]] — where a domain joins the store.

## Open questions

_None._
