---
type: feature
nav_path: "Apps → Up/Cross-Sell"
route_name: apps.up_cross_sell.settings
route_path: /admin/apps/up_cross_sell
aliases: ["How Cross-Sell works", "Cross-Sell offer behaviour", "Up Sell section", "Cross Sell section", "Cross-sell random rule", "Re-order with cross-sell link"]
tags: [apps, marketing, upsell, cross-sell, conversion, storefront]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 3
---
# Up/Cross-Sell — how it works

> Part of [[apps-up-cross-sell]]. Full management documentation lives in [[marketing-cross-sell]].

## Purpose

The behaviour behind the Up/Cross-Sell gateway, verified against the backend: how offers are organised, triggered, displayed, chosen and filtered on the storefront, and what happens when one fails.

## Where to find it

Sidebar → Apps → install → **Up/Cross-Sell**. The route is `/admin/apps/up_cross_sell`. On install, the merchant is taken to `/admin/marketing/cross-sell` (the management UI).

The management UI is the Vue **Cross-Sell & UpSell** module — its screens are documented on:
- [[marketing-cross-sell-list]] — the offer list.
- [[cross-sell-offer-form]] — create / edit an offer.
- [[marketing-up-sell-diagram]] — the visual diagram editor (shared by Cross-Sell and UpSell).

## What the merchant can do here

- Create Cross-Sell and Up-Sell offers in their own sections.
- Pick each offer's display mode and whether cart products are hidden from suggestions.
- Disable less-preferred offers to favour others.

## Settings & fields

The offer fields are documented on [[cross-sell-offer-form]]; the behaviour they drive is below.

## Business rules

### Up vs Cross — separate offer record types

Cross-Sell and Up-Sell are **two separate offer record types**, not one combined entity. The merchant creates Cross-Sell offers and Up-Sell offers separately, each with its own list view.

For the full management UI documentation, see [[marketing-cross-sell]].

### Redesigned navigation — separate Cross Sell and Up Sell sections (2026)

The management surface was reworked into **two distinct sections under Marketing**, each its own navigation group (both appear only once `up_cross_sell` is installed): Cross Sell at `/admin/marketing/cross-sell`, Up Sell at `/admin/marketing/up-sell`, both under the page header **Cross Sell & UpSell** with a **Global settings** button.

- **Cross Sell** — *List offers* (`marketing.cross_sell.offers`) + *Create new offer* (`marketing.cross_sell.create_offer`).
- **Up Sell** — *List offers* (`marketing.up_sell.offers`) + *Create new offer* (`marketing.up_sell.create_offer`).
- A shared **Settings** entry serving both.

The **Marketing dashboard** also shows promo bars — *"Try the new Cross Sell section"* / *"Try the new Up Sell section"* (*"We have redesigned the … section to make it easier for you"*) — pointing the merchant at the redesigned sections. The offer records themselves are unchanged; the redesign is about how Cross Sell and Up Sell are organised and reached.

### How offers are triggered
An offer's own **Event** decides when it fires (six events, [[cross-sell-trigger-events]]). The `add_to_cart` event hooks two internal storefront events, `cart.add.post` (Add to Cart) and `cart.product.quantity.post` (a quantity change); the other five are checked when the cart page, checkout or thank-you page renders, or when a shipping / payment method is picked. None of this is a merchant webhook: installing the app switches it on, and nothing is set in [[settings-hooks]].

### Installed is the only app state
The app has no active / inactive switch of its own: while it is installed its offers run, each according to its own **Active** status. Cross-Sell does not listen to order-status changes; its only post-order surface is the thank-you page (`return_page` event).

### Two display modes: popup OR add_to_cart
Each cross-sell rule has a `display_type` set to either:
- **`popup`** — a modal overlay is rendered with the cross-sell offer (using `modal-dialog-crosssell` class). The default cart side-panel is disabled when this fires.
- **`add_to_cart`** — the offered products are added to the cart; a popup of them shows only when **Display popup** = Yes ([[cross-sell-display-discounts]]).

### "Hide cart products from suggestions" toggle
Each cross-sell rule has a `hide_cart_products` flag. When ON, offered products already in the cart, however they got there, are left out of the suggestions ([[cross-sell-filters-limits]]).

### Random rule selection (when multiple match)
When multiple cross-sell rules match the current cart contents, the platform calls `inRandomOrder->first` — i.e., it randomly picks ONE rule to fire. There is no priority field, no sequential firing, and no "show two at once" mode. To favor specific rules, the merchant disables less-preferred ones.

### Cross-sell from existing order (re-order with same cross-sell)
The platform supports a "populate cart from order" flow — when the customer clicks a cross-sell link with `order_id` and `cross_sell` query parameters, the platform copies the original order's items into the new cart, then applies the cross-sell rule, then redirects to checkout. This is how the merchant builds "Re-order with X added" links from order-confirmation emails.

### Active cross-sells must pass three checks
Each cross-sell record is filtered through:
- **Active** — switched on, and today (store time zone) within its *Active from* / *Active to* dates.
- **Not on a "No" branch** — an offer placed on the "No" branch of an offer chain is not offered on its own.
- **Allowed for this browser** — the visitor has not yet seen it **Max views from customer** times and has not closed it with the cancel button (both counted in cookies of that browser).

There is no customer-group or login condition on a cross-sell offer: who sees it is decided by its event, its target conditions and these checks.

### No on/off switch; what uninstall keeps

Installed means on (above). Offers are switched off one by one with their own status.

**Uninstall** removes the app's global settings (single popup, default colours) and its add-to-cart hook, so add-to-cart cross-sells and all up-sells stop. The offer records are kept and come back on a reinstall. On the classic storefront the cart-page, checkout and thank-you cross-sells are not tied to the installed state: an active offer of those events keeps showing after an uninstall, while the Cross Sell and Up Sell screens are hidden. So offers are switched off **before** the app is uninstalled. A Nitrogen storefront stops every offer with the uninstall: without the app the Storefront API returns no offers ([[headless-offers]]).

### When the triggering product leaves the cart
Removing the product that triggered an offer leaves the lines the offer added in the cart. A cross-sell line keeps its offer price unless the offer has a cart-total condition that the rest of the cart no longer meets; then the line falls back to its own price. The cart re-checks this on every change.

### Errors silently logged
If a cross-sell rule query throws an exception, the platform logs it to its internal exception store and returns the original response unchanged — the cart action proceeds without showing the cross-sell. The customer never sees an error message; the merchant has to inspect the logs to find broken rules.

## Related

- [[apps-up-cross-sell]] — the install gateway.
- [[marketing-cross-sell]] — management UI hub.
- [[cross-sell-trigger-events]] — the six offer events.
- [[cross-sell-display-discounts]] — **Display popup** and discounts.
- [[cross-sell-filters-limits]] — hiding cart products from suggestions.
- [[settings-hooks]] — nothing to set there for Cross-Sell.

## Open questions

None.
