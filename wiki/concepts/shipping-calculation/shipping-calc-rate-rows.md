---
type: concept
nav_path: "Concept → Shipping calculation → Rate models → Rate-row tables"
aliases: ["Rate-row table", "Shipping rate rows", "Based on price", "Based on weight", "Based on price and weight", "По цена", "По тегло", "Тегло и цена", "Blank upper bound", "Empty to value", "Empty upper weight", "до кг празно", "Празна горна граница", "до безкрайност", "no upper limit", "Overlapping shipping brackets", "Shipping method not showing at checkout", "Доставката не се показва"]
tags: [shipping, checkout, rates, custom-methods, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 2
---

> Part of [[shipping-calculation]]; aspect of [[shipping-calc-rate-models]].

# Shipping — rate-row tables and worked examples

## Definition

The three table-based custom rate models (`price`, `weight`, `price_and_weight` — see [[shipping-calc-rate-models]]) price a cart by finding the matching row in a merchant-edited `from / to` table. This page holds the row-matching rules and a worked example per model.

### Rate-row table semantics

Every custom-method rate row has a `from / to` range and an `amount`:

- **Both bounds are inclusive.** A row matches when `from ≤ value` **and** `value ≤ to`. So a row `from = 50, to = 100` matches `50.00 ≤ subtotal ≤ 100.00` (the engine tests `from ≤ value AND (value ≤ to OR to is blank)`).
- **A blank `to` (upper bound) means NO upper limit** ("`from` and above"), the intended way to write the top row. It never makes the row invalid or hides the method. A single row with `from = 0` (or blank) and a blank `to` matches **every** cart.
- **A blank `from` (lower bound) means start at 0** — no lower limit.
- **On overlap, the cheapest matching row wins.** Because both bounds are inclusive, a boundary value (e.g. exactly `50` against rows `0–50` and `50–100`) matches BOTH rows; the engine then keeps the one with the **lowest `amount`** (category-specific rows are tried first — see the category-rate split on [[shipping-calc-rate-models]]). Overlapping brackets don't error — they resolve to the cheaper rate.
- `amount = 0` prices the method at zero: its row at checkout shows a zero amount (e.g. 0.00 €), not the word "Free" (verify per theme); no negative line, no discount paired.
- The method is **dropped** from checkout when **NO row matches**: a cart value below the lowest `from`, inside a gap between rows (rows `0–50` and `60–100`, subtotal `55`), or above a closed top row. An open-ended top row (blank `to`) prevents the high-end case, so "the upper bound is empty" is **never** the reason a method fails to show.

## Scope

Covered:

- Rate-row table semantics: both bounds inclusive, blank-`to` unbounded, blank-`from` = 0, cheapest overlapping row wins, `$0` = zero price, no match = method dropped.
- Worked examples for **Based on price**, **Based on weight** (incl. unweighted products) and **Based on price and weight**.

Not covered here: the rate-model overview, Local Pickup / Marketplace and the category-rate split — see [[shipping-calc-rate-models]].

## Contrasts

- **Overlap vs. gap** — overlapping brackets resolve to the cheaper row; a gap between rows drops the method for carts that fall in it.
- **Open top row vs. closed top row** — a blank `to` catches every cart above `from`; a closed top row drops the method above it.

## Where it applies

### Based on price (`type = price`)

Example table:

| from | to | amount |
|------|-----|--------|
| 0 | 50 | 5.00 |
| 50 | 100 | 3.00 |
| 100 | _(blank)_ | 0.00 |

- Subtotal `30` → 5.00 (only the `0–50` row matches).
- Subtotal `50` → 3.00 (`50` matches BOTH `0–50` and `50–100` — the cheaper `3.00` wins).
- Subtotal `99.99` → 3.00 (only the `50–100` row).
- Subtotal `100` → 0.00 (matches BOTH `50–100` and the open `100+` row — the cheaper `0.00` wins).
- Subtotal `5000` → 0.00 (the open top row has **no upper limit**, so it still matches).

### Based on weight (`type = weight`)

Same logic but the lookup key is cart total weight. Weight unit follows the store unit-system on [[settings-general]] (kg for metric, lb for imperial).

| from | to | amount |
|------|-----|--------|
| 0 | 2 | 4.00 |
| 2 | 5 | 6.00 |
| 5 | _(blank)_ | 10.00 |

A 1.5 kg cart → 4.00; 4.99 kg → 6.00; 10 kg → 10.00; a 500 kg cart → **still 10.00** — the `5 → blank` top row has no upper limit, so heavy carts never fall through.

**Unweighted products are a footgun.** A product with no `weight` set contributes `0` to the cart-weight calculation. A weight-based method against a cart of unweighted products quotes the lowest bracket (often `$0` if `0 ≤ from < 0.0001` matches), regardless of actual freight cost. Merchants on weight-based shipping must fill `weight` on every product.

### Based on price and weight (`type = price_and_weight`)

Rate rows have BOTH `from / to` price brackets AND `from / to` weight brackets. The matching row is the one where the cart's subtotal AND total weight both fall in range. Most complex of the custom models.

## Related

- [[shipping-calc-rate-models]] — the five rate models, marketplace and category-rate split.
- [[shipping-calculation]] — hub.
- [[shipping-calc-cascade]] — rate-row lookup as Step 3.
- [[shipping-calc-discounts-rules]] — `$0` rate row vs. free-shipping discount.
- [[settings-shipping]] — the method-edit screen with the rate-row table editor.
- [[settings-general]] — store unit-system (kg vs. lb) used by the `weight` model.

## Open Questions

None.
