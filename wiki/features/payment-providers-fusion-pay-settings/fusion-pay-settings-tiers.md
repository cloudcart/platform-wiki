---
type: feature
nav_path: "Payment Providers → Fusion Pay → Settings"
route_name: apps.fusion_pay.settings
route_path: /admin/payment-providers/fusion_pay/settings
aliases: ["TBI tiers", "TBI tiers settings", "Fusion Pay promo button", "Fusion Pay product page button", "Period for button", "No predefined leasing schemes", "Update leasing schemes", "Select button for product page", "Бутон ТБИ на продуктовата страница"]
tags: [paymentproviders, payment-providers, fusion-pay, tbi-bank, bnpl, settings, product-page]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 1
---

> Part of [[payment-providers-fusion-pay-settings]] (the Fusion Pay **Settings** tab; hub [[payment-providers-fusion-pay]]).

# Fusion Pay — TBI tiers (product-page promo button)

## Purpose

The **TBI tiers** box of the Fusion Pay Settings tab: the promo button on the product page, its up-to-three tier periods fetched from TBI, the button's look, the warning when TBI returns no tiers, and how the tier data is re-fetched on save.

## Where to find it

Sidebar → **Payment Providers** → **Fusion Pay** → **Settings** tab → **TBI tiers** box. Route: `/admin/payment-providers/fusion_pay/settings`.

## What the merchant can do here

- Switch **TBI tiers** (`promo_button`) on to show the promo button on product pages.
- Set the period of each tier's button and pick one of four button styles.

## Settings & fields

### TBI tiers (promo button on product page)

The tier section is a **mini-wizard inside the Settings tab**. Flipping the `promo_button` switch ON makes CloudCart fetch TBI's tier multipliers and add one number-input per returned tier (`tier_1`, `tier_2`, `tier_3`), each labelled with the live TBI data.

| Field / Control | What it does | Default | Validation / notes |
|-----------------|--------------|---------|--------------------|
| **TBI tiers** (`promo_button`) | Master switch — when ON, fetches TBI's tier multipliers and renders tier inputs; OFF hides them. | OFF | Switch (`trueValue: 1`, `falseValue: 0`). |
| **"No predefined leasing schemes" warning** | If `promo_button` is ON but TBI returns zero tiers, a slide-up panel renders: *"There are no predefined leasing schemes added to the account."* with an **Update leasing schemes** button to retry. | Hidden | Usually means TBI hasn't activated the tier feature on the merchant's reseller account; the merchant contacts TBI. |
| **Period for button (tier N)** (one per returned tier) | Months that tier's button uses. Label: *"Period for button (to {amount_format}) — Monthly interest rate: {percent}"*, where `{amount_format}` is the TBI max order amount for the tier and `{percent}` its monthly multiplier. | TBI's recommended period (typically 12 / 48 / 60 for tiers 1 / 2 / 3) | Number input. Range 3-60. Visible only when `promo_button` = 1; auto-populated from TBI. |
| **Select button for product page** (`promo_button_id`) | Picks one of four button visual styles, shown as a radio group with mock-up previews ("Buy with [Fusion Pay logo] / 3 installments of BGN 123.40"): orange background (white logo), black background (white logo), white background (black logo), and a tinted variant. | None | Radio. Visible only when `promo_button` = 1. Saved as `configuration.promo_button_id`. |

## Business rules

### Tier multipliers are re-fetched on save

On save, CloudCart re-fetches the tier data (saved as `tierSettings`) whenever **any** of the three tier periods (`tier_1`, `tier_2`, `tier_3`) is present in the submitted configuration — not only when `promo_button` is on, so changing a period value alone triggers a fresh fetch. The `promo_button` flag only controls whether the storefront button renders. On the product page the button reads *Купи с* (en *Buy with*) followed by the tbi logo, then the number of months and the monthly amount (*вноски по* …). TBI returns per-tier max order amounts and monthly-rate multipliers (as percentages), cached so the button shows amount/rate labels without re-calling TBI on every page load. _(verified)_

### When TBI answers with an error

Only a successful TBI answer is kept as the tier data. While TBI answers with an error, the product-page button is not shown and TBI is asked again at most every 10 minutes; once it answers, the button shows again. Storing the tier data changes nothing else in the saved settings (the **TBI Calculator** switch keeps its value). See [[fusion-pay-application-status]].

## Related

- [[payment-providers-fusion-pay-settings]] — the rest of the Settings tab.
- [[payment-providers-fusion-pay]] — parent hub for Fusion Pay.
- [[payment-providers-fusion-pay-schemes]] — per-product TBI free-leasing scheme mapping.
- [[fusion-pay-application-status]] — the shopper's application and the payment status.

## Open questions

_None._
