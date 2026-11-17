---
type: concept
nav_path: "Concept → Checkout flow → Storefront ↔ backend bridge → Reload mechanics"
aliases: ["Checkout JSON response shape", "Checkout reload array", "Checkout sidebar reload routes", "js-form-submit-ajax-new", "js-checkout-hash-reload", "cart.step"]
tags: [concepts, checkout, storefront, ajax, reload, cart-attributes]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 4
---

> Part of [[checkout-flow]], an aspect of [[checkout-flow-storefront-backend-bridge]]. What every checkout endpoint returns and how the storefront reloads from it: the JSON shape, the cart as the single source of truth, the sidebar's reload routes, the JS hooks and the cart's `step` attribute.

# Checkout flow — bridge reload mechanics

## Definition

Every checkout submit on `/checkout` answers with the same JSON shape, and the storefront re-renders the named fragments from the cart row rather than from state held in JS.

## Scope

Covered: the response shape, the cart-as-state rule, the granular sidebar reload routes, the universal JS hooks and the `cart.step` attribute. The per-submit endpoint map stays on [[checkout-flow-storefront-backend-bridge]].

## Contrasts

- **Per-sub-section sidebar routes vs the parent summary route** — each sub-section route reloads one fragment; `GET /checkout/summary` reloads all 4 sub-sections.
- **Forward vs backward step changes** — most submits advance `cart.step`; the discount-code submit (apply + remove) resets it to `shippingAddress`.

## The fixed JSON shape

Every checkout endpoint returns:

```json
{
  "status": "success" | "error",
  "reload": [".js-…", ".js-…", …],
  "events": ["cc.checkout.step", …],
  "step": "shippingAddress" | "shipping" | "payment" | null
}
```

- **`reload`** — list of jQuery selectors. The page's JS GETs each selector's `data-ajax-box` URL and replaces its DOM.
- **`events`** — custom events fired on `document` after reload completes. `cc.checkout.step` is the universal one — the step machine listens on it.
- **`step`** — the new active step name; the step machine opens that accordion section.

Sometimes the response also includes `replaces` (full HTML replacements when the section can't refetch itself), `cart` (a fresh cart snapshot), and `redirect` (Place-Order gateway-redirect URLs — see [[checkout-page-submit]]).

## Cart entity is the single source of truth

Every endpoint above writes to the same cart row (`carts` table) via the [[cart-entity-model|Cart entity model]]. The storefront does NOT hold derived state in JS — the cart row IS the state. This is why every step-submit can trigger a sidebar reload: the sidebar's `data-ajax-box` URLs re-read the same cart row and re-render. No client-side caching, no optimistic UI, no merge-conflicts.

See [[checkout-flow-cart-entity]] for the cart's attribute catalogue + state-transition rules.

## Independent reload routes per sidebar sub-section

The sidebar's 4 sub-sections each have their own GET route ([[checkout-step-sidebar]]). Why? So the step-submit endpoints can declare granular reload arrays. A payment-change response only reloads `.js-checkout-summary-totals` (not the whole `.js-checkout-summary` parent) → less DOM churn → no flicker on the products list that didn't change.

The granular routes:

- `GET /checkout/summary-products` → `.js-checkout-summary-products`
- `GET /checkout/summary-discount-code` → `.js-checkout-summary-discount-code`
- `GET /checkout/summary-totals` → `.js-checkout-summary-totals`
- `GET /checkout/summary` (parent) → `.js-checkout-summary` (all 4 sub-sections)

## Universal JS hooks

- **`js-form-submit-ajax-new`** — class on every checkout form. The bound submit handler intercepts the submit, POSTs to the form's action, and handles the JSON response (reload array + events + step).
- **`js-checkout-hash-reload`** — class on every accordion step container. Lets the URL hash (`/checkout#payment`) auto-reload that step on page load.
- **`js-checkout-summary-*`** — the four sidebar sub-section ajax-boxes.
- **`js-cc-cart-panel`** — the cart drawer (mobile slide-over + desktop cart icon dropdown). Reloaded by every checkout submit so the drawer stays in sync.

Full catalogue: [[checkout-page-javascript]].

## Where the cart's `step` attribute is used

`cart.step` (one of `authorize` / `shippingAddress` / `shipping` / `payment`) governs which accordion section is "active" on initial page render. Most submits advance the step forward; the **discount-code submit (apply + remove) is the only one that resets it backwards** to `shippingAddress` — see [[checkout-step-discount]] for why.

When the customer returns to `/checkout` after navigating away, the URL hash (or `cart.step` falls back) decides which section opens automatically. See [[checkout-page-routing]] for the routing rules.

## Where it applies

Every submit under `/checkout/*` on the storefront; see [[checkout-flow-storefront-backend-bridge]] for the per-submit map and what it does not cover.

## Related

- [[checkout-flow]] — hub.
- [[checkout-flow-storefront-backend-bridge]] — the per-submit endpoint → cart attribute → reload map.
- [[checkout-flow-cart-entity]] — the cart's attribute catalogue.
- [[checkout-page-javascript]] — full JS hook catalogue.
- [[checkout-page-routing]] — step-machine + URL hash routing.
- [[checkout-step-sidebar]] — the sidebar's sub-sections.
- [[checkout-step-discount]] — why the discount submit resets the step.
- [[checkout-page-submit]] — Place Order `redirect` / `replaces`.

## Open Questions

None.
