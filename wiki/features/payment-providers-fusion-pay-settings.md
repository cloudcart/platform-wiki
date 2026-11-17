---
type: feature
nav_path: "Payment Providers → Fusion Pay → Settings"
route_name: apps.fusion_pay.settings
route_path: /admin/payment-providers/fusion_pay/settings
aliases: ["Fusion Pay Settings", "TBI Pay settings", "TBI tiers settings", "Настройки Fusion Pay", "ТБИ Пей настройки"]
tags: [paymentproviders, payment-providers, fusion-pay, tbi-bank, bnpl, settings]
plan_gates: []
created: 2026-05-21
updated: 2026-11-17
source_count: 1
---
# Settings

## Purpose

The Settings tab for Fusion Pay is the deepest configuration surface among CloudCart's BNPL integrations — the merchant manages **two parallel credential sets** (test + live), an **installment period range** (min/max/step), a **promotional product-page button** with up to three custom-period tiers, and free-leasing display options. The reseller credentials come from TBI Bank at reseller sign-up; the period and button settings shape what customers see on product pages and in checkout.

### Aspect pages

- [[fusion-pay-settings-tiers]] — the product-page promo button: tier periods, button styles, the no-tiers warning, re-fetch on save.

## Where to find it

Sidebar → **Payment Providers** → **Fusion Pay** → **Settings** tab. Route: `/admin/payment-providers/fusion_pay/settings`.

Controls are grouped into boxes: **TBI live settings**, **TBI test settings**, **TBI period settings**, **TBI free lease settings**, and **TBI tiers** (promo-button configuration).

## What the merchant can do here

- Toggle the **Test mode switch** (top of the page) to edit test or live credentials — only the active mode's box is shown.
- Enter the active mode's **Reseller code**, **Reseller key**, **Encryption Key**, plus the live-set **Currency** (EUR or RON).
- Set the **Amount from / Amount to** order-total range and either the **TBI Calculator** module or the **Min / Max / Step period** for installment plans.
- Enter a **Title for interest-free leases** and toggle **Discounted products** and **TBI tiers** (`promo_button`).

See the field tables below for defaults and validation.

## Settings & fields

### Credentials (test or live, depending on mode)

| Field / Control | What it does | Default | Validation / notes |
|-----------------|--------------|---------|--------------------|
| **Test mode switch** | Switches which credential set is active. | test | Both sets are saved — switching only changes which is used. |
| **Reseller code** (live or `_test`) | Identifier for the merchant in TBI's reseller registry. | Empty | Required in the active mode. Message: `"Reseller code is required"`. |
| **Reseller key** (live or `_test`) | Authentication key paired with the reseller code. | Empty | Required in the active mode. Message: `"Reseller key is required"`. |
| **Encryption key** (live or `_test`) | Used by TBI to sign or verify requests. | Empty | Required in the active mode. Message: `"Encryption key is required"`. |
| **Currency** (live mode only) | Settlement currency the merchant works in with TBI. | None | Required. Dropdown of `EUR` and `RON`. |

### Order amount range (shared with the overview tab)

| Field / Control | What it does | Default | Validation / notes |
|-----------------|--------------|---------|--------------------|
| **Amount from** | Minimum order total at which Fusion Pay shows on checkout. | None | Required. Between **52** and **15000** (TBI's regulatory limits). Messages: `"Amount from must be at least 52"` / `"Amount from must be at most 15000"`. |
| **Amount to** | Maximum order total at which Fusion Pay shows on checkout. | None | Required. Between **52** and **15000**, and **greater than Amount from**. |

### Period range — when TBI Calculator is OFF

| Field / Control | What it does | Default | Validation / notes |
|-----------------|--------------|---------|--------------------|
| **TBI Calculator** | When ON, TBI's iframe module handles period selection and the three fields below are hidden. | OFF | Switch. Hides `min_period` / `max_period` / `step_period`. |

With **TBI Calculator** on, a headless storefront (the Storefront API, e.g. a Nitrogen store) still lists Fusion Pay among the product's credit offers: the plans are TBI's schemes for the amount and the calculator's category, within each scheme's amount range, and the min / max / step periods are not applied since they are hidden in this mode. Until 10 November 2026 Fusion Pay was left out of a headless product's credit offers in this mode. The classic storefront keeps showing TBI's own calculator. See [[headless-catalogue-reads]].
| **Min period** | Lower bound (months) of the period range. | Empty | Required when calculator is OFF. Min 3, max 60. |
| **Max period** | Upper bound (months) of the period range. | Empty | Required when calculator is OFF. Min 3, max 60. |
| **Step period** | Increment between selectable periods; only periods where `(period − min_period) mod step_period = 0` are offered. | Empty | Required when calculator is OFF. Min 3, max 60. |

### Free leasing

| Field / Control | What it does | Default | Validation / notes |
|-----------------|--------------|---------|--------------------|
| **Title for interest-free leases** | Heading the customer sees above the 0%-interest plans block in the pricing table. | Empty | Required when calculator is OFF. Plain text. |
| **Discounted products** | When ON, products with an active CloudCart discount are excluded from free-leasing offers (TBI's `is_promo = 0` plans only). | OFF | Switch. |

### TBI tiers (promo button on product page)

With **TBI tiers** (`promo_button`) on, CloudCart fetches TBI's tier multipliers and shows one **Period for button** input per returned tier, plus **Select button for product page** (four styles); with no tiers returned, a *"There are no predefined leasing schemes added to the account."* warning appears. Fields and the re-fetch on save: [[fusion-pay-settings-tiers]].

## Business rules

### Two parallel credential sets

The merchant maintains both test and live credentials simultaneously. The **mode** switch picks which set is active for the storefront. Switching modes does NOT erase the inactive set — the merchant can flip back. This is the same pattern as Revolut / Stripe in CloudCart.

### Period filtering at checkout

At checkout, CloudCart filters TBI's returned variants by:

1. `amount_min ≤ price ≤ amount_max`
2. `period ≥ min_period` and `period ≤ max_period` (each if configured)
3. `(period − min_period) mod step_period = 0` (if `step_period` configured)
4. Category match (the product's category must be in the variant's eligible-categories list)

If `free_leasing_for_discounted_products = 1` and any cart product has an active discount, the filter additionally drops `is_promo = 1` variants (so the customer can't double-stack a coupon discount with TBI's 0% promo).

### Endpoint and plan-gating

Both `live` and `test` endpoints share the same TBI base URL — the mode switch only changes which credential triple is sent. Not plan-gated.

## Related

- [[payment-providers-fusion-pay]] — parent hub for Fusion Pay.
- [[payment-providers-fusion-pay-schemes]] — per-product TBI free-leasing scheme mapping.
- [[fusion-pay-settings-tiers]] — the TBI tiers box and its re-fetch on save.
- [[payment-providers-tbi]] — the legacy TBI integration (no API, local rate calculation only).
- [[payment-providers]] — top-level Payment Providers area.

## Open questions

_None._
