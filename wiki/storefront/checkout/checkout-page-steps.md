---
type: storefront-page
route_name: checkout
route_path: /checkout
themes_using: [all]
aliases: ["Order note", "Забележка към поръчката", "Free-shipping hint", "Edit step", "Редактирай"]
tags: [storefront, checkout, accordion, address, shipping, payment, summary]
created: 2026-06-10
updated: 2026-12-11
source_count: 9
---

> Part of [[checkout]]. See the hub for the other aspects (routing & middleware, submit & payment handoff, JavaScript hooks, merchant customisation).

# Checkout — steps, layout & what the customer sees

## Purpose

The region-by-region layout of the express (single-page accordion) checkout: the stacked steps, the order-summary side panel, and the note / consent / CTA elements. Routes: [[checkout-page-routing]]; place order: [[checkout-page-submit]].

## URL & route

All regions are served from route `checkout` at `/checkout`; the per-step render/save routes are in [[checkout-page-routing]].

## How it loads

The steps sequence is built server-side (see [[checkout-page-routing]]). Each step renders into one accordion section; the current step renders fully open, future steps render as empty placeholders.

## What the customer sees — at a glance

The checkout is a **single-column page** of stacked accordion steps on the left + a fixed **sidebar** on the right (slide-over on mobile). Page-level regions:

- **Mobile header** — store logo + cart-details toggle button.
- **Free-shipping hint** — a dashed text box with the "X left to free shipping" / "X остават за безплатна доставка" message, not a graphic bar (`sf.widget.cart.totals.nfy.%s_left_to_free_shipping`). It comes **only** from free-shipping discounts with an "orders over" amount ([[marketing-discounts-shipping]]), never from a courier's own *Minimum Order Value for Free Delivery*. The amount is the nearest such threshold minus the cart total before shipping (subtotal minus discounts, plus taxes counted before shipping). It shows in the checkout summary and, on mobile, under the cart button; in the cart page's totals (desktop only); and in the cart side panel (every screen size). The header cart dropdown does not show it. There is no on/off setting; it is hidden only when the Bumper Offer app's goal is free shipping.
- **Payment-cancelled flash** — error banner when the customer just returned from a cancelled payment gateway (`payment_canceled` session message).
- **Steps stack** (`js-checkout-container`) — accordion sections, one active at a time.
- **Sidebar** (`js-checkout-sidebar`) — order summary + discount-code + totals + messages, plus optional custom text widgets.

Each step has its own aspect page with the full per-template, per-field, per-endpoint detail:

| Step | Aspect page | What's documented |
|---|---|---|
| 1. Customer (authorize) | [[checkout-step-customer]] | guest / login / register / email-code tabs; `allowed_tabs` priority |
| 2. Shipping (channel picker) | [[checkout-step-shipping]] | address / office / locker / marketplace radio |
| 2a. Shipping → To address | [[checkout-step-shipping-address]] | saved-address list vs inline form; Google Maps gating; field catalogue |
| 2b. Shipping → To office / locker | [[checkout-step-shipping-pickup]] | typeahead + Google-Maps-vs-no-Maps fallback; carrier-merged autocomplete |
| 2c. Billing address | (gated by `checkout_hide_billing_address` / `checkout_require_billing_address`) | rendered as a sibling sub-accordion when "different billing" is on |
| 3. Shipping method | [[checkout-step-shipping-method]] | provider × service radio; COD-allowance; re-quote triggers |
| 3a. Time slots (per-method, when active) | [[checkout-step-time-slots]] | day-tab + slot-radio grid; capacity limit; auto-pick-provider |
| 4. Payment | [[checkout-step-payment]] | regular + credit groups; 8-stage filter pipeline; per-provider extras |
| 5. Place Order (terminal) | [[checkout-page-submit]] | redirect / popup / inline-tokenize per provider |
| → Right column | [[checkout-step-sidebar]] | 4 sub-sections + custom-text widgets + app-injection points |
| → Discount-code field | [[checkout-step-discount]] | two-path resolution; step-reset; reload semantics |
| → Bridge (storefront ↔ backend) | [[checkout-flow-storefront-backend-bridge]] | DOM → endpoint → cart-attribute → reload-fragment full map |

### Completed and not-yet-reached steps

