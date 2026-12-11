---
type: feature
nav_path: "Marketing → Discounts → Edit form → Color settings / Discount's amount in label / Date range"
route_name: ""
route_path: "/admin/marketing/discounts"
aliases: ["Discount badge format", "Discount badge percent", "SALE ribbon", "Sale ribbon text", "Discount countdown badge", "Show timer in product listing", "Show timer in product details page", "timer_list", "timer_details", "sf.global.label.on_sale", "Discount label dont_change"]
tags: [marketing, discounts, storefront, badge, countdown]
plan_gates: ["urgency_timers"]
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---

# Discount badge, SALE ribbon and countdown

> Part of [[marketing-discounts]]. The price rows behind these elements, and when they change, are on [[discounts-storefront-display]].

## Purpose

What a discounted product shows next to its price on the storefront: the minus-value badge and its number format, the separate SALE ribbon, and the end-date countdown on product cards and the product page.

## Where to find it

**Sidebar → Marketing → Discounts → Edit form** (`/admin/marketing/discounts`). The badge colours are in **Color settings**, the amount choice in **Discount's amount in label** (radio **Show discount amount in label as:**), and the two countdown switches (**Show timer in product listing**, **Show timer in product details page**) in **Date range**. The SALE ribbon text is a storefront phrase, edited on [[settings-translations]].

## What the merchant can do here

- Show the badge amount as a percent or as a fixed amount.
- Show or hide the countdown on product cards and on the product page.
- Change the SALE ribbon text through storefront translations.

## Settings & fields

| Field / Control | Backend key | What it does |
|---|---|---|
| **Show discount amount in label as:** | `discount_amount_type_in_label` | **As percent** (`in_percent`) or **As fixed amount** (`in_flat`). |
| **Show timer in product listing** | `timer_list` | Countdown on product cards. Disabled until an end date is set. |
| **Show timer in product details page** | `timer_details` | Countdown on the product page. Disabled until an end date is set. |
| SALE ribbon text | `sf.global.label.on_sale` | Storefront phrase; by default *Sale* in English and *SALE* in Bulgarian. |

## Business rules

### Badge amount and where it shows

With **As percent**, a Percent discount's badge shows its own percentage, whatever the prices. For a Fixed or Flat discount the percent is worked out from the prices: per variant on the product page; on listings once per product, from the default variant's price row against that variant's price. Every theme shows the badge on the product page's main image; some also on product cards. Category, collection, vendor and search result pages share the same card, so search results show the same struck-through price and badge.

The number format: a Percent discount shows its rate with two decimals (*- 15.00%*); a percent worked out for a Fixed or Flat discount is rounded to two decimals and printed without trailing zeros (*- 33.33%*, *- 25%*); a fixed amount shows the saving as a price. With `dont_change`, and also when the choice matches the type (As percent on a Percent discount, As fixed amount on a Flat one), the badge shows the discount's own value: the rate for a Percent discount, the saving for the others.

### The SALE ribbon

A product (not a bundle) with a discount price row also gets a separate ribbon, beside the NEW ribbon, whose text is the storefront phrase `sf.global.label.on_sale`: by default *Sale* in English and *SALE* in Bulgarian. Its text is changed like any storefront phrase, on [[settings-translations]]. The minus-value badge is a different element.

### Countdown on cards and the product page

The `timer_list` and `timer_details` switches sit in the Date range block of the Global (Flat, Percent, Free shipping) and Fixed forms only, disabled until an end date is set; the code, Container, Quantity, Countdown and Code PRO forms have none. The countdown runs to the end of the end date (23:59:59). The `urgency_timers` plan feature can hide it ([[marketing-discounts-plan-gates]]).

It belongs to the discount whose price row gives the product its shown price, the same row as the struck-through price. So a product without a row of the timed discount shows no countdown (a Flat variant priced below the amount, a visitor outside a Fixed discount's customer group, a bundle, any code discount), and when two discounts overlap, the countdown is that of the one whose price is shown, if its switch is on. The product page is built from the active rows and follows the discount at once; product cards take the row from the listing data, which follows on the timing on [[discounts-lifecycle]].

A bundle has its own two timer switches, counting to the bundle's **Active to** date ([[bundles-list-creation]]); a regular product has no countdown setting of its own. Every catalogue theme shows the product-page countdown. The product-card countdown sits on the shared card below the price and buy button, in every theme except Jobs; its exact place is set by each theme's template.

A Countdown discount has no such switches: its timer runs at **checkout** ([[marketing-discounts-countdown]]).

## Related

- [[marketing-discounts]] — hub.
- [[discounts-storefront-display]] — the per-variant price rows, strikethrough and caching.
- [[discounts-lifecycle]] — when listings and the product page follow a switch-off or an end date.
- [[marketing-discounts-countdown]] — the checkout countdown and its popup effect.
- [[products-banners-labels]] — Labels and Banners, separate product-card decorations.
- [[settings-translations]] — where storefront phrases such as the SALE ribbon text are changed.

## Open questions

None.
