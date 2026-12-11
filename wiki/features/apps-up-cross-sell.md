---
type: feature
nav_path: "Apps → Up/Cross-Sell"
route_name: apps.up_cross_sell.settings
route_path: /admin/apps/up_cross_sell
aliases: ["Up Cross Sell", "Up Cross Up Sell", "Upsell", "Cross-sell", "UpCrossUpSell", "Upsell/Cross-sell", "no enable disable button", "app has no active toggle"]
tags: [apps, marketing, upsell, cross-sell, conversion]
plan_gates: []
created: 2026-05-22
updated: 2026-12-11
source_count: 3
---
# Up/Cross-Sell

## Purpose

**Up/Cross-Sell** integration — enables the **Marketing → Cross Sell** feature on the storefront. Lets the merchant configure conditional product recommendations shown to customers:

- **Cross-sell**: "Customers also bought" or "Frequently bought together" — products offered when a product is added to the cart, on the cart page, at checkout and on the thank-you page.
- **Upsell**: "Consider this higher-tier alternative" — premium / larger / better product variants suggested.

The app is mainly an **installation gateway** — once installed, it opens `/admin/marketing/cross-sell` where the merchant manages the actual rules in the Vue Cross-Sell & UpSell manager.

> **No on/off control — this app has no "active / inactive" state.** Once it is installed it simply works; there is no Enable / Disable button and no "Activate application" switch on its screen. So *"the app is disabled"* is never the explanation for it not working — check its own settings, credentials, or plan access instead, and use **Uninstall** if the merchant genuinely wants it off.
>
> What *can* be switched off is an individual **offer** — every Cross-Sell / UpSell offer has its own per-row Active toggle, see [[marketing-cross-sell-list]].

## Where to find it

Sidebar → Apps → install → **Up/Cross-Sell**. The route is `/admin/apps/up_cross_sell`. On install, the merchant is taken to `/admin/marketing/cross-sell` (the management UI).

The management UI is the Vue **Cross-Sell & UpSell** module — its screens are documented on:
- [[marketing-cross-sell-list]] — the offer list.
- [[cross-sell-offer-form]] — create / edit an offer.
- [[marketing-up-sell-diagram]] — the visual diagram editor (shared by Cross-Sell and UpSell).

## Aspect pages

- [[apps-up-cross-sell-how-it-works]] — how offers behave once the app is installed: separate Cross-Sell and Up-Sell offer types and the 2026 navigation, trigger events, popup vs add-to-cart display, random choice among matching offers, re-order links, visibility checks, and silent error logging.

## What the merchant can do here

### Install gateway
On click in the App Store, the platform:
1. Installs the Up/Cross-Sell app.
2. Takes the merchant to `/admin/marketing/cross-sell` (the management UI).

### Actual management (in `/admin/marketing/cross-sell`)
The merchant configures:
- **Cross-sell rules**: when product X is viewed / added to cart, show products Y / Z as suggestions.
- **Upsell rules**: when product X is viewed / added to cart, show higher-tier alternative product W.
- Filtering rules (by category, vendor, tag, custom conditions).
- Bulk rule operations.

Behavior is similar in spirit to [[apps-cart-rules]] (trigger + action) but specifically for product-recommendation surfacing rather than discount application.

### What the merchant CANNOT do here
- Configure rules from THIS apps page — it's a redirect/gateway only.
- Use this without installing the app first.
- **Deactivate the app while keeping it installed** — there is **no on/off toggle**: install = active, uninstall = inactive.

## Settings & fields

The actual settings live in the Vue Cross-Sell & UpSell manager at `/admin/marketing/cross-sell`. The offer fields are documented on [[marketing-cross-sell]] (hub) and [[cross-sell-offer-form]].

## Business rules

### Install gateway model

This app is essentially a gateway that:
1. Marks the app as installed.
2. Opens the Cross-Sell & UpSell manager at `/admin/marketing/cross-sell`.

The actual functionality lives in the Marketing module, not in the App's own code.

**The app has no active/inactive toggle of its own.** Its only state is installed-or-not: **installed = active; not installed (removed) = inactive.** Unlike most apps, there is no separate "activate / deactivate the app" switch — installing it makes it active, removing it makes it inactive. (This is distinct from the per-offer **Active** toggle on individual cross-sell / upsell rules in [[marketing-cross-sell]], which activates / deactivates one offer, not the app.)

### Distinct from Cart Rules

| Feature | Purpose |
|---|---|
| [[apps-cart-rules]] | Conditional DISCOUNTS at cart/checkout. |
| **Up/Cross-Sell** | Conditional product offers shown around the cart, checkout and thank-you page. |

Both are trigger-action systems but solve different conversion problems.

### Storefront placement

Cross-sell offers show as a pop-up window (or are added to the cart outright) at the moments set by each offer's event: an add to cart, the cart page, the checkout and its shipping / payment choice, and the thank-you page ([[cross-sell-trigger-events]]). An offer is never a block on the product page: an add-to-cart cross-sell opens when the shopper adds the product, from the product page as from anywhere else, and an up-sell opens before the product is added ([[product-detail-buying]]). The pop-up is opened by the storefront's shared scripts, so it is the same on every standard theme.

### Permission
Standard apps permission scope.

## Related

- [[apps]] — App Store hub.
- [[marketing-cross-sell]] — actual management UI (separate wiki page to be created).
- [[apps-cart-rules]] — sister conditional-rule engine (different scope — discounts vs recommendations).
- [[products-products]] — products tied together through Cross-Sell rules.
- [[products-smart-collections]] — collection-based product grouping.
- [[apps-up-cross-sell-how-it-works]] — verified offer behaviour behind the gateway.

## How it works (verified against backend)

Cross-Sell and Up-Sell are separate offer types, each offer's own **Event** decides when it fires, and when several offers match one is picked at random. The verified detail is on [[apps-up-cross-sell-how-it-works]].

## Open questions

(none — this is a gateway/redirect page. Full management documentation lives in [[marketing-cross-sell]].)
