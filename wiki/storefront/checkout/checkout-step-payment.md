---
type: storefront-page
nav_path: "Storefront → Checkout → Payment step"
route_name: checkout.payment
route_path: /checkout/payment
themes_using: [all]
aliases: ["Checkout payment step", "Card payment", "Offline payment", "COD", "Bank transfer", "BNPL checkout", "Leasing checkout", "Стъпка плащане", "Карта на изплащане"]
tags: [storefront, checkout, payment, providers, card, offline, bnpl, leasing]
plan_gates: []
created: 2026-06-12
updated: 2026-12-11
source_count: 5
---

> Part of [[checkout]]. Follows [[checkout-step-shipping-method]]; precedes [[checkout-page-submit]]. The full backend filter pipeline that decides which providers reach this step lives in [[settings-payment-providers]] + [[checkout-step-payment-filtering]].

# Checkout — Payment step

## Purpose

The customer picks the payment provider for the order. The platform supports **5 broad payment types** under one UI: card gateways, offline methods (COD, bank wire, voucher), buy-now-pay-later (BNPL), leasing/installments, and digital wallets. The store's own [[virtual-wallet-checkout|Virtual Wallet]] is a separate `Pay with wallet` box in this step.

### Aspect pages

- [[checkout-step-payment-filtering]] — the stage-by-stage filter that decides which providers appear, and how to trace a missing one.

## URL & route

See `route_name` and `route_path` in frontmatter. This is a sub-section of [[checkout]] — the parent `/checkout` page hosts these step containers; container reload routes are listed under "Where to find it".

## How it loads

A sub-region of `/checkout` ([[checkout-page-routing]]), GET-reloaded on step transitions.

## Where to find it

Below the shipping-method step on `/checkout` (`.js-checkout-payment`); it reloads whenever the address or shipping method changes.

## What the customer sees — two payment groups

The template splits providers into TWO accordion groups based on `$m->payment_provider->group`:

### Group 1 — Regular (`$managers->get('regular')`)

Every non-credit provider — card gateways, COD, bank wire, vouchers, e-wallet integrations and Mokka. Each gets its own accordion row:

- **Radio button** under `name="checkout[payment][provider]"` value = provider code (e.g. `stripe`, `cod`, `borica_way4`, `dsk_bnpl`).
- **Provider logo** (`$m->getImage('150x150')`).
- **Storefront display name** (`$m->storefront_name`).
- (Optional) **Description body** — the provider's **Description when choosing the payment method** renders in the row body when **Show a description of payment methods** (`payment_description`, default on) is on; turning it off hides every provider's description at checkout.
- (Optional) **Customer-details sub-form** — when `$m->supportCustomerDetails = true`, an extra form section appears via `$m->renderCustomerDetails` — e.g. additional identity fields, terms-of-service link.

### Group 2 — Credit (`$managers->get('credit')`)

Every provider of the credit type (for example TBI, BNP Paribas, DSK, UCF, Smart UCF, Fusion Pay, DSK BNPL, Fibank BNPL, Klear, Iute) collapses into ONE parent accordion called **"Buy on credit"** (`sf.leasing.buy.label.submit`). Inside, each provider gets its own nested accordion row with:

- Provider radio (under `name="checkout[payment][provider]"` — same field as Group 1).
- **Customer info sub-form** — first and last name, email, phone. **BNP, Fusion Pay and Smart UCF** also ask **Middle name** (Презиме) and the personal ID (ЕГН), both required: an empty one is refused at Place order with *"Middle name is required"* (Презимето е задължително) or *"Personal id is required"* (Данните за ЕГН са задължителни.).
- **Leasing terms table** — the provider's installment plans (for Fibank BNPL, its schemes) for the cart total, shown inline beside the customer form; there is no separate "Leasing terms" link. The already-picked plan stays selected. A plan chosen in a product page's credit calculator arrives pre-selected. Smart UCF finances a cart of several products only when they share one offer; otherwise the shopper is asked to split the order (see [[smart-ucf-storefront]]).
- **Conditions block** — provider-specific T&Cs from `$m->html['conditions']`.

## How filtering works — why provider X may not appear

