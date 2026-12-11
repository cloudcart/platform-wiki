---
type: concept
nav_path: "Concept → Checkout flow → Storefront ↔ backend bridge"
aliases: ["Checkout DOM-to-endpoint map", "Checkout AJAX pipeline", "Checkout reload semantics", "Cart attribute reload mapping", "Връзка чекаут бекенд"]
tags: [concepts, checkout, storefront, backend, ajax, reload, cart-attributes]
plan_gates: []
created: 2026-06-12
updated: 2026-12-11
source_count: 4
---

> Part of [[checkout-flow]]. This is the **bridge page** — every storefront submit on `/checkout` maps to a controller method that writes a cart attribute and returns a `reload` array. The Assistant uses this page to answer *"what does X-submit do on the server?"* and *"which fragments refresh when?"*

# Checkout flow — Storefront ↔ backend bridge

## Definition

The checkout page is rendered as a single Smarty template but **operates as a multi-step state machine** driven by AJAX. Every customer action (submit a form, click a slot, paste a code) goes through a fixed pattern:

1. **Storefront**: the form submits via `js-form-submit-ajax-new` to a route.
2. **Backend**: the controller method (the platform code in the theme templates) validates the input, writes to the **cart attribute** that step depends on (e.g. `cart.customer_shipping_address_id`, `cart.shipping_type`, `cart.payment->provider`), advances the `cart.step` to the next step, and returns a JSON response with a `reload` array.
3. **Storefront**: the response's `reload` array is forwarded to the page's reload JS — every named selector's `data-ajax-box` URL is GET-fetched and its DOM is replaced.

This page maps each storefront affordance to its (endpoint, cart attribute, reload fragment) triple.

## Scope

Covered:

- The DOM → route → cart-attribute → reload-fragment mapping for every step.
- What `js-form-submit-ajax-new` and `js-checkout-hash-reload` do at the JS level (high level) — on [[checkout-flow-bridge-reload-mechanics]].
- The structure of the JSON response shape every checkout endpoint returns — on [[checkout-flow-bridge-reload-mechanics]].

Not covered here:

- The visual rendering of each step — see per-step pages ([[checkout-step-customer]], [[checkout-step-shipping]], [[checkout-step-shipping-address]], [[checkout-step-shipping-pickup]], [[checkout-step-shipping-method]], [[checkout-step-payment]], [[checkout-step-sidebar]], [[checkout-step-discount]]).
- The step-machine routing logic — see [[checkout-page-routing]].
- The JS hook catalogue — see [[checkout-page-javascript]].
- Place-Order submit and gateway-redirect variants — see [[checkout-page-submit]].

## Contrasts

- **Storefront state vs cart entity.** The storefront does NOT hold derived state in JS — the cart row in the DB IS the source of truth. Every reload re-renders from the cart. No optimistic UI, no client-side merge conflicts.
- **Full-page reload vs scoped fragment reload.** Step submits refresh only the containers the `reload` array names. The page loads in full only on a `redirect`: a payment hand-off, or a shipping re-quote after a payment-method change that cannot price the chosen service, which sends the customer back to `/checkout` at the address step. The current step lives on the cart's `step` attribute, not the URL.
- **Per-sub-section sidebar routes vs one big summary route.** The sidebar's 4 sub-sections each have their own `data-ajax-box` URL, so step submits can declare granular reload arrays.
- **What sends the step back.** Applying or removing a discount code, and any change of the cart's items (add, quantity change, remove), set the step to `shippingAddress`: the address stays, the chosen shipping method is cleared and must be picked again. Saving a new address also clears the chosen method and its quotes. The step goes back to `authorize`, which clears both address and method, only when a shippable cart reaches the shipping or payment submit with no address.

## DOM → endpoint → cart attribute → reload fragments

The verified mapping for every storefront submit (verified 2026-06-12 against the platform code + the platform code + the per-step Smarty templates):