A completed step collapses to a one-line summary row: the step heading, what was chosen (the address, or the shipping method with its price), a pencil icon and an **Edit** / **Редактирай** link. Edit reopens that step in a side panel over the checkout, with the step's own heading (the shipping method step's is **Shipping method** / **Доставчик**), its **Loading** / **Зареждане…** placeholder while courier prices load, and its **Save and continue** / **Запази и продължи напред** button. Steps not reached yet show only their heading as a placeholder.

### Order note and the last controls

The payment step ends with the customer's free-text note: the heading **Order note** / **Забележка към поръчката** (key `sf.checkout.ph.order_note`) over an empty 4-line field. The heading is the only text there; the field has no label or hint of its own, so a permanent notice above the field is written into that heading in [[settings-translations]]. Below come the terms checkbox, the consent checkboxes and the **Complete order** / **Завърши поръчката** button. The note is saved as the order's customer note. No setting hides or moves it.

## Storefront behaviour

- **Step transitions** — a "save and continue" submit on each step calls the relevant POST endpoint, which sets the cart's `step` attribute and returns the **updated steps HTML**. The form-submit AJAX pipeline reloads `.js-checkout-shipping-address`, `.js-checkout-shipping`, `.js-checkout-payment`, etc. as instructed by the response's `reload` array (see [[checkout-page-javascript]]).
- **Address fields** — with Google Maps one search field fills the address; without it country is a dropdown and region and city are typed ([[checkout-step-shipping-address]]).
- **Sidebar reload on step change** — the side panel's totals fragment reloads whenever a step changes — this keeps totals accurate as the customer picks shipping, switches address, etc.

## JavaScript behaviour

The accordion open/close, per-step radio expansion, and quote-box loading states are all driven by `.js-*` hook classes and `cc.*` events catalogued in [[checkout-page-javascript]]. The step regions on this page map to the `.js-checkout-authorize`, `.js-checkout-shipping-address`, `.js-checkout-billing-address`, `.js-checkout-shipping`, and `.js-checkout-payment` containers.

## Customisations available to the merchant

Layout-affecting settings that change what's rendered in each step:

- `checkout_hide_billing_address` / `checkout_require_billing_address` — control the billing-address step.
- `checkout_hide_address_map`, `checkout_hide_office_map`, `checkout_hide_locker_map` — hide the map per shipping type.
- `hide_marketing` — hides the marketing-consent checkbox.
- `payment_description` — `1` shows the per-provider description text in the payment step.
- `checkoutText` / `checkoutSideText` — custom side-panel text modules.

The form-fields config drives per-form (register / billing / shipping / customer) field visibility, required-ness, and order. The full settings + per-provider config catalogue is on [[checkout-page-customisation]].

## Theme variations

The step layout is shared from one global checkout template set; themes can override step fragments, the logo and the summary ([[checkout-page-customisation]]).

## Known issues / by-design vs bug

- **The order summary is recomputed at submit, not trusted from the rendered side panel** — even when the sidebar's totals fragment reloads, the final total is recomputed from the cart entity at submit-time (see the idempotency guard in [[checkout-page-submit]]).
- **`checkout_hide_single_shipping`** — works in the browser: when the shipping step opens in the normal flow with one courier and one service left (and no delivery dates), that method is ticked and the step submits itself ([[checkout-step-shipping-method]]).

## Related

- [[checkout]] — hub.
- [[checkout-step-customer]] / [[checkout-step-shipping]] / [[checkout-step-shipping-address]] / [[checkout-step-shipping-pickup]] / [[checkout-step-shipping-method]] / [[checkout-step-time-slots]] / [[checkout-step-payment]] / [[checkout-step-sidebar]] / [[checkout-step-discount]] — per-step aspect pages with full depth.
- [[checkout-flow-storefront-backend-bridge]] — DOM ↔ controller ↔ cart attribute map.
- [[checkout-page-routing]] — step machine + URL hash routing.
- [[checkout-page-javascript]] — JS hook catalogue (`.js-*` + `cc.*` events).
- [[checkout-page-submit]] — Place Order terminal endpoint.
- [[checkout-page-customisation]] — settings catalogue.
- [[storefront-cart]] — the page customers come from.
- [[shipping-calculation]] — quote computation backing the shipping-method step.
- [[payment-provider-mechanism]] — payment provider lifecycle.
- [[discount-stacking]] — stacking rules behind the discount-code field.
- [[settings-cart]] — checkout-affecting layout settings.

## Open questions

None.
