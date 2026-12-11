---
type: feature
nav_path: "Profile → Choose plan → {Plan} → Purchase → Pay now"
route_name: admin.checkout
route_path: /admin/checkout
aliases: ["Plan checkout panel", "Plan checkout", "Pay now panel", "Checkout side-panel", "Order overview card", "Плащане на плана", "Чекаут панел"]
tags: [plans, purchase, checkout, payment, stripe, braintree, 3ds]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[plans-purchase]]. See the hub for the other aspects (billing cycle, recommended add-ons, plan detail view, business rules, subscription outcomes, discount codes).

# Plans purchase — checkout side-panel

## Purpose

After the merchant has picked a billing cycle and (optionally) ticked add-ons on the PlanPanel, clicking *Proceed to checkout* slides in the **Checkout side-panel** — a stack of cards summarising the cart and gathering the invoice profile + payment method needed to charge. This is the screen where the merchant **actually pays**. The plan-detail subscription is only created on success of this step, not on PlanPanel submission.

## Where to find it

Triggered from `/admin/plan/{mapping}/purchase` by clicking *Proceed to checkout* on the PlanPanel. The panel slides in from the right at size `xll` (one size larger than the PlanPanel beneath it) with `no-close-on-esc` + `no-close-on-backdrop`. The merchant can return to the PlanPanel without losing selection via the **Cancel** / *Back* button in the panel header.

The standard route used for the cart redirect is `/admin/checkout`. It opens this same checkout on the store's current cart: promotions, apps, feature packs, themes, e-mail hosting and offers all pay here, and there is no separate full-page checkout.

## What the merchant can do here

- Review the cart-item lines (plan + add-ons) with original prices and any discount badges.
- Add or edit their invoice details inline (collapsed summary → pencil → form).
- Add or edit their saved payment card inline (Stripe or Braintree gateway).
- Apply a discount / promo code (when the cart allows it).
- See live totals (subtotal, discount, total without VAT, VAT, total to pay).
- Submit the payment via **Pay now** — handles 3DS challenges on Braintree mid-flight.

## Settings & fields

### Card stack (top to bottom)

| Card | What it shows | Where it links |
|------|---------------|----------------|
| **Order overview** (`CartItems`) | Per group (plans / applications / services): item name + billing period, original price right-aligned, optional discount-line badges, `Total:` line with the per-item current-cycle price, and a small *"Price for next billing cycle"* hint when the next-cycle amount differs (e.g. promo first cycle vs. regular renewal). On a mid-period plan change the plan line also shows the credit rows — see [[subscription-plan-change-credit]]. | — |
| **Invoice details** (`InvoiceDetails`) | Collapsed summary view by default (Company name, Company number/VAT, Company ID, Country, Address, Name, Email). Pencil icon → inline edit form (`FormDetails`). With nothing saved, the summary is prefilled from the account (name, country, e-mail) and nothing is stored until the form is saved. | [[billing-invoicing]] |
| **Payment method** (`Payments`) | Shows saved card when present (brand uppercased + masked last-4 + expiry *"Exp. MM/YY"*). Pencil icon → inline gateway module (`FormStripe` or `FormPayments`, depending on `siteUser.payment_provider`). | [[billing-cards]] |
| **Discount code** (`Discount`) | Single text input + **Apply** button. Visible only when `cart.id` is set AND `cart.hide_discount` is false. On success, input flips read-only and **Remove** replaces *Apply*. | [[plans-purchase-discount-codes]] |
| **Totals** (`Totals`) | Subtotal (without VAT) / Discount (negative) / Total (without VAT) / VAT / **Payment amount** (with VAT, bold). | — |

### Card entry

With Stripe as the gateway, the card form is Stripe's own payment element inside the panel; see [[billing-cards]] for the gateway behaviour.

### Currency formatting source

The currency sign, separators and decimals of the totals come from the cart's currency; the merchant cannot change them here.

### Pay now button states

| State | Cause |
|-------|-------|
| Enabled | A saved card is on file and no submission is in flight. |
| Disabled | No saved card on file. |
| Disabled + spinning | Submission in flight. |

Missing invoice details do not disable the button: the panel always receives invoice details, and with none saved it shows the account's name, country and e-mail as a summary with the pencil. *Pay now* then answers *"Please, enter your invoice details"* until the invoice details are saved.

## Business rules

### Totals and VAT

The Totals card values come from the cart's computed totals; the merchant cannot edit them. Discount lines render only when a discount is applied. The VAT row adds the VAT rate of the CloudCart company that invoices the store (20 % for the Bulgarian company, 19 % for the German one) when the invoice details' country is that company's country, or another EU country with no VAT number entered. An EU company with a VAT number in another country, and a buyer outside the EU, pay no VAT here (VAT 0).

### Cancel button does not lose selection

The **Cancel** / *Back* button in the panel header collapses the checkout panel and returns the merchant to the PlanPanel beneath. The plan + add-on selection is preserved, so the merchant can adjust and re-open Checkout without re-picking. *Proceed to checkout* is disabled while the checkout panel is open.

### 3D Secure mid-flight challenge (Braintree)

When the Braintree gateway asks for 3D Secure on *Pay now*, the bank's challenge opens in a modal (issuer-controlled UI). On success the payment is sent again; when the bank does not take liability, the toast *"3DS response: liabilityShifted = false"* appears and the charge is not retried.

The Stripe path does **NOT** use this flow — Stripe's 3DS is embedded into the SetupIntent during card registration on [[billing-cards]]; for the *Pay now* step itself the saved payment-method is charged off-session.

### Per-item success / partial-success view

When *Pay now* succeeds the panel body swaps to a confirmation card:

- Green check icon + *"Thank you for your payment"* + *"Your order was completed successfully."* heading.
- *"We have sent detailed information about the order details to `<email>`"* — uses the cart's user email.
- For plan purchases, each cart line shows the item name + a *Successful* / *Not successful* badge. See [[plans-purchase-subscription-outcomes]] for how partial success is computed server-side.
- The Cancel button in the header swaps to **Close**.

Where the panel was opened from a plan prompt elsewhere in the admin, the screen reloads 2.5 seconds after success so the new plan / app / service / pack applies at once. Opened from a plan on the **Choose plan** screen, the panel closes about 3 seconds after success and the Dashboard opens ([[plans-catalog-display]]).

## Related

- [[plans-purchase]] — hub.
- [[plans-purchase-billing-cycle]] — the variant picker that seeds the plan line.
- [[plans-purchase-recommended-addons]] — the optional services/apps lines.
- [[plans-purchase-discount-codes]] — Discount card behaviour + promo-code session seeding.
- [[plans-purchase-subscription-outcomes]] — invoice / payment validation, `MODE_UPDATE` reuse, LTA contract path, per-item failure surfacing.
- [[billing-invoicing]] — InvoiceDetails inline form behaviour.
- [[billing-cards]] — saved-card management + Stripe / Braintree gateway modules.
- [[subscriptions]] — where created subscriptions appear after a successful charge.

## Open questions

None.
