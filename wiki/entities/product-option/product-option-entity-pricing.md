---
type: entity
nav_path: "Entity → Product Option → Pricing"
aliases: ["Product Option pricing", "Option price modifier", "Option surcharge", "Option amount type", "Option per-value modifier", "Option allow negative", "Option price impact"]
tags: [catalog, products, options, pricing, entity]
created: 2026-06-10
updated: 2026-12-11
source_count: 2
---

> Part of [[product-option]]. See the hub for the other aspects (attributes, order-line storage, scoping + edge cases).

# Product Option — Pricing

## Identity

How a Product Option modifies the line total at cart-calculation time. Most Options are informational (no price impact), but the merchant can attach a surcharge — flat or percentage, once-per-line or per-quantity, before or after discount, and optionally negative (a credit). This aspect documents the full price-modifier model and the calculation rules. The non-pricing fields (Name, input type, Required, Storefront name) are in [[product-option-entity-attributes]].

## Aliases

- **Price impact** / **Option surcharge** — the merchant-facing term for the modifier.
- **Amount type** (`amount_type`) — flat vs percent aggregation rule.
- **Per-value modifier** — per-choice surcharge on Select / Radio / Checkbox.
- **Allow negative** (`allow_negative`) — on length / square options, lets the customer order less than one price unit.

## Key Attributes

| Attribute | What the merchant controls | Notes |
|-----------|----------------------------|-------|
| **Price impact** | Optional — an amount per value (or per option for text / textarea / file), its **Type of the value** (% or fixed amount), and **Calculate the price for each** | When set, the Option adds to the line total at cart-calculation time: a fixed amount (e.g. +5 EUR for gift wrap) or a percent of the product price, once per line or per unit of quantity. Length / square options instead scale the product price by the entered size. With no amount the Option is informational only. |
| **Amount type** (`amount_type`) | The aggregation rule applied when the Option carries a price modifier | One of: `fixed` (an amount in the store currency) or `percent` (percentage of the parent product's price). The `per_item = 1` flag flips the surcharge to a per-quantity multiplier when ON. |
| **Per-value price modifier** | Per-row amount (Select / Radio / Checkbox types only) | Each discrete value can carry its own surcharge — e.g., "Standard font: +0", "Italic font: +2 EUR", "Calligraphy font: +5 EUR". |
| **Apply over price type** (`apply_over_price_type`) | **Apply over**: Regular price / Discounted price | For a %-type Option only: whether the percent is taken of the product's regular or its discounted price. |
| **Allow negative** (`allow_negative`) | Length / square only: the switch *Allow the purchase of a value less than the price of the product* | Lets the customer enter less than one price unit (e.g. 50 cm of a per-metre product). A negative per-value amount is accepted with or without it. |
| **Min square** (`min_square`) | **Round to size** on length and square options | A smaller entered size is charged as this minimum; the customer is not stopped. |

## Calculation rules

### Per-value price modifiers stack additively on Checkbox

Per-value price modifiers on Select / Radio apply to the single picked value. On a **Checkbox**-type Option, modifiers **sum additively** when the customer ticks multiple boxes — checking 2 or 3 boxes adds the surcharge from each. There is no alternative aggregation rule. (The Checkbox multi-pick behaviour itself is documented in [[product-option-entity-attributes]].)

### Option price tax follows the product's line

Option price modifiers are taxed with the product's order line, at the rate that line gets: the store's VAT rule for the customer's region, or a per-category override for the product's category ([[tax-overrides]]). Neither a product nor an option carries a tax class of its own.

### Measurement types auto-force `per_item = 1`

When the merchant saves an Option of type `length`, `weight`, or `square`, the platform sets `per_item = 1`. These Options carry no amount of their own: they scale the product's price by the entered size, per unit in the cart — see [[products-options-pricing]].

### Option fees and discounts

A promo code on a product line is computed on the line total *including* Option fees. A no-code product [[discount]] lowers the product's own price only; the Option fees are added after it (see [[percent-discount-targeting]]). The **Apply over** setting decides whether a %-type Option fee is taken of the pre- or post-discount product price.

## Where it appears

- [[products-options-overview]] — where the merchant sets the price impact, amount type, per-value modifiers, and the negative / min-square flags.
- [[apps-product-options-settings-new]] — app-level configuration that can set defaults for the Options system.
- [[cart]] — the surcharge is applied to the line total at cart-calculation time.
- [[order]] — the resulting line total (including the surcharge) is snapshotted onto the order — see [[product-option-entity-order-storage]].

## Related

- [[product-option]] — hub.
- [[product-option-entity-attributes]] — the non-pricing fields + the Checkbox multi-pick mechanics referenced above.
- [[product-option-entity-order-storage]] — how the computed surcharge + picked value snapshot onto the order line.
- [[discount]] — line-level discounts apply to the line total including Option surcharges.
- [[product]] — the parent product whose price the surcharge uses as its base.

## Open Questions

None.
