---
type: feature
nav_path: "Apps → Cart Rules → Conditions"
route_name: ""
route_path: ""
aliases: ["Cart rule conditions", "Cart rule triggers", "Cart rule filters", "Condition types", "Filter taxonomy", "Operator pools"]
tags: [apps, cart-rules, marketing, promotions, conditions, triggers]
plan_gates: ["cart_rules_conditions"]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[apps-cart-rules]]. See the hub for the other aspects (actions, scoping, stacking, cooldowns, examples, known issues).

# Cart Rules — Conditions (triggers)

## Purpose

A **condition** (also called a "trigger") is the *if* in *if-this-then-that*: it decides whether a row's action fires against a given cart. Every condition is a 4-part declaration — `condition_type` → `filter_type` → `value_type` (operator) → `value` (plus optional `sub_value` / `records` / `operator` for record-set matching).

Pick ONE `condition_type` first; that choice limits which `filter_type` values are allowed; the `filter_type` then fixes which operator pool (numeric / string / record-set) the comparison may use.

Triggers within a row are joined with **AND**. To express OR, use multiple rows in one rule, or multiple rules. The `cart_rules_conditions` plan feature caps row-triggers per row (default fallback: 5).

## Where to find it

Each row in the **rule editor** (new rule: `/admin/apps/cart-rules/rules/create/:type/:rule`; existing rule: `/admin/apps/cart-rules/rules/:id`) has a *Triggers* section. Click *Add additional condition* to add a row-trigger; the picker exposes the four parts above. Action-triggers (a different, narrower list) live inside the row's *Action* block — see [[cart-rules-actions]].

## Aspect pages

- [[cart-rules-conditions-filters]] — which `filter_type` values each `condition_type` (Cart / Product / Customer) offers, and what customer filters cannot check.
- [[cart-rules-conditions-operators-values]] — the `value_type` vs `operator` fields, the three operator pools, the human-value ×100 scale, the `sub_value` rule and the save-time schema validation.

## What the merchant can do here

- Add up to `cart_rules_conditions` row-triggers per row (default 5).
- Pick a `condition_type`: **Cart**, **Product**, or **Customer**.
- Pick a `filter_type` allowed for that condition type.
- Pick a comparison operator from that filter's operator pool.
- Provide the comparison value (with optional `sub_value` for `between`).

## Settings & fields

### Cart-level vs product-level — the distinction that changes the rule's meaning

The **`condition_type`** decides *what* is measured, and picking the wrong scope silently changes what the rule means:

- A **`cart`** filter measures the **whole cart** — all products together.
- A **`product`** filter measures **one specific product line** — the product(s) the row scopes to.

The sharpest trap is **quantity**:

| Merchant intent | Correct filter | What it measures |
|---|---|---|
| *"Buy **2 or more of a specific product**"* | **Product → `product_quantity`** (UI: *Продукт → Количество на продукта*), operator `gte`/`gt`, value `2` | the units of **that product**, its variant lines added together |
| *"Cart has **5+ items total**" (any products)* | **Cart → `cart_quantity`** (UI: cart quantity) | the **sum of every line's quantity** — cart-wide |
| *"Cart has **3+ different products**"* | **Cart → `cart_products_count`** (UI: *Количка → Брой продукти в количката*) | the number of **different products** — cart-wide; variants of one product count once |

So *"buy 2 of product X"* is **Product → `product_quantity` ≥ 2**, usually paired with a condition selecting product X or its category; `cart_quantity` / `cart_products_count` alone fire for any cart with 2 units / 2 products. The same split applies to value: `product_amount` / `product_line_amount` = one line; `cart_amount` = the cart (see *Business rules* for condition order).

The full filter tables per condition type are in [[cart-rules-conditions-filters]]. The operator pools (numeric / string / record-set), the ×100 value scale, the `sub_value` rule and schema validation on save are in [[cart-rules-conditions-operators-values]].

## Business rules

### Product-level triggers in a row are matched PER-PRODUCT (intersected)

When a row has several **product-level** triggers, they are evaluated against the **same product line**: the engine keeps the set of cart products that satisfy each product trigger and **intersects** them (`array_intersect`). So a row with **`category = X` AND `product_quantity ≥ 2`** matches only if **one product is BOTH in category X AND has quantity ≥ 2** — i.e. *"2 or more of a product in category X"*. It does **not** match "1 product from category X plus 2 of some unrelated product". This intersection is exactly what makes *"buy N of a specific product / category → discount"* expressible: pair a product record-set trigger (`product` / `category` / `vendor` / `selection` / `tag`) with **`product_quantity`** in the same row.

**Cart-level triggers follow the order of the row's conditions.** Conditions are checked top to bottom. A cart condition (`cart_quantity`, `cart_amount`, `cart_products_count`) placed **after** a product condition measures only the lines that matched so far; placed first, it measures the whole cart. So *"3 or more units from category X, any mix of products"* (mixed flavours) is **Product → category X**, then **Cart → cart quantity ≥ 3**: the units of every category-X line are summed. `product_quantity` instead counts one product's units (its variants together), never several products. Customer conditions always measure the customer.

**One product from category A and one from category B cannot be required.** Two category conditions in a row intersect on the same line, and a line counts only its product's main category, so such a row never matches. The nearest shape is a condition on A with the action aimed at B (*"buy from A, get the discount on B"*) — see [[cart-rules-actions]].

- **AND across triggers within a row.** All triggers in the row must match for its action to fire.
- **OR across rows of the same rule** is not what it looks like — multi-row rules are an OR-fallback ladder where only ONE row fires per rule. See [[cart-rules-stacking]] for the reverse-evaluation rule.
- **Cart-side values match the POST-DISCOUNT amount.** Each line's amount is taken after [[marketing-discounts]] apply, so *"cart_amount > 100"* tests the discounted total, not the catalog total.
- **Every cart line is counted except gift cards and wallet top-ups.** A product added by a [[apps-up-cross-sell|Cross-Sell]] offer, a free gift included, is matched by its vendor, category or tag and counts in quantities and product counts like any other line; its amount is taken after its discount.
- **Deleted records silently disappear from record-set triggers** — see [[cart-rules-known-issues]] for the orphan-reference behaviour (especially dangerous for `not_in`).

## Related

- [[apps-cart-rules]] — hub.
- [[cart-rule]] — Cart Rule entity that holds these conditions.
- [[cart-rules-actions]] — actions also use this filter taxonomy (with extras like `product_lowest_price`).
- [[cart-rules-stacking]] — how matched rules interact; the cents-vs-percent scale gotcha.
- [[cart-rules-known-issues]] — empty-row-trigger bug; deleted-reference orphaning.
- [[products-options-overview]] — product options referenced by `product_option`.
- [[marketing-segments]] — segment → group bridge for advanced customer targeting.
- [[customers-custom-groups]] — custom customer groups referenced via `customer_group`.
- [[cart-rules-conditions-filters]] — filter taxonomy per condition type.
- [[cart-rules-conditions-operators-values]] — operators, value scale, schema validation.

## Open questions

None.
