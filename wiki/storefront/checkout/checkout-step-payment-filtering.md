---
type: storefront-page
nav_path: "Storefront → Checkout → Payment step"
route_name: checkout.payment
route_path: /checkout/payment
themes_using: [all]
aliases: ["Payment method missing at checkout", "Why is a payment method not showing", "COD missing at checkout", "BNPL missing on small orders", "Leasing missing at checkout", "Payment provider filter", "Липсва метод на плащане", "Наложеният платеж не се показва"]
tags: [storefront, checkout, payment, providers, filtering, cod, bnpl, leasing]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 5
---

> Part of [[checkout]]; an aspect of [[checkout-step-payment]]. The admin side of the providers is on [[settings-payment-providers]].

# Checkout — Payment step: which providers appear

## Purpose

The filter pipeline that decides which payment providers reach the checkout's payment step, stage by stage, and how to trace a missing provider to the stage that dropped it.

## URL & route

Same as [[checkout-step-payment]] (see `route_name` and `route_path` in frontmatter): a sub-section of the `/checkout` page.

## How it loads

See [[checkout-step-payment]] for how the step loads and reloads; the filter itself is described below.

## What the customer sees

Only the providers that survive every stage below; the grouping into **Regular** and **Buy on credit** is on [[checkout-step-payment]].

## How filtering works — why provider X may not appear

The checkout runs the installed payment methods through these stages in order:

| Stage | Filter |
|---|---|
| 1 | `min_price` — provider's configured min order amount. Cart `getTotal('input') < min_price` → drop. |
| 2 | `isAllowedByOrderAmount` — per-provider min/max amount allowance (often used by BNPL to cap small orders). Drop if outside. |
| 3 | Hide-billing-address gate — when the cart hides billing, **credit-group providers are dropped** (leasing requires a billing identity). |
| 4 | **Per-category restrictions** — for each cart product, the category's `restrictions` rows of type `payment` allowlist the providers it accepts. The provider must be allowlisted by EVERY cart product's category (AND-intersection). Outside the intersection → drop. |
| 5 | If a shipping manager is picked: `supportsCashOnDelivery` AND quote `allowanceCashOnDelivery` — both true to keep `cod`. Else drop. |
| 6 | `pop` (Pay on place) — needs `supportsPayOnPlace` and a quote for the chosen method. |
| 7 | If the shipping provider has a **per-provider payment allowlist** (`provider->payments`), only providers IN the list survive. Used by carrier integrations that restrict which gateways they accept on COD-style orders. |
| 8 | If the cart is **not shippable** (digital-only), `cod`, `pop` and every **Buy on credit** provider are dropped. A cart with a subscription line keeps only providers enabled for subscriptions; a wallet or gift-card top-up keeps only online gateways. |
| 9 | **Installed apps** get the last word and may only remove methods. The **Nekorekten** app removes `cod` for a buyer who is on its blocked list or reported on nekorekten.com, depending on its settings. The same app check runs again when the order is placed, so a withheld method cannot be submitted. See [[apps-nekorekten-checkout]]. |

A missing provider traces to one of these stages; none checks the cart's currency, country or geo zone. No stage looks at a credit provider's plans either: a **Buy on credit** provider that passes the stages keeps its row whether or not it has a plan for this cart. Diagnostics:

- *"Stripe is missing but I configured it"* → check shipping manager's `provider->payments` allowlist (stage 7) and category restrictions (stage 4).
- *"COD missing for digital goods"* → stage 8.
- *"BNPL missing on small orders"* → stage 2 (`isAllowedByOrderAmount`).
- *"Leasing missing when 'Use different billing' is off"* → stage 3.
- *"COD missing for one customer only"* → stage 9, the Nekorekten app ([[apps-nekorekten-checkout]]).

## Storefront behaviour

See [[checkout-step-payment]] and [[checkout-flow-storefront-backend-bridge]].

## JavaScript behaviour

None specific to the filter; see [[checkout-page-javascript]].

## Customisations available to the merchant

The settings feeding the stages are listed under "Settings & fields" on [[checkout-step-payment]]: provider min / max amounts ([[settings-payment-providers]]), category payment restrictions ([[products-categories-cart-restrictions]]), the shipping provider's payment allowlist ([[settings-shipping]]), and the Nekorekten app ([[apps-nekorekten-checkout]]).

## Theme variations

As on [[checkout-step-payment]]: the template is shared by every theme.

## Known issues / by-design vs bug

None recorded; a missing provider traces to one of the stages above.

## Related

- [[checkout]] — hub.
- [[checkout-step-payment]] — the payment step itself.
- [[settings-payment-providers]] — provider catalogue + admin config.
- [[products-categories-cart-restrictions]] — per-category restriction model (stage 4).
- [[settings-shipping]] — shipping-provider's payment allowlist (stage 7).
- [[apps-nekorekten-checkout]] — the Nekorekten app withholding COD per buyer (stage 9).

## Open questions

- None — see [[checkout-step-payment]].
