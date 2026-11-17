---
type: feature
nav_path: "Settings → Cart and checkout → Order limits and stock decrement"
route_name: cart.settings
route_path: /admin/settings/cart
aliases: ["Minimum order amount not working", "Max order amount", "Cart cap", "No more than N allowed in cart", "Negative minimum order", "checkout_min_price", "cart_max_products", "cart_max_quantity"]
tags: [settings, cart, checkout, orders, limits]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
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

The `checkout_min_price` / `checkout_max_price` checks run when the customer **arrives at the checkout page** — not while they build the cart, and not when they submit the order.

The cart itself does not enforce them. The customer can fill a cart that violates the limit, and the **Proceed to checkout** button stays active and works. What happens next is the part that surprises merchants: instead of the checkout form, the page shows **only the error message** — the entire step sequence is replaced by it, so there is no form to fill in and nothing to submit.

- Below `checkout_min_price` → *"…allowed checkout"* (`sf.checkout.err.checkout_min_price_%1$s_allowed_checkout`), with the minimum formatted in the store currency.
- Above `checkout_max_price` → *"…allowed in cart"* (`sf.store.err.max_price_%1$s_allowed_in_cart`).

The customer's way out is to go back to the cart and change the quantities. A merchant reporting *"customers reach checkout and see nothing but a message"* is describing this working as designed — the fix is to lower the minimum, not to chase a broken checkout.

### `cart_max_products` and `cart_max_quantity` cap different things, both at add-to-cart

Neither is a per-customer cap, and neither waits for submit — both are enforced the moment an item is added or its quantity changed:

| Setting | What it caps |
|---|---|
| `cart_max_products` | the quantity of a **single variant** on one cart line |
| `cart_max_quantity` | the **total quantity across the whole cart** |

Exceeding either is refused at that moment with *"no more than N allowed in cart"* (`sf.store.err.variant_no_more_than_%1$s_allowed_in_cart`), so a cart that breaks a cap cannot be built in the first place. Blank = 0 = no cap.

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
