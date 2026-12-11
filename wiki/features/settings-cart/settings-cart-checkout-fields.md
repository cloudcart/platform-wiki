---
type: feature
nav_path: "Settings → Cart and checkout → Checkout fields"
route_name: cart.settings
route_path: /admin/settings/cart
aliases: ["Checkout fields visibility", "Required checkout fields", "Hide billing address", "VIES VAT validation", "Company VAT field", "BULSTAT field", "MOL field", "post_code_not_required", "checkout_hide_first_name", "checkout_hide_last_name", "checkout_hide_phone", "checkout_hide_billing_address", "checkout_require_billing_address", "invoicing_address", "checkout_validate_company_vat"]
tags: [settings, cart, checkout, fields, address, vat, b2b]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[settings-cart]]. See the hub for the other aspects (accounts, abandoned reminder, payment/shipping defaults, limits, UI behavior, Google Maps, marketing consent).

# Cart and checkout — Checkout fields

## Purpose

Two boxes on the Cart and checkout page that together control **which checkout fields are required, optional, or hidden** for private and B2B customers, whether a billing address is asked for, which address drives fees and taxes, the company-info fields, and the EU VIES VAT validation switch.

## Where to find it

Sidebar → Settings → **Cart and checkout** → boxes **Additional fields settings** (`process_orders`) and **Company info** (`company_info`).

## What the merchant can do here

- For each standard checkout field, choose **required** / **shown but optional** / **hidden**.
- Toggle "don't ask for billing address at all" — the billing-address-required dropdown then disappears.
- Decide whether fees and taxes use the **billing** or the **shipping** address (`invoicing_address`).
- Toggle whether postal/zip code is required (switch is inverted in code: `post_code_not_required` ON = required).
- Configure the four company-info fields (name, VAT, BULSTAT, MOL) per the same required/optional/hidden choices.
- Enable EU VIES VAT validation for company orders.

## Settings & fields

### Box: Additional fields settings (`process_orders`)

Header label rendered: *"Additional fields settings"*.

| Field / Control | What it does | Notes |
|-----------------|--------------|-------|
| **Don't ask for billing address** (`checkout_hide_billing_address`) | When ON, hides the billing address step entirely from checkout. | |
| **Require billing address on checkout** (`checkout_require_billing_address`) | `Required` / `Not required` toggle. | Visible only when "Don't ask for billing address" is OFF (dependField rule). |
| **Application of fees and taxes according to** (`invoicing_address`) | Whether to compute fees and taxes based on the billing address or the shipping address. | **Billing address** (`BillingAddress`, BG "Адрес за фактуриране") / **Shipping address** (`ShippingAddress`, BG "Адрес за доставка"). Shown as Shipping address until saved. BG label "Прилагане на такси и данъци според". |
| **First name** (`checkout_hide_first_name`) | Field visibility: required / shown but optional / hidden. | Options come from a shared `fieldOptions` helper. |
| **Last name** (`checkout_hide_last_name`) | Same. | |
| **Phone** (`checkout_hide_phone`) | Same, on the address forms. | The office and locker forms always ask for the phone as required ([[checkout-step-shipping-pickup]]). |
| **State** (`checkout_hide_state_name`) | Whether the customer must fill the state / county. | Two options only: **Optional** / **Required** (no Hidden). Default Required. Saving it writes the same value to the companion `checkout_hide_state_iso2`, which has no control of its own. |
| **Street name** (`checkout_hide_street_name`) | Same. | |
| **Street number** (`checkout_hide_street_number`) | Same. | |
| **Additional information: Apt, suite, etc.** (`checkout_hide_additional_information`) | Same. | |
| **Require postal/zip code at checkout** (`post_code_not_required`) | Switch with inverted semantics — when the switch is ON, the underlying setting is `false` (i.e., postal code IS required). | Code: `trueValue: false, falseValue: true`. |

### Box: Company info (`company_info`)

For B2B / VAT-registered orders.

