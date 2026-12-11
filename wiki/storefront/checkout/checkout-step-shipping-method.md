---
type: storefront-page
nav_path: "Storefront → Checkout → Shipping method step"
route_name: checkout.shipping
route_path: /checkout/shipping
themes_using: [all]
aliases: ["Checkout shipping method", "Shipping provider radio", "Shipping quotes", "Delivery date picker", "COD allowance", "Стъпка метод доставка", "Доставчик", "Запази и продължи напред"]
tags: [storefront, checkout, shipping, providers, quotes, delivery-date]
plan_gates: []
created: 2026-06-12
updated: 2026-12-11
source_count: 3
---

> Part of [[checkout]]. Follows [[checkout-step-shipping]]; precedes [[checkout-step-payment]]. The delivery-date sub-block is documented on [[checkout-step-time-slots]].

# Checkout — Shipping method step (provider × service)

## Purpose

After the customer picks WHERE the order goes ([[checkout-step-shipping]] + [[checkout-step-shipping-address]] / [[checkout-step-shipping-pickup]]), they pick the actual **shipping method** — a provider+service combination with a calculated price and delivery date. This step is fully dependent on the address — every method is quoted live against the chosen address through the [[shipping-calculation]] pipeline.

## URL & route

See `route_name` and `route_path` in frontmatter. This is a sub-section of [[checkout]] — the parent `/checkout` page hosts these step containers; container reload routes are listed under "Where to find it".

## How it loads

A sub-region of `/checkout` ([[checkout-page-routing]]), GET-reloaded on step transitions.

## Where to find it

Below the shipping-address step on `/checkout`. DOM: `<div class="cc-checkout-step cc-checkout-step-shipping js-checkout-shipping">`. Container reloads via `data-ajax-box="{route('checkout.shipping')}"` whenever the address changes upstream.

## What the customer sees

A radio accordion — one row per available provider × service. Each row carries:

- **Provider icon** (`$m->getImage('150x150')`).
- **Method name**, and when the courier returns one service, that service's name in brackets after it: *Method name (Service name)*. The method name is the one the merchant sets for the method; the service name is the courier's own, with no rename field in the admin. A custom method shows its **Description** under the name ([[settings-shipping-edit-panel]]); a courier row shows no description, only the courier's note when it sends one. With several services the row shows *"from"* and the lowest price, and the services open below it.
- **Computed price** for this cart on this address (from [[shipping-calculation]]). A free delivery, whether from a zero rate or from the free-delivery threshold, shows as a zero amount in the store's money format here and in the summary's shipping row; there is no "Free" label.
- **Delivery date / window** (e.g. *"Tomorrow"*, *"Tue 18 June"*, *"3–5 business days"*).
- **COD-allowance hint** when the provider supports COD AND the cart is COD-eligible — surfaces in the per-row description.

When the chosen method has the **Delivery time** app (`apps-shipping-hours`) configured, a per-service **date + time-slot picker** appears below the row — see [[checkout-step-time-slots]] for the full tab-and-slot grid.

## Where the list comes from — the quote pipeline

The controller hydrates `$managers` for each shipping provider that:

1. **Supports the chosen channel** (address / office / locker / marketplace) AND
2. **Passes the geo-zone filter** for the customer's address (the platform code) AND
3. **Returns a quote** for the cart's subtotal + weight + product categories.

For each surviving provider, the per-service quotes are gathered via `$m->hasCheckoutQuotes && $m->getCheckoutQuotes`. If a provider has more than one service, the row expands into a sub-accordion of sibling services with per-row prices.

The full per-stage calculation (geographic eligibility, rate model, cart-tier matching, carrier-API quote, free-shipping check) is documented in [[shipping-calculation]] and split aspects.

## COD-allowance per quote

Each quote carries a boolean `allowance_cash_on_delivery` flag, returned by the carrier or set by the merchant's per-method config. The flag drives two downstream behaviours:

