---
type: feature
nav_path: "Marketing → Cross Sell & UpSell → Cross Sell → List offers"
route_name: admin.cross_sell.list
route_path: /admin/marketing/cross-sell, /admin/marketing/cross-sell/diagram/:id
aliases: ["Cross Sell", "Cross-Sell", "UpSell", "Cross Sell & UpSell", "Cross sell offers", "Свързани продукти", "Кръстосани продажби"]
tags: [marketing, cross-sell, upsell, recommendations, offers]
plan_gates: ["cross_sells"]
created: 2026-05-22
updated: 2026-12-11
source_count: 8
---
# Cross-Sell & UpSell

## Purpose

The **Cross-Sell & UpSell** module is the merchant's tool for **conditional product recommendations** at key purchase moments. Different from [[apps-cart-rules]] (which applies discounts conditionally), Cross-Sell shows **product offers** to customers based on triggers like "added a specific product to cart" or "reached checkout".

The two terms in the title:
- **Cross-sell**: "Customers who bought X also bought Y" — suggest COMPLEMENTARY products (e.g., laptop → laptop bag).
- **UpSell**: "Consider this BETTER version of X" — suggest HIGHER-TIER alternatives (e.g., 128GB phone → 256GB version).

Both run through the same engine — the merchant declares offers + the platform surfaces them at the configured trigger moment.

This is the **hub page** for the Cross-Sell cluster. It carries the high-level definition + plan gates; the configurable fields, trigger model, display modes, discounts, filters, and view-tracking mechanics each live in their own aspect page (see below). The [[apps-up-cross-sell]] gateway app redirects merchants here.

## Sub-pages (in this cluster)

This module is split into 6 aspect pages.

- [[cross-sell-offer-form]] — the create/edit modal: **General settings** tab (texts, design, date range) and where the **Products and Rules** boxes are documented.
- [[cross-sell-trigger-events]] — the 6 selectable trigger events (`add_to_cart` … `return_page`) + the target condition fields (product / category / vendor / collection / cart / payment method).
- [[cross-sell-display-discounts]] — Popup vs Add-to-cart display modes; the four discount types (`fixed` / `percent` / `shipping` / `free_product`) and how the line discount is kept or dropped.
- [[cross-sell-filters-limits]] — hide-cart-products / hide-out-of-stock filters; the Number of offers list (up to 10); `max_user_views = 0` = unlimited; the auto-add force-lock.
- [[cross-sell-view-tracking]] — cookie-based per-browser view cap, dismissal cookie, popup randomisation, the per-render view counter, on-delete cart cleanup.
- [[cross-sell-vs-cart-rules]] — how the engine compares to [[apps-cart-rules]]; the plan gates (`cross_sells`); the gateway app + middleware.

The **list view** (columns, filters, bulk actions, empty state) lives on its own page: [[marketing-cross-sell-list]].

## Where to find it

Sidebar → Marketing → **Cross Sell & UpSell** dropdown → **Cross Sell** → **List offers** (or **Create new offer**); the same dropdown holds **Upsell** (**List offers**, **Create new offer**) and **Settings**. Direct URL: `/admin/marketing/cross-sell`.

Its screens are the offer **list view** ([[marketing-cross-sell-list]]), the create / edit **offer form** ([[cross-sell-offer-form]]) and the **diagram page** of an offer ([[marketing-up-sell-diagram]] documents the same page shape). The module needs the **Up/Cross-Sell app** installed ([[apps-up-cross-sell]]).

The "Add Cross Sell" button routes to the visual **offer editor** (the diagram page) at `/admin/marketing/cross-sell/diagram/:id` — the same page shape UpSell uses, see [[marketing-up-sell-diagram]].

## What the merchant can do here

- **Create / edit offers** in a two-tab modal — titles, design, date range, trigger conditions, offered products, product settings and discount. Full breakdown on [[cross-sell-offer-form]].
- **Pick a trigger event + targets** — choose one of 6 events and scope it to products, categories, vendors, smart collections, the cart amount or the payment method. See [[cross-sell-trigger-events]].
- **Pick a display mode + discount** — show a popup or silently auto-add to cart, and optionally attach a discount to the offered product. See [[cross-sell-display-discounts]].
- **Tune filters + limits** — hide already-in-cart / out-of-stock products, cap how many products show, cap how many times a customer sees the offer. See [[cross-sell-filters-limits]].
- **Manage the list** — activate / deactivate / delete in bulk, read per-row performance metrics. See [[marketing-cross-sell-list]].

