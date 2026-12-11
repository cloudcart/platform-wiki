---
type: feature
nav_path: "Sidebar → Services → Routes & entry points"
route_name: admin.services.list
route_path: /admin/services
aliases: ["Services routes", "Services entry points", "admin.services.order"]
tags: [services, routes, navigation, admin-promo]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[services]]. See the hub for related aspects (catalog, purchase flow, billing cycles, catalog controls, known gaps).

# Services — routes & entry points

## Purpose

This page maps the routes under `/admin/services/*` and the **three entry-point paths** that lead to a service being charged.

## Where to find it

This is the navigation / routing reference for the screens documented in [[services-catalog]] and [[services-purchase-flow]]. The merchant does not see "Routes" as a menu — this page is the LLM's lookup for "which URL does what".

## What the merchant can do here

Nothing directly — this is the routing reference. The merchant interacts via the screens those routes back. The three entry-point paths are:

1. **Direct browse from the catalog** — sidebar → Services → tick services → Order.
2. **Single-service catalog link** — clicking the inline `Order` link on an individual service row at `/admin/services/order/{id}`.
3. **In-app flow** — paid mailboxes, which bypass the catalog and use the store's cart and `/admin/checkout`.

## Settings & fields

The route map under `/admin/services/*`:

| Route | Method | Route name | What it does |
|-------|--------|------------|--------------|
| `/admin/api/core/services` | GET | `admin.services.list` | The JSON list of services read by the Services tab at `/admin/plan-services` ([[plan-services]]); `/admin/services` itself is no longer a page. Ticked services are bought there with **Buy selected services ({count})**, which opens a buy panel, not a `/admin/services/*` endpoint. |
| `/admin/services/order/{id}` | GET | `admin.services.order` | Single-service catalog link. Seeds `session('promo') = ['service' => [id]]` and a `googleProducts` flash, then redirects to `admin.promo.purchase` (the shared admin-promo checkout). |

## Business rules

### One checkout for catalog services; mailboxes use the store cart

Catalog services go through the admin-promo checkout, driven by `session('promo')`: the catalog's Order button and the single-service link `/admin/services/order/{id}` both end at `admin.promo.purchase`. There is no `/admin/services/purchase` or `/admin/services/buy` route, and nothing in the admin parks a `service_order` session blob. Paid mailboxes put the mailbox service in the store's cart and open the checkout at `/admin/checkout` (see below).

### Catalog Order button POSTs to `admin.promo.services`

The catalog's `<form id="serviceForm">` POSTs ticked `service[]` checkboxes to **`admin.promo.services`** (the shared admin-promo checkout). Multi-service ticks all go through this one POST. The merchant sees the admin-promo confirmation screen.

### `/admin/services/order/{id}` is single-service, still admin-promo

The single-service catalog link (the per-row inline `Order` link) handler:

1. Loads the service by ID.
2. Puts `session('promo') = ['service' => [<service_id>]]` and flashes `googleProducts`.
3. Redirects to `admin.promo.purchase`.

So this catalog link routes into the admin-promo flow as well.

## How it works (verified against backend)

### Mailbox purchase

Mailboxes on the discontinued Emails screen do not go through the services routes. A row's **Activate** or a larger **Quota** puts the mailbox service in the store's cart and opens the checkout at `/admin/checkout`; once paid, the mailbox is activated or resized and the merchant returns to Settings → Emails — see [[settings-emails-billing]].

## Related

- [[services]] — hub.
- [[services-catalog]] — list view; where the Order button + `order/{id}` single-service link live.
- [[services-purchase-flow]] — the earlier `service_order` confirmation and Pay Now step.
- [[services-billing-cycles]] — what `SiteSubscription` records the Pay routes create.
- [[services-known-gaps]] — gaps in the route-level guard rails.
- [[billing-invoicing]] / [[billing-cards]] — preconditions enforced at the Pay step.

## Open questions

- Confirm the exact serialised shape of `session('promo')` for the admin-promo flow `(verify)`.
