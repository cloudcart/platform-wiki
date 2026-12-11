---
type: entity
nav_path: "Entity → Cart → Merge, bots & step reset"
aliases: ["Cart merge on login", "merge_cart", "Cart merged message", "Bot cart sentinel", "Crawler cart key", "Cart step reset", "Bounced to shipping step", "Сливане на количка при вход", "Cart empty after login", "Add to cart refused after login"]
tags: [entity, orders, cart, checkout, login, bots]
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[cart]]. See the hub for the other aspects (data model, lifecycle, stock & pricing, recovery).

# Cart — Merge, bots & step reset

## Identity

This page covers three operational behaviours of the Cart entity that produce visible (sometimes confusing) merchant-facing symptoms: **merge-cart-on-login** (what happens to a guest cart when the customer signs in), the **bot / crawler sentinel key** (why crawler traffic doesn't pollute the abandoned-cart list), and the **checkout `step` reset** (why a customer who edits the cart mid-checkout gets bounced back to the shipping step). All three are platform behaviours the merchant does not directly trigger but may need explained from a support ticket.

## Aliases

- **Merge cart on login** (`merge_cart` setting) — combining a guest cart into the logged-in customer's saved cart.
- **"You have an incomplete order in your account, the products from it have been added to the current one."** — the storefront message shown after a login-merge.
- **Bot sentinel key** — the hard-coded cart `key` assigned to bot / crawler requests.
- **Step reset** — `step` reverting to `authorize` on cart-modifying operations.

## Key Attributes

### Merge cart on login (sums quantities for the same variant)

When a logged-out customer with an anonymous cart logs in (or registers), the platform merges the customer's saved cart from an earlier visit into the cart of the current browser session. The lines of the saved cart are added to the session cart; same-variant duplicates are merged by **summing quantities** — NOT replaced. The session cart is kept and attached to the account; the saved cart record is deleted. The message *"You have an incomplete order in your account, the products from it have been added to the current one. Review the ordered products before finalizing the order."* shows on the next page render when the saved cart had lines.

**Discount codes after a merge:** when the saved cart held discount codes, those are the ones kept; the session cart's own codes survive only when the saved cart had none. One cart's codes are kept, not both.

Merge behaviour is governed by the `merge_cart` setting on [[settings-cart]] (default ON). With it OFF, the session cart simply stays in use and is attached to the account; the earlier saved cart is not combined into it.

**Wallet top-up and gift-card carts never merge.** A customer's unpaid [[virtual-wallet|wallet top-up]] or [[apps-gift-card|gift card]] cart is a separate cart ([[wallet-gift-instrument-checkout]]); the login merge takes only normal carts and never makes such a cart the customer's main cart. Until 2026-11-09 it could: after signing in, the customer's cart looked empty and every add to cart was refused with *"This product is purchased on its own…"* / *„Този продукт се купува самостоятелно…"*. A browser session still pointing at such a cart now falls back to the customer's normal cart by itself.

### Bot / crawler carts get a sentinel key

When the cart is loaded from a request the platform identifies as a bot / crawler, the cart's `key` is set to a hard-coded sentinel string (`the_client_is_a_bot_and_does_not_have_permission_to_access_this_page_please_contact_site_support`) instead of a random token. This prevents bot crawlers from accumulating real cart rows that would otherwise spam the abandoned-cart list. The sentinel cart never matches the abandoned filter; crawler-induced cart traffic does not appear anywhere in the admin UI.

### Checkout step resets on cart-modifying operations

The cart tracks the last checkout `step` the customer reached (`authorize`, `shippingAddress`, `billingAddress` — see [[cart-entity-model]]). Any change of the cart's items (add, quantity change, remove, bulk update) and applying or removing a discount code set `step` back to `shippingAddress`: the address is kept, the chosen shipping method is cleared. Saving a new address clears the chosen method too. `step` returns to `authorize`, clearing the address as well, when a shippable cart reaches the shipping or payment submit without an address ([[checkout-flow-storefront-backend-bridge]]).

The visible symptom for merchants is: a customer who edited the cart mid-checkout is taken back to the shipping-method choice instead of resuming at payment, because a cart edit can change the shipping price.

## Where it appears

- [[settings-cart]] — the `merge_cart` toggle (default ON).
- [[checkout-flow]] — where the `step` reset bounces the customer; where the merge message renders.
- [[storefront-cart]] — the cart drawer / page affected by a login-merge.
- [[orders-abandoned]] — the list that the bot sentinel keeps clean.
- [[customer]] — the logged-in customer whose saved cart receives the merge.

## Related

- [[cart]] — hub.
- [[customer]] — the account a guest cart merges into on login.
- [[settings-cart]] — the `merge_cart` setting.
- [[checkout-flow]] — the step machine that resets on cart edits.
- [[cart-vs-order-lifecycle]] — the cart-state context for these operations.

## Open Questions

None.