What the merchant CANNOT do here (cluster-wide gaps):
- **Manage offers by API** — offers are created and edited only here. A Nitrogen storefront shows and takes them through the Storefront API ([[headless-offers]]).
- **No multi-language preview** — the offer title / description is single-language; storefront language switching reuses the same text.
- **No analytics dashboard** beyond the list-row metrics.
- **No priority field** — when several offers match the same event, the winner is picked at random (see [[cross-sell-view-tracking]]).

## Settings & fields

The full field set is documented per aspect:

| Form section | Aspect page |
|---|---|
| General settings tab (offer settings, texts, design, date range) | [[cross-sell-offer-form]] |
| Products and Rules → Target (event + conditions) | [[cross-sell-trigger-events]] |
| Products and Rules → Conditions for display, Discount | [[cross-sell-display-discounts]] |
| Products and Rules → Product settings | [[cross-sell-filters-limits]] |

## Business rules

- **Trigger-action structure** mirrors [[apps-cart-rules]] — a Trigger (target) condition list + an Action (offered products) condition list — but Cross-Sell fires RECOMMENDATIONS, not discounts. See [[cross-sell-vs-cart-rules]].
- **Cross-Sell and UpSell are separate engines with the same style of offer editor** — each offer is edited on its own diagram page ([[marketing-up-sell-diagram]] for UpSell; the Cross-Sell equivalent at `/admin/marketing/cross-sell/diagram/:id`). There is no shared multi-step tree — each offer stands alone, and the current editor does not create follow-up ("yes") offers; an offer that already has one keeps it ([[cross-sell-display-discounts]]).
- **Wallet top-ups and gift cards** are neither offered nor trigger an offer ([[wallet-gift-instrument-checkout]]).
- **Bundles** can be picked in the product conditions, but the storefront leaves bundle products out when it matches offers: a bundle in the cart does not meet a target condition, and a bundle is never offered.
- **Per-offer plan cap** — UpSell and Cross-Sell offers count against **separate** numeric counters (`cross_sells` vs `upsells`). See [[cross-sell-vs-cart-rules]] + [[marketing-up-sell-list]].
- The detailed engine-level rules (event list, target types, discount rules, auto-add filters, view-cap cookie semantics, randomisation, on-delete cleanup) live on the aspect pages linked above.

## Related

- [[cross-sell-offer-form]] — the create/edit form (aspect).
- [[cross-sell-trigger-events]] — events + targets (aspect).
- [[cross-sell-display-discounts]] — display modes + discounts (aspect).
- [[cross-sell-filters-limits]] — filters + limits (aspect).
- [[cross-sell-view-tracking]] — view-cap + randomisation (aspect).
- [[cross-sell-vs-cart-rules]] — engine comparison + plan gates (aspect).
- [[marketing-cross-sell-list]] — the list view (columns, filters, bulk actions).
- [[marketing-up-sell-list]] — sister UpSell list; separate `upsells` cap.
- [[marketing-up-sell-diagram]] — the offer editor / diagram page (same page shape for Cross-Sell and UpSell).
- [[apps-up-cross-sell]] — gateway app; redirects merchants here.
- [[apps-cart-rules]] — sister conditional rule engine (discounts vs recommendations).
- [[marketing-discounts]] — discount records that may be referenced.
- [[products-products]] / [[products-categories]] / [[products-vendors]] / [[products-tags]] / [[products-smart-collections]] — record types referenced in conditions.

## Plan gates

This feature is gated by these plan-features (see [[plan-gates]], [[plan-vs-feature-pack]], [[plan-features]]):

| Mapping | Shape | What it controls |
|---|---|---|
| `cross_sells` | Numeric | Per-plan cap on the number of Cross-Sell offers (counted against the platform code). Also listed in `restrict.creating` — when the cap is hit, the platform's standard plan-limit error blocks new creates. Extendable via feature pack. |

When over the cap, saving a new offer is refused with only a generic *"Unexpected error. Please try again later"* ([[cross-sell-list-plan-budget]]); the plan's page for the feature is [[plan-features]]. The [[apps-up-cross-sell]] app must also be installed. See [[cross-sell-vs-cart-rules]] for the full gate stack.

## Open questions

No outstanding questions.
