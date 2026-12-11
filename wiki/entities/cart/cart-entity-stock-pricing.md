---
type: entity
nav_path: "Entity → Cart → Stock & pricing"
aliases: ["Cart stock", "Cart never reserves stock", "Cart currency", "Cart discounts re-evaluate", "Cart payment selection", "Cart caps", "Minimum order amount", "Maximum order amount", "Наличност в количка", "Лимити на количка"]
tags: [entity, orders, cart, checkout, inventory, pricing, discounts]
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[cart]]. See the hub for the other aspects (data model, lifecycle, recovery, merge).

# Cart — Stock & pricing behaviour

## Identity

This page covers how a Cart behaves around **stock, currency, discounts, payment, and content caps** — the live, recompute-on-read rules that distinguish a mutable cart from the frozen [[order|Order]] it becomes. The defining principle: nothing on a cart is committed. Stock is not reserved, money is not moved, currency tracks the storefront, and discounts re-attach or drop off on every read — until the Place-order click freezes the picture onto an Order.

## Aliases

- **No stock reservation** — a cart never holds inventory.
- **Currency follows storefront** — until submit.
- **Discount re-evaluation** — applied discounts re-checked on every cart read.
- **Cart caps** — minimum / maximum order amount, max products of a kind, max total quantity (from [[settings-cart]]).

## Key Attributes

### Stock is never reserved by a cart

A cart can hold any quantity of any in-stock variant without affecting the product's `quantity`. Stock decrements only when the cart converts to an Order AND the Order reaches the decrement-trigger status (per [[settings-cart]] `order_status_for_quantity_decrease` — `pending` decrements immediately at order placement, `paid` decrements only on cleared payment). This means two customers can have the same last unit in their carts; the first to submit wins, the second sees an out-of-stock error at checkout. The full decrement-timing matrix lives on [[inventory-decrement-timing]].

### Currency and locale move with the storefront until submit

A cart's currency mirrors the storefront's current currency — if the customer switches currency mid-cart, the cart's currency follows. The same applies to language (locale). At order submit, the cart's current currency + locale are **frozen** onto the resulting Order and stay there for the lifetime of the Order. Existing orders are never re-priced if the store later changes its default currency.

### Discounts re-evaluate on every cart read

When the customer revisits the cart or moves between checkout steps, the platform re-evaluates every applied discount against the current cart contents:

- Discounts whose window has ended (`date_end` past — see [[discount-entity-fields]]), hit their usage cap, or no longer match conditions (e.g., the customer removed a qualifying product) **drop off**.
- New auto-applying discounts (e.g., a Global percent-off whose `cart_min_price` is now satisfied) **attach**.

The customer's order at submit captures exactly the discounts that are ACTIVE at submit time — not what was displayed during a session 10 minutes earlier.

### Line prices are re-read from the catalogue on every cart read

A cart line stores the variant and quantity, not a price. Each time the cart is read (cart page, drawer, every checkout step), each line's unit price is taken from the variant's **current** catalogue price, plus any paid product options, and the discounts are applied on top. If the merchant changes a product's price after the customer added it, the cart shows the new price on the customer's next cart read, and the order is created at the price current at submit ([[cart-to-order-handoff]]). Wallet top-up and gift-card lines with a custom amount keep the amount the customer entered.

### Cart can hold a payment selection without authorising it

The customer's chosen payment provider sits on the cart as a SELECTION only — no money moves, no auth, no token is created. Authorisation and capture happen during the checkout submit + post-submit redirect dance. A cart in `pending payment` state at the gateway is already a converted Order, not a cart.

### Cart caps from [[settings-cart]] — two enforcement points

- **Max products of a kind** (`cart_max_products`) and **max total quantity** (`cart_max_quantity`) are refused at add-to-cart and at a quantity change, so a cart breaking them cannot be built.
- **Minimum / maximum order amount** (`checkout_min_price` / `checkout_max_price`) are not checked by the cart: **Proceed to checkout** stays active, and the checkout page then shows only the error message instead of the form until the customer changes the cart.

Messages and details: [[settings-cart-limits-enforcement]].

## Where it appears

- [[settings-cart]] — `order_status_for_quantity_decrease` (decrement trigger), the four cart caps, default payment selection.
- [[storefront-cart]] — where the customer sees the live totals, discount lines, and cap-violation errors.
- [[checkout-flow]] — re-evaluates discounts; shows the min/max order amount error on arrival.
- [[inventory-decrement-timing]] — the deterministic decrement matrix the cart's no-reservation rule feeds into.
- [[discount]] — the discount records that attach / drop off on cart read.

## Related

- [[cart]] — hub.
- [[order]] — the frozen snapshot the cart's live values commit to at submit.
- [[discount]] — applied-discount re-evaluation.
- [[payment-provider]] — the selection-without-auth rule.
- [[inventory-tracking]] — the stock model the cart never reserves against.
- [[inventory-decrement-timing]] — when stock actually drops (post-conversion).
- [[cart-vs-order-lifecycle]] — stock decrement timing, discount usage counting, and currency lock at the cart→order boundary.

## Open Questions

- ⏸️ Whether the cart's currency switch mid-session is preserved when the customer abandons + recovers (does the restored cart open in the original currency or the storefront's current currency?).