- **The "Cash on delivery" payment method** appears on the next step only when BOTH the chosen method supports cash on delivery (`supportsCashOnDelivery`) AND its quote allows it (`allowanceCashOnDelivery`). If either is false, COD is dropped from the payment list — see [[checkout-step-payment-filtering]].
- **The per-row COD hint** in the description shows the customer they can pay on delivery if they pick this method.

"Pay on place" (POP) needs `supportsPayOnPlace` and a quote for the chosen method.

## Settings & fields

- **Settings → Shipping** ([[settings-shipping]]) — provider catalogue + per-method enablement, custom rate rows, free-shipping rules.
- **Settings → Cart** ([[settings-cart]]) — `checkout_hide_single_shipping` (auto-pick when only one method is available); `shipping_provider_recalculate` semantics.
- **Per-product / per-category restrictions** ([[products-categories-cart-restrictions]]) — categories can limit which shipping providers are offered.
- **Geo zone filtering** ([[geo-targeting-zones]]) — each provider scopes itself to one or more zones.

## Business rules

- **Re-quote on every address change.** The controller re-runs the quote pipeline whenever the shipping address step submits — so changing the city OR the channel (address → office) re-fetches every method's quote.
- **Re-quote on payment change too.** Every payment pick asks the chosen courier (Speedy, Econt and the others alike) for a new quote of the chosen service for that payment; the row and the summary reload. See [[checkout-step-payment]].
- **A method that returns no quote is silently dropped.** Carriers that error out (API down, address not serviceable, etc.) don't surface an error to the customer — their row simply doesn't appear. Support tickets *"this carrier is missing"* often trace to a carrier-API failure logged in the platform error log.
- **The "Save & continue" button is disabled if no method is active.** When the cart has no shipping method yet, the provider set as **Choose a default shipping provider** on [[settings-cart-payment-shipping-defaults]] starts out selected; otherwise the customer picks one.
- **One method left.** When only one courier remains, it is saved on the cart as the shipping provider (except when it has delivery dates from the Delivery time app). With `checkout_hide_single_shipping` on, the browser also ticks that method and submits the step by itself when the step opens in the normal flow with one courier and one service, and no delivery dates; it does not happen on a page reload or when the shopper reopens the step with **Edit**.
- **After saving**, the step collapses to a summary row (method, service and price) with **Edit** / **Редактирай**; Edit reopens it in a side panel headed **Доставчик** (*Shipping method*), which loads the same list again — *Зареждане…* (*Loading*) shows while the prices are fetched — with the button **Запази и продължи напред** ([[checkout-page-steps]]).

## Storefront behaviour

See [[checkout-flow-storefront-backend-bridge]] for the reload-fragment map.

## JavaScript behaviour

The container uses the universal checkout JS hooks — `.js-form-submit-ajax-new` (intercepts form submit, processes JSON response), `.js-checkout-hash-reload` (URL hash → auto-reload on page entry), `cc.checkout.step` event. Full catalogue: [[checkout-page-javascript]].

## Customisations available to the merchant

Merchant-controlled settings affecting this section are listed under "Settings & fields" above. Full theme-wide customisation catalogue: [[checkout-page-customisation]].

## Theme variations

Shared from the global checkout templates; every theme shows the same step unless it overrides it.

## Known issues / by-design vs bug

None recorded.

## Related

- [[checkout]] — hub.
- [[checkout-step-shipping]] — previous step (channel picker).
- [[checkout-step-shipping-address]] / [[checkout-step-shipping-pickup]] — the address input that drives quoting.
- [[checkout-step-payment]] — next step; payment list is filtered by the chosen method's flags.
- [[checkout-step-time-slots]] — delivery-date picker that appears below a method row when `apps-shipping-hours` is configured.
- [[shipping-calculation]] — the full quote pipeline (geo / rate model / cart-tier / carrier API).
- [[settings-shipping]] — provider + method admin.
- [[shipping-provider-mechanism]] — provider integration contract.
- [[geo-targeting-zones]] — zone filtering of providers.
- [[products-categories-cart-restrictions]] — category-level shipping restrictions.
- [[apps-shipping-hours]] — delivery-time / time-slot app.
- [[settings-cart]] — `checkout_hide_single_shipping`.

## Open questions

None.
