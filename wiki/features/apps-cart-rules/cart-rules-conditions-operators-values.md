---
type: feature
nav_path: "Apps → Cart Rules → Conditions"
route_name: ""
route_path: ""
aliases: ["Cart rule operators", "Operator pools", "value_type vs operator", "Cart rule value scale", "Cart rule schema validation"]
tags: [apps, cart-rules, marketing, promotions, conditions, triggers, operators]
plan_gates: ["cart_rules_conditions"]
created: 2026-11-17
updated: 2026-12-11
source_count: 4
---

> Part of [[cart-rules-conditions]] (itself part of [[apps-cart-rules]]).

# Cart Rules — Conditions: operators, values and validation

## Purpose

How the comparison in a condition is stored and checked: the two different operator fields, the three operator pools, the human value you enter and how it is scaled, the `sub_value` rule for ranges, and the schema checks that run on save. The filters themselves are listed on [[cart-rules-conditions-filters]].

## Where to find it

Each row in the **rule editor** (new rule: `/admin/apps/cart-rules/rules/create/:type/:rule`; existing rule: `/admin/apps/cart-rules/rules/:id`) has a *Triggers* section. Click *Add additional condition* to add a row-trigger; the picker exposes the four parts of a condition (`condition_type` → `filter_type` → `value_type` → `value`). Action-triggers (a different, narrower list) live inside the row's *Action* block — see [[cart-rules-actions]].

## What the merchant can do here

- Pick a comparison operator from that filter's operator pool.
- Provide the comparison value (with optional `sub_value` for `between`).

## Settings & fields

### Comparison operators — `value_type` vs `operator` are TWO DIFFERENT FIELDS (the #1 mistake)

Every condition shows what looks like a single "operator" dropdown, but depending on the filter it writes to **one of two different backend fields**. Confusing them is the most common way a rule silently fails:

| Filter family | UI dropdown reads | Field that holds the choice | Allowed values |
|---|---|---|---|
| **Record-set** — `product`, `vendor`, `category`, `tag`, `selection` (`customer_group` is always "in") | *In / Not in* | **`operator`** | `in`, `not_in` |
| **Numeric** — `product_quantity`, `cart_quantity`, `cart_products_count`, `product_amount`, `product_line_amount`, `cart_amount`, `order_amount`, `order_count` | *≥ / > / = / between …* | **`value_type`** | `gte`, `gt`, `lte`, `lt`, `equal`, `not_equal`, `between` |
| **String** — `product_title`, `product_variant`, `product_option` | *contains / equals / starts / …* | **`value_type`** | `contains`, `not_contains`, `equal`, `not_equal`, `start`, `end`, `in`, `not_in` |

> **The trap:** a `product_quantity` condition saved with `operator: "gte"` instead of `value_type` leaves `value_type` null; the editor shows the operator as **"Select" / "undefined"** and the condition never matches. **`operator` accepts only `in` / `not_in`** — it is not the ≥ / > / = dropdown.

**So *"2 or more of a product"* is:** `condition_type=product`, `filter_type=product_quantity`, **`value_type=gte`**, `value=2`, with **`operator` left null** (nothing to include/exclude). Only its paired record-set trigger — e.g. `category`, `operator=in`, `records=[…]` — uses `operator`. One row, two triggers, two DIFFERENT operator fields.

Available operators depend on the filter's data type. There are **three parallel operator pools** — numeric, string, record-set — and each filter draws from exactly one. Picking an operator outside the filter's pool silently returns "no match".

**Numeric pool** — for amount, quantity, line-amount, order-amount, order-count filters:

| Operator (`value_type`) | Behaviour |
|---|---|
| `equal` / `not_equal` | Exact match |
| `gt` / `gte` | Greater than / Greater than or equal |
| `lt` / `lte` | Less than / Less than or equal |
| `between` | Range, **both bounds included** (`value` ≤ x ≤ `sub_value`). A null on either side means "no bound". In a range rule two ranges can share a bound (75–150, then 150–299.99); at exactly 150 both match, and the lower row in the editor wins because rows are tested bottom-up ([[cart-rules-stacking]]). |

**String pool** — for `product_title`, `product_variant`, `product_option`. All comparisons are **case-insensitive** (both sides lowercased first), so *"Red T-Shirt"* matches condition value *"red"* under `contains`:

