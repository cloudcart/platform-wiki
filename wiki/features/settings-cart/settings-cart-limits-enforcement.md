---
type: feature
nav_path: "Settings → Cart and checkout → Order limits and stock decrement"
route_name: cart.settings
route_path: /admin/settings/cart
aliases: ["Minimum order amount not working", "Max order amount", "Cart cap", "No more than N allowed in cart", "Negative minimum order", "checkout_min_price", "cart_max_products", "cart_max_quantity"]
tags: [settings, cart, checkout, orders, limits]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 4
---

> Part of [[settings-cart-limits-and-decrement]] (in [[settings-cart]]).

# Cart and checkout — Order amount and cart caps: enforcement

## Purpose

How the **Minimum amount for an order**, **Maximum amount of products in the cart**, `cart_max_products` and `cart_max_quantity` fields are enforced on the storefront, what the customer sees when a limit is hit, how blank values are saved, and which of them are validated non-negative.

## Where to find it

Sidebar → Settings → **Cart and checkout** → box **Order and product quantities** (`order_quantity`).

## What the merchant can do here

- Set or clear the limits in the field table on [[settings-cart-limits-and-decrement]]; this page explains how they behave.

## Settings & fields

The fields are listed with their labels and notes on [[settings-cart-limits-and-decrement]].

## Business rules

### Min/Max order value is checked when the customer OPENS checkout

The `checkout_min_price` / `checkout_max_price` checks run when the customer **arrives at the checkout page**, not when they submit the order. The maximum is also checked while the cart is built: an add to cart or a quantity change that would take the products total over `checkout_max_price` is refused with the same message. The minimum is checked only at checkout.

A cart below the minimum can be filled, and the **Proceed to checkout** button stays active and works. Instead of the checkout form, the page then shows **only the error message**: the step sequence is replaced by it, so there is no form to fill in and nothing to submit.

- Below `checkout_min_price` → *"The value of your order must be greater than {amount}"* (BG *"Минимална сума за поръчка е {amount}"*), with the minimum formatted in the store currency.
- Above `checkout_max_price` → *"The maximum amount for products in the cart is {amount}"* (BG *"Максималната сума за продукти в количката е {amount}"*).

The customer's way out is to go back to the cart and change the quantities.

### `cart_max_products` and `cart_max_quantity` cap different things, both at add-to-cart

Neither is a per-customer cap, and neither waits for submit — both are enforced the moment an item is added or its quantity changed:

| Setting | What it caps |
|---|---|
| `cart_max_products` | the quantity of a **single variant** on one cart line |
| `cart_max_quantity` | the **total quantity across the whole cart** |

Exceeding either is refused at that moment with *"Cannot purchase more than N product"* (BG *"Можете да поръчате максимум N"*), so a cart that breaks a cap cannot be built in the first place. Blank = 0 = no cap.

These are the platform's default texts; a theme or the store's own translations can word them differently.

### Numeric defaults on save

The save handler explicitly defaults `checkout_min_price`, `checkout_max_price`, `cart_max_products`, `cart_max_quantity`, and `product_threshold` to `0` if empty on submit. Clearing a field is equivalent to setting it to 0 (i.e., "no limit" for the first four; "no low-stock email" for the threshold). See the hub [[settings-cart]] for the cross-cutting save-handler rules.

### Non-negative validation is inconsistent (only `product_threshold` is guarded)

Only **`product_threshold`** is validated non-negative server-side (`nullable|sometimes|numeric|int|min:0`). The four order/cart caps have **no server-side non-negative validation** — the save handler only casts them (`checkout_min_price` / `checkout_max_price` via `floatval`, `cart_max_products` / `cart_max_quantity` via `intval`), which **preserve negatives**. So a value below 0 sent to those four (e.g. via the JSON-API / a crafted request) is stored as-is.

Client-side the admin form floors **`checkout_max_price`, `cart_max_products`, and `cart_max_quantity`** at 0 (input `min: 0`), so a merchant cannot type a negative there. But **`checkout_min_price` has no client `min` either** — so a **negative minimum-order amount can be entered directly in the form and saved**. Worth fixing at both layers (form `min: 0` on `checkout_min_price` + backend `min:0` validation on all four). `(verify the storefront checkout effect of a negative minimum-order amount.)`

## Related

- [[settings-cart-limits-and-decrement]] — the Order and product quantities box (fields, stock decrement, low-stock threshold, order number, auto-complete).
- [[settings-cart]] — hub; cross-cutting save-handler rules.
- [[discount-stacking]] — discount application interacts with `checkout_min_price` / `checkout_max_price` (post-discount totals are what's compared).

## Open questions

_None._