A multi-stage filter decides which providers reach this step: minimum and per-provider order amounts, the hide-billing-address gate for credit providers, per-category restrictions, the COD / pay-on-place gates of the chosen shipping, the shipping provider's payment allowlist, non-shippable carts, and installed apps such as Nekorekten. None checks country or geo zone. The stages and diagnostics: [[checkout-step-payment-filtering]].

## Per-provider extras

### Customer-details extra form

Providers that return `supportCustomerDetails = true` inject extra fields in the row body via `renderCustomerDetails`. Used by:

- **Borica installments** — number-of-installments selector.
- **Some BNPL providers** — additional identification fields.

The form is part of the same `checkout[payment][...]` submission tree.

### Leasing terms table (credit group only)

The leasing terms widget (`widgets/payment/creditor_checkout_form_terms.tpl` or `creditor_checkout_form_terms_multy.tpl` when multi-term) shows the customer the available installment plans for THIS cart total. Each plan is a row with monthly payment, number of installments, total cost. The customer picks one before placing the order.

### What a payment pick re-runs

Every payment radio, card and COD alike, posts to `checkout.shipping.recalculate` when picked. When the cart ships and a shipping method is already chosen, the chosen courier is asked for a new quote for that payment (cash on delivery with the amount to collect, an online or wallet payment as prepaid, every courier alike), the method is saved on the cart, and the delivery row and the order summary reload. The courier's answer decides whether the price changes. When nothing ships, or no shipping method is chosen yet, the pick changes nothing on screen until the order is placed.

### Payment-method discount

A provider's discount (percent, flat amount, or free shipping) shows as its own line in the order summary's totals once the method is saved on the cart, and lowers the total. A flat amount larger than the products' subtotal is not applied; free shipping needs a shipping method.

## Settings & fields

| Setting | Where | Effect |
|---|---|---|
| `payment_description` | [[settings-cart]] | Toggle provider-description body. |
| `default_payment_provider` | [[settings-cart]] | Pre-selected provider on first render. |
| `min_price`, `min_amount`, `max_amount` | per-provider config — [[settings-payment-providers]] | Drop filter stages 1–2. |
| Category `payment` restrictions | [[products-categories-cart-restrictions]] | Per-category allowlist (stage 4). |
| Shipping provider's `payments` allowlist | [[settings-shipping]] | Stage 7 — couriers restricting payment combos. |

## Business rules

- **`checkout[payment][provider]` is one field across both groups.** The credit group's parent radio is a UI device — the actual submitted value is the inner provider's code.
- **Place order needs a picked method.** The **Complete order** / **Завърши поръчката** button is disabled until a row is selected; the store's default payment provider is pre-selected when it is among the methods shown. With no method left, the step shows only *"No payment method available"* / *"Няма наличен метод за плащане"* and no button, whatever default is saved.
- **Per-provider gateway behaviour at Place Order** — see [[checkout-page-submit]] for redirect / popup / inline-tokenise variants.
- **All providers write to the same `Payment` entity at order creation** — see [[payment-provider-mechanism]] for the 5-stage provider lifecycle.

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
- [[checkout-step-payment-filtering]] — the filter stages that decide which providers appear.
- [[checkout-step-shipping-method]] — previous step (flag flow into payment filtering).
- [[checkout-page-submit]] — Place Order CTA + per-provider redirect behaviour.
- [[settings-payment-providers]] — provider catalogue + admin config.
- [[settings-cart]] — `payment_description`, `default_payment_provider`.
- [[products-categories-cart-restrictions]] — per-category restriction model.
- [[settings-shipping]] — shipping-provider's payment allowlist (stage 7).
- [[apps-nekorekten-checkout]] — the Nekorekten app withholding COD per buyer (stage 9).
- [[payment-provider-mechanism]] — 5-stage provider lifecycle.
- [[payment-providers-tbi]] / [[payment-providers-bnp]] / [[payment-providers-dsk-bnpl]] / [[payment-providers-fibank-bnpl]] / [[payment-providers-smart-ucf]] — leasing/BNPL integrations.
- [[settings-payment-providers]] / per-provider pages — e.g. [[payment-providers-stripe]], [[payment-providers-cloudcart-pay]], [[payment-providers-borica-way4]].

## Open questions

None.