| Field / Control | What it does | Notes |
|-----------------|--------------|-------|
| **Company name** (`checkout_hide_company_name`) | Required / shown / hidden. | |
| **Company VAT or EIN** (`checkout_hide_company_vat`) | Same. | |
| **Company registration number** (`checkout_hide_company_bulstat`) | Same. | |
| **Company owner** (`checkout_hide_company_mol`) | Same. | |
| **Validate VAT number from VIES service** (`checkout_validate_company_vat`) | When ON, the entered company VAT (EU countries) is checked against the EU VIES web service when the checkout's billing address is saved. | A number VIES does not confirm blocks the order. |

## Business rules

### `post_code_not_required` is inverted

The switch's "ON" position stores `false` (postal code IS required): the wording is positive (*"Require postal/zip code at checkout"*), the stored value the opposite. Invert this key when reading raw settings. See the hub [[settings-cart]] for the cross-cutting list of inverted switches.

### `checkout_hide_billing_address` hides the dependent dropdown

When **Don't ask for billing address** is ON, the **Require billing address on checkout** dropdown is hidden via dependField rule (parent value `false` or `0`). The backend won't enforce consistency — see the hub [[settings-cart]] for the general "dependFields are cosmetic" rule.

### `invoicing_address` decides which address drives fees/taxes

The toggle picks one of `BillingAddress` / `ShippingAddress`. Affects tax and fee selection: the region rules of taxes and fees are read from this address. Once saved, VAT and fees both follow the chosen address (the other one when it is missing). On a store that never saved it, VAT follows the shipping address first while fees and other taxes follow the billing address first. The invoice's customer block always prints the order's billing address (the shipping address when there is none), whatever this setting says. It does not change which shipping methods are offered: a method's zone is always matched against the shipping address ([[shipping-calc-geo-gating]]). If the merchant hides the billing-address step entirely (`checkout_hide_billing_address = ON`), the platform falls back to the shipping address regardless of this setting. See [[settings-invoicing]] for the invoice-side implications.

### EU VIES validation blocks order placement on failure

When `checkout_validate_company_vat = yes`, a company VAT for an EU billing country is checked against VIES when the checkout's billing address is saved. **A number VIES does not confirm blocks the order** — invalid, wrong country prefix, or VIES unreachable: the customer sees *"Invalid Company VAT or TAX ID"*. Orders without a VAT number, and non-EU countries, are unaffected ([[customer-billing-address-vies-validation]]).

### BULSTAT and MOL keys reflect Bulgarian origin

`checkout_hide_company_bulstat` and `checkout_hide_company_mol` use Bulgarian terms: **BULSTAT** (now EIK) is the company registration code, **MOL** the company representative. The labels are generic ("Company registration number", "Company owner"), so merchants in any country can use them.

### Company fields default to Required

All four company fields are **Required** until the merchant changes them, so by default the checkout's billing step asks for all of them ([[checkout-step-billing-address]]). **Don't ask for billing address** is off and **Require billing address on checkout** is Not required by default.

### State field uses a different option set

The `checkout_hide_state_name` field offers only **Optional** and **Required**; it has no **Hidden** choice. A store that never saved it treats the state as **Required**. A courier that needs the county on the waybill (FAN Courier, [[apps-fancourier]]) names this setting when an order arrives without one.

### "Don't ask for billing address" + `invoicing_address` interaction

When billing address is hidden entirely, fees and taxes use the shipping address and `invoicing_address` has no effect. Orders then have no billing address, so while **Issue an invoice only if a billing address is selected** is on (the default) they get no invoice at all; with it off they are invoiced to the shipping address ([[settings-invoicing-activation-modes]]). The step itself is on [[checkout-step-billing-address]].

### Field visibility doesn't affect data already collected

Switching from "shown" to "hidden" only affects future checkouts — existing orders keep their data, still visible in order details.

## Related

- [[settings-cart]] — hub.
- [[settings-cart-accounts-registration]] — sibling aspect; the `require_registration_*_address` switches push the same address-collection step earlier into the registration flow.
- [[settings-invoicing]] — `invoicing_address` (BillingAddress vs ShippingAddress) also affects how invoices compute totals.
- [[settings-taxes]] — the tax-rate selection that reads the chosen address.
- [[order]] — the order entity that stores the collected address fields.
- [[customer]] — the customer entity with the same address fields.
- [[checkout-flow]] — end-to-end checkout sequence concept page.

## Open questions

_None._