| Storefront action | Form endpoint | Cart attribute written | Returned `reload` |
|---|---|---|---|
| Submit guest form | `POST /checkout/authorize/guest` (`checkout.guest`) | `cart.customer` (guest), `cart.step → shippingAddress` | `.js-checkout-authorize`, `.js-checkout-shipping-address`, `.js-cc-cart-panel`, summary fragments |
| Submit login form | `POST /checkout/authorize/login` (`checkout.authorize.login`) | Cart attaches to existing customer | Same as above |
| Submit register form | `POST /checkout/authorize/register` (`checkout.authorize.register.post`) | Creates customer + attaches to cart | Same as above |
| Submit email-code | `POST /checkout/authorize/code` | Cart attaches to existing customer | Same as above |
| Submit shipping-address form (any channel) | `POST /checkout/shipping-address` (`checkout.shipping.address.save`) | `cart.shipping_type`, `cart.customer_shipping_address_id` (or new address row); chosen shipping method and quotes cleared; `cart.step → shippingAddress` | `.js-checkout-shipping-address`, `.js-checkout-shipping`, `.js-checkout-payment`, `.js-checkout-summary-totals`, `.js-checkout-summary-products`, `.js-cc-cart-panel` |
| Change billing address | `POST /checkout/billing-address` (`checkout.billing.address.submit`) | `cart.customer_billing_address_id` | `.js-checkout-billing-address`, totals, payment (some providers re-quote on billing change) |
| Office/locker typeahead search | `GET /checkout/offices?query=…` (`checkout.offices`) / `/lockers` | (no write — read-only autocomplete) | (no reload — returns JSON list) |
| Pick shipping method | `POST /checkout/shipping` (`checkout.shipping`) | `cart.shipping_provider_key`, `cart.shipping_quote`, `cart.step → payment` | `.js-checkout-shipping`, `.js-checkout-payment`, totals |
| Pick time slot | (same as method submit — slot value travels in `checkout[shipping][{key}][delivery_date_key]`) | `cart.shipping_quote.delivery_date_key` | Same as method submit |
| Recalculate shipping on payment change | `POST /checkout/shipping-recalculate` (`checkout.shipping.recalculate`) | Re-runs shipping pipeline with new payment context | shipping + payment + totals |
| Pick payment provider | `POST /checkout/payment` (`checkout.payment`) | `cart.payment->provider`, `cart.payment->html` | `.js-checkout-payment`, totals |
| Apply discount code | `POST /checkout/discount-code` (`checkout.discount.code`) | `cart.discount_code` or `cart.discount_container_code`; `cart.step → shippingAddress` | Full set: summary + all 3 step containers + cart panel |
| Remove discount code | `GET /checkout/remove-discount-code/{code?}` (`checkout.discount.code.remove`) | Detaches code; `cart.step → shippingAddress` | Same as apply |
| Refresh summary on demand | `GET /checkout/summary` + per-section variants | (no write) | (target fragment only) |
| Place order | `POST /checkout/submit` (`checkout.submit`) | Creates `Order`; flow ends | (redirect or replaces — see [[checkout-page-submit]]) |

## Response shape and reload mechanics

Every checkout endpoint returns a fixed JSON shape (`status`, `reload`, `events`, `step`); the storefront re-fetches each fragment the `reload` array names from the same cart row, and `cart.step` decides which section opens.

Aspect pages:

- [[checkout-flow-bridge-reload-mechanics]] — the fixed JSON shape, the cart as single source of truth, the per-sub-section sidebar reload routes, the universal JS hooks and where `cart.step` is used.

## Where it applies

This bridge logic applies anywhere the customer interacts with `/checkout/*` on the storefront. It does NOT apply to:

- The cart drawer / cart page ([[storefront-cart]]) — uses a similar but separate AJAX pipeline scoped to cart actions.
- Order details on the customer-account page ([[customer-orders]]) — read-only views, no submit pipeline.
- Admin order editing ([[orders-details]]) — runs through `Sitecp/the platform code`, not the storefront controller.

Within `/checkout/*`, every per-step form documented in the per-step storefront pages ([[checkout-step-customer]] through [[checkout-step-discount]]) maps to one of the controller methods catalogued below.

## Related

- [[checkout-flow]] — hub.
- [[checkout-flow-cart-entity]] — the cart entity that all endpoints write to.
- [[checkout-flow-bridge-reload-mechanics]] — JSON shape, reload routes, JS hooks, `cart.step`.
- [[checkout-page-routing]] — step-machine + URL hash routing.
- [[checkout-page-javascript]] — JS hook catalogue.
- [[checkout-page-submit]] — Place Order (terminal endpoint).
- [[checkout-step-customer]] / [[checkout-step-shipping]] / [[checkout-step-shipping-address]] / [[checkout-step-shipping-pickup]] / [[checkout-step-shipping-method]] / [[checkout-step-payment]] / [[checkout-step-sidebar]] / [[checkout-step-discount]] / [[checkout-step-time-slots]] — per-step pages.
- [[storefront-cart]] — the cart drawer / cart page that reloads alongside checkout.

## Open Questions

None — endpoint catalogue + cart-attribute writes + reload-array shapes verified end-to-end against the controller methods on 2026-06-12.
