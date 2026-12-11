---
type: feature
nav_path: "Apps → Cart Rules → Conditions"
route_name: ""
route_path: ""
aliases: ["Cart rule filter types", "Cart rule filter taxonomy", "Cart / Product / Customer filters", "Customer-level filters", "Количество на продукта", "Брой продукти в количката"]
tags: [apps, cart-rules, marketing, promotions, conditions, triggers, filters]
plan_gates: ["cart_rules_conditions"]
created: 2026-11-17
updated: 2026-12-11
source_count: 4
---

> Part of [[cart-rules-conditions]] (itself part of [[apps-cart-rules]]).

# Cart Rules — Conditions: filter taxonomy

## Purpose

The list of `filter_type` values each `condition_type` allows — **Cart**, **Product** or **Customer** — with what each filter checks, and what customer-level filters cannot check. Which scope to pick (the cart-vs-product quantity trap) is explained on [[cart-rules-conditions]].

## Where to find it

Each row in the **rule editor** (new rule: `/admin/apps/cart-rules/rules/create/:type/:rule`; existing rule: `/admin/apps/cart-rules/rules/:id`) has a *Triggers* section. Click *Add additional condition* to add a row-trigger; the picker exposes the four parts of a condition (`condition_type` → `filter_type` → `value_type` → `value`). Action-triggers (a different, narrower list) live inside the row's *Action* block — see [[cart-rules-actions]].

## What the merchant can do here

- Pick a `filter_type` allowed for the chosen `condition_type`.

## Settings & fields

### Cart-level filters (`condition_type = "cart"`)

| Filter (`filter_type`) | What it checks | Value type |
|---|---|---|
| `cart_amount` | Total of the product lines after discounts, at the prices as entered in the store (with VAT when the store's prices include VAT); shipping and payment fees are not part of it. First in a row it measures the **whole cart**; placed after a product condition it measures only the lines matched so far ([[cart-rules-conditions]]) | numeric (cents) |
| `cart_products_count` | First in a row: the number of **different products** in the whole cart — several variants of one product count once. Placed after a product condition: the number of matched **lines**, so two variants of one product count twice. Never the units of one product | numeric |
| `cart_quantity` | **Total units** across all products (`products.sum('quantity')`) — cart-wide, **not** one product's quantity | numeric |

A [[bundle|Bundle]] is one cart line: `cart_products_count` counts it as one product, `cart_quantity` counts its quantity, and the products inside it are not counted; `cart_amount` includes its price. A cart-level **percent** action is taken off the cart subtotal, Bundle lines included. Gift cards and wallet top-ups are left out of every Cart Rule count and total.

### Product-level filters (`condition_type = "product"`)

| Filter (`filter_type`) | What it checks | Notes |
|---|---|---|
| `product` | Specific product IDs | Record-set: operator IN / NOT IN + array of product IDs |
| `vendor` | Specific vendor(s) | Record-set IN / NOT IN |
| `category` | Specific category/ies | Record-set IN / NOT IN |
| `tag` | Specific tag(s) | Record-set IN / NOT IN |
| `selection` | Specific smart-collection(s) | Record-set IN / NOT IN |
| `product_title` | Title comparison | String (contains / equals / starts / ends) |
| `product_variant` | A variant attribute (Size = L) | String |
| `product_option` | A line option (engraving, gift wrap selected) | String — see [[products-options-overview]] |
| `product_new` | Product flagged "new" | yes / no |
| `product_featured` | Product is featured | yes / no |
| `product_sale` | Product is on sale — *yes* when the cart line already carries a discount (for example a product discount from [[marketing-discounts]]); *no* when it is at full price. Pairing *no* with a percent action leaves already-discounted lines out | yes / no |
| `product_amount` | Value of **one specific product line** (its price × qty) — not the cart total | numeric (cents) |
| `product_line_amount` | Same as `product_amount` — one line's value | numeric (cents) |
| `product_quantity` | **Units of one specific product** (its variant lines added together). Use this for *"N or more of a particular product"* (UI: *Продукт → Количество на продукта*) — **not** the cart-wide `cart_quantity` / `cart_products_count` | numeric |

### Customer-level filters (`condition_type = "customer"`)

| Filter (`filter_type`) | What it checks | Notes |
|---|---|---|
| `order_amount` | The customer's lifetime spend, the same stored figure as the **Revenue** column of the customer list | numeric. Counts orders that are paid or completed, or fulfilled and not cancelled / refunded, net of partial-return refunds. Unpaid and cancelled orders do not count. |
| `order_count` | The number of those orders (the **Completed orders** column) | numeric. Pending orders awaiting payment do not count until paid. |
| `customer_group` | Membership in specific group(s) | Matches when the shopper's group is one of those selected. The editor offers no In / Not in choice here, and a `not_in` sent through the API is ignored. **Guests** targets guest checkouts; to target registered customers, select every group except Guests. |

**Customer filters cannot check:** campaign / segment membership (Cart Rules don't read it), the date of the last order, or average order value — only the lifetime aggregates above are exposed. To target any of these, build a [[marketing-segments|Segment]], assign its members to a custom group via [[customers-custom-groups]], then trigger on the `customer_group`.

## Business rules

How product-level triggers in a row intersect, and how condition order sets what a cart condition measures, is on [[cart-rules-conditions]]. Operators per filter family are on [[cart-rules-conditions-operators-values]].

## Related

- [[cart-rules-conditions]] — conditions hub (cart vs product scope, per-product intersection).
- [[cart-rules-conditions-operators-values]] — operator pools and value scale for these filters.
- [[apps-cart-rules]] — Cart Rules hub.
- [[products-options-overview]] — product options referenced by `product_option`.
- [[marketing-segments]] — segment → group bridge for advanced customer targeting.
- [[customers-custom-groups]] — custom customer groups referenced via `customer_group`.

## Open questions

None.
