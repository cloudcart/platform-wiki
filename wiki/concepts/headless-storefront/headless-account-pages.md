---
type: concept
nav_path: "Concept → Headless storefronts → Account pages: buy again, member pages"
aliases: ["Buy again Nitrogen", "Reorder headless", "cartAddFromOrder", "Order.reorderable", "Customer.privatePage", "Customer.memberPages", "PrivatePage", "MemberPage", "Membership pages Nitrogen", "Private pages headless", "Поръчай отново Nitrogen", "Повтори поръчката API", "Частни страници Nitrogen", "Членски страници"]
tags: [nitrogen, headless, storefront-api, customer, orders, membership, cart, concepts]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 2
---

# Headless — account pages: buy again and member pages

> Part of [[headless-storefront]]. Gift cards and the wallet are on [[headless-wallet-gift-cards]]; sign-in and e-mail confirmation on [[headless-sign-in-methods]].

## Definition

Two parts of the customer's "My account" that a Nitrogen storefront can build through `/api/sf`, as the classic storefront's account pages offer them:

- **Buy again** — put a past order's products into a cart (`cartAddFromOrder`, `Order.reorderable`).
- **Member pages** — the private pages of the Membership app that a customer was given by buying a product (`Customer.memberPages`, `Customer.privatePage`).

Both reached the platform on 27 November 2026.

## Scope

Covered:

- What Buy again adds, what it refuses, and how the order is named.
- The member pages list and opening one page.

Not covered:

- Opening an order from the store's e-mail link (`orderByHash`) — see [[headless-email-link-pages]].
- The order list itself (`Customer.orders`) — see [[headless-catalogue-reads]].
- The cart's own rules for each added line — see [[headless-cart-rules]].
- Selling memberships and their expiry — see [[apps-membership]].

## Contrasts

- **Buy again on Nitrogen vs on the classic storefront** — both put every order line that has a variant back into the cart, adding the order's quantity to a product already there. Through the API a bundle comes back as a bundle. The classic re-order adds the lines one by one, and skips a bundle's own line, which has no variant ([[customer-orders]]).
- **`Customer.privatePage` vs `page`** — `page` never serves a page the Membership app made private. `privatePage` serves it to the signed-in customer who may read it, and gives the store's message to one who may not.

## Where it applies

### Buy again

`Order.reorderable` says beforehand whether Buy again can put the order's products into a cart. It is false for an order of a wallet top-up or a gift card, and for an order with no line whose variant still exists. The merchant's own account page hides the button then.

`cartAddFromOrder` names the order in one of two ways:

- `orderHash` (with `kind`): the order's link hash, the last segment of `Order.statusUrl`, as the store's e-mails send it. Anyone holding the link may use it.
- `orderId`: an order of the signed-in buyer (`@inContext(buyer:)`), never someone else's.

With no `cartId` a new cart is made. Each line goes through the cart's own rules, as `cartLinesAdd` does. A product the store no longer sells, or has too little of, is reported in `userErrors` with the line's path, and the other lines are still added. A bundle is added through the bundle rules (`cartBundleAdd`). An order not found, or an order of a top-up or a gift card, is `INVALID`, and the cart is answered as it is.

Lines added this way count toward the cart's line cap ([[headless-cart-rules]]).

### Member pages

The Membership app ([[apps-membership]]) gives a customer access to a private page by buying a product, for a time or without end.

`Customer.memberPages` lists the pages the customer was given, as the store's "My account → Pages" does, oldest first and expired ones included. Each entry has:

- the page's `handle` and `title`;
- the product whose purchase gave access (`productTitle`, `productHandle`), null when the store no longer has it;
- `expiresOn`, the day access ends in the store's time zone (null when it does not end), and `expired`.

A product of a partly returned order no longer gives its page, unless another paid order still holds it. Page-builder pages are left out. The list is empty while the store does not run the Membership app.

`Customer.privatePage(handle)` opens one page as the store's `/private-page/{handle}` shows it to this customer:

- `hasAccess`: true while the customer holds a membership for it that has not expired.
- `page`: the page, only with access.
- `message`: the store's message for a customer without access, in the buyer's language.

A read is recorded as the store records it. The answer is null when the store does not run the app, or when the page is not private, is inactive or is a page-builder page.

## Related

- [[headless-storefront]] — hub.
- [[headless-cart-rules]] — the cart's rules for each line.
- [[headless-email-link-pages]] — the order's e-mail link and `orderByHash`.
- [[headless-catalogue-reads]] — `Customer.orders` and pages left out.
- [[customer-orders]] — the classic storefront's orders and re-order.
- [[apps-membership]] — the Membership app.
- [[page]] — CMS pages on the classic storefront.
- [[wallet-gift-instrument-checkout]] — top-up and gift card orders.

## Open Questions

_None._
