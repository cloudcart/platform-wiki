---
type: concept
nav_path: "Concept → Shipping calculation → Rate models"
aliases: ["Shipping rate models", "Based on price", "Based on weight", "Based on price and weight", "Local pickup shipping", "Marketplace shipping", "Rate-row table", "Custom shipping methods", "Тегло и цена", "По цена", "По тегло", "Локално вземане", "Blank upper bound", "Empty to value", "Empty upper weight", "до кг празно", "Празна горна граница", "до безкрайност", "no upper limit", "Shipping method not showing at checkout", "Why is my shipping method missing", "Доставката не се показва"]
tags: [shipping, checkout, rates, custom-methods, marketplace, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 2
---

> Part of [[shipping-calculation]]. See the hub for the other aspects (geo gating, carrier integrations, the checkout cascade, COD surcharge, discounts + Cart Rules, persistence).

# Shipping — rate models

## Definition

Every shipping method on [[settings-shipping]] has exactly one **rate model** — the algorithm that converts a cart into a shipping quote. CloudCart supports five:

| `type` | Source of the quote | Editable by merchant |
|--------|---------------------|----------------------|
| `price` | Rate-row table indexed by cart **subtotal** | YES — full table |
| `weight` | Rate-row table indexed by cart **total weight** | YES — full table |
| `price_and_weight` | Rate-row table with BOTH dimensions | YES — full table |
| `marketplace` | Flat pickup fee at a physical store location | YES — pickup fee per location |
| `integration` | Live API call to the carrier's `getQuotes` endpoint | NO — carrier owns the price |

Custom-method models (`price`, `weight`, `price_and_weight`, `marketplace`) live entirely on CloudCart — rate rows in the merchant's database, edited from the method's settings page. Carrier integrations (`integration`) are documented separately on [[shipping-calc-carrier-integrations]].

The three table models match the cart against `from / to` rows: both bounds inclusive, a blank `to` means no upper limit, the cheapest overlapping row wins, and no matching row drops the method. The full row semantics and a worked example per model are on [[shipping-calc-rate-rows]].

## Scope

Covered:

- The five rate models and which is editable by the merchant.
- Rate-row table semantics: both bounds inclusive, blank-`to` unbounded, `$0` = zero price.
- **Based on price** lookup against the cart's product lines after the discounts that lower the product prices (product discounts, discount codes on the products, Cart Rule product changes), before shipping.
- **Based on weight** lookup against cart total weight (sum of `weight × quantity` in the store's [[settings-general]] unit — kg or lb); products with no weight = zero weight, which under-quotes. A carrier app's own rate table instead counts each unweighted unit at that app's **Default weight for one item** (BoxNow: 100 g unless changed, [[apps-boxnow]]).
- **Based on price and weight** — two-dimensional matching.
- **Local Pickup / Marketplace** — physical store location selection with configured pickup fee.
- **Category-rate split** — Step 4 of the cascade; the per-category table is tried first, else the default table; never summed.

Not covered here:

- The live carrier API path (`type = integration`) — see [[shipping-calc-carrier-integrations]].
- How the method becomes available for the cart's address — see [[shipping-calc-geo-gating]].
- The full Step 1–8 cascade — see [[shipping-calc-cascade]].
- COD surcharge mechanics — see [[shipping-calc-cod-surcharge]].
- Free-shipping discounts vs `$0` rate rows — see [[shipping-calc-discounts-rules]].

## Contrasts

- **Custom rate rows vs. carrier-quoted prices** — custom-method rows are fully under merchant control. Carrier-integration prices are opaque and cannot be overridden on the rate level (only via [[apps-cart-rules]] post-quote).
- **`$0` rate row vs. Free-Shipping discount** — `$0` row makes THIS METHOD free for the bracket; discount adds a negative offset to whatever the carrier quoted. See [[shipping-calc-discounts-rules]].
- **`price` vs. `weight` vs. `price_and_weight`** — choose `price` when freight cost correlates with order value (digital + light goods, retail). Choose `weight` when freight cost correlates with mass (bulky goods). Choose `price_and_weight` when the merchant's logistics partner prices by both dimensions (e.g., heavy + cheap items vs. light + expensive items).
- **`marketplace` vs. zero-priced custom method** — marketplace forces the customer to pick a physical [[apps-store-locations|store location]]; a zero-priced custom method has no location step. Use marketplace only when the merchant runs physical pickup points; otherwise a `$0` row on a normal `price` method is simpler.

## Where it applies

### Local Pickup / Marketplace (`type = marketplace`)

The customer does not pay a typical shipping fee — they pick a physical **store location** the merchant has configured via the Stores app ([[apps-store-locations]]). The checkout shipping line reads *"Local pickup from [Store Name]"* and the configured pickup fee (often `0`). Available only when the Stores app is installed and at least one location is defined.

### Category-rate split (Step 4 of the cascade, custom methods only)

Custom methods support a SECOND rate table scoped to specific product categories. When "Different price for categories" is turned ON for the method:

- The lookup value is still the **whole cart** (subtotal, weight, or both). If a category row matches it for the category of **any** product in the cart, the **cheapest** such row prices the whole method.
- Otherwise the default table is used. The two tables are **never summed** or split per line.
- A product counts with its **main and additional categories and their parent categories**, so a row set on a parent category also matches products in its subcategories. Lines whose **Requires shipping** is off take no part in the category match.

Useful for "heavy furniture costs more to ship than other products" patterns. On a custom method it applies to `price`, `weight` and `price_and_weight`; `marketplace` has none. Courier apps priced from their own fixed table (by price, by weight, or both — [[shipping-calc-rate-card-fields]]) use the same rule through their category sub-switch, e.g. [[apps-boxnow]]; a live courier price has no category rows.

### Lines that do not need shipping

A line whose **Requires shipping** is off still counts in the cart value used for the lookup, and in the weight with whatever weight the product holds (zero when none is saved). It does not take part in the category match.

## Aspect pages

- [[shipping-calc-rate-rows]] — rate-row table semantics (inclusive bounds, blank `to`, overlaps, gaps, `$0`) and worked examples for Based on price / weight / price and weight.

## Related

- [[shipping-calculation]] — hub.
- [[shipping-calc-geo-gating]] — geographic filtering that runs BEFORE rate-row lookup.
- [[shipping-calc-carrier-integrations]] — the `integration` rate model.
- [[shipping-calc-cascade]] — full Step 1–8 sequence with rate-row lookup as Step 3.
- [[shipping-calc-discounts-rules]] — `$0` rate row vs. free-shipping discount.
- [[settings-shipping]] — the method-edit screen with the rate-row table editor.
- [[settings-general]] — store unit-system (kg vs. lb) used by `weight` model.
- [[apps-store-locations]] — store-locations app required by the `marketplace` model.

## Open Questions

- (verify) **Multi-package / split shipments.** CloudCart's rate models treat each cart as a single package — there is no platform-wide multi-package layer that splits a large order into multiple labels at the calculation step. Some carrier integrations (Speedy, Econt) expose multi-package fields on their own per-app forms; behaviour varies per carrier and is documented on each integration's dedicated page rather than here.