| Operator (`value_type`) | Behaviour |
|---|---|
| `equal` / `not_equal` | Exact match |
| `contains` / `not_contains` | Substring search |
| `start` / `end` | Starts with / Ends with |
| `in` / `not_in` | Treats the cart-side value as a comma-separated list of patterns and wildcard-matches each against the condition value. Used when the cart-side value is itself a delimited list. |

**Record-set pool** — for vendor / category / tag / selection / product / customer_group:

| Operator | Behaviour |
|---|---|
| `in` / `not_in` | The condition holds an array of record IDs (`records[]`); the cart-side value must be present in / absent from that array. |

Record-set conditions require `operator` + `records` and **forbid** `value` / `value_type`.

### Value scale — provide the HUMAN value; it is stored ×100

When you **create or edit** a rule — the admin form **and** the API both go through the same save helper — you provide the **human value**, and the platform scales it on save (verified: the platform code → `toIntegerPrice` for money, `× 100` for the action percent):

| Kind | Filters / fields | You send | Stored |
|---|---|---|---|
| **Money** | `cart_amount`, `product_amount`, `product_line_amount`, `order_amount`, action `value_type=amount` | the currency amount — **`50`** for 50 EUR | cents (`5000`) |
| **Percent** | action `value_type=percent` | the whole percent — **`10`** for 10% | ×100 (`1000`); 50% → `5000` |
| **Quantity / count** | `cart_quantity`, `cart_products_count`, `product_quantity`, `order_count` | the plain integer — **`2`** means 2 | as-is (no scaling) |

So *"cart over 50 EUR"* is **`value: 50`**, not `5000` — sending the already-×100 value would set a **100× threshold** (5000 EUR). The **stored ×100** form (money in cents, percent×100) is only what the internal cart-level stacking comparison ranks by (see [[cart-rules-stacking]]); you never enter it.

### `sub_value` rule

`sub_value` is the upper bound of a `between` range and is ignored for every other operator. In a range rule (one `between` row per tier):

- The **first** row's lower bound (`value`) may be left blank — no lower bound.
- The **last** row's upper bound (`sub_value`) may be left blank — no upper bound, so a top tier such as "251 EUR and above" is a `between` row with an empty upper field.
- Every other row needs an upper bound greater than its lower bound, and each row's lower bound must be at least the previous row's upper bound (*"Field must be at least {min}"*).
- Bounds are plain numbers and may carry cents (`150.50`). Nothing requires the ranges to be contiguous: with rows 100–150 and 151–250, a cart total of 150.50 matches neither row, the rule does not fire, and the editor shows no warning.

A numeric value of **0** is accepted (minimum 0) for every numeric filter. For `order_count`, a guest and a registered customer with no completed orders both count as 0, so `order_count` **=** `0` matches a first order.

## Business rules

### Schema validation on save

The platform validates the rule structure against a strict schema before saving:

- `filter_type` must match the `condition_type` taxonomy (product filters only when `condition_type=product`, etc.).
- Record-set filters (product / vendor / category / tag / selection / customer_group) REQUIRE `operator` (in/not_in) + `records`; `value` and `value_type` must be null.
- Numeric value filters (`cart_amount`, `cart_products_count`, `cart_quantity`, `product_amount`, `product_line_amount`, `product_quantity`, `order_amount`, `order_count`) require `value_type` from: `between`, `gt`, `gte`, `equal`, `not_equal`, `lte`, `lt` — a **null `value_type` is rejected** with *"Field is required"* (this is where a comparison mis-written into `operator` gets caught).
- **AI output still needs a check.** The AI generator's own schema permits `value_type: null`, so a generated numeric condition can arrive showing **"Select"**; pick a real operator (≥ / > / =) before saving.
- Boolean filters (`product_new`, `product_featured`, `product_sale`) require `value` from `["yes", "no"]` and a null `value_type`.

## Related

- [[cart-rules-conditions]] — conditions hub.
- [[cart-rules-conditions-filters]] — the filters each operator pool applies to.
- [[cart-rules-stacking]] — bottom-up row order at a shared range bound; the stored ×100 form used by cart-level stacking.
- [[cart-rules-actions]] — action `value_type` (amount / percent) scaled the same way.
- [[apps-cart-rules]] — Cart Rules hub.

## Open questions

None.
