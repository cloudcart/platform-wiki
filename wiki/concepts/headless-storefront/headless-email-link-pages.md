---
type: concept
nav_path: "Concept → Headless storefronts → E-mail link pages"
aliases: ["E-mail link pages", "Pages behind the store's e-mail links", "Order link on a headless storefront", "orderByHash", "Order.statusUrl", "Order.invoice", "Order.proforma", "subscriberSubscriptions", "subscriberSubscriptionsUpdate", "subscriberEmailVerify", "cartRestoreAbandoned", "cartRestoreForSubscriber", "cartAddFromLink", "parcelTracking", "productReviewInvitation", "productReviewCreateFromInvitation", "productFileLink", "campaignLinkOpen", "CartAttributionInput.campaignLink", "Campaign buy link", "cc_campaign on Nitrogen", "Линкове от имейли в Nitrogen", "Отписване в Nitrogen", "Проследяване на пратка в Nitrogen"]
tags: [nitrogen, headless, storefront-api, email-links, campaigns, orders, concepts]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 4
---

> Part of [[headless-storefront]]. Which paths the platform keeps on a routed domain is on [[headless-legacy-vs-nitrogen]].

# Headless — pages behind the store's e-mail links

## Definition

The store's e-mails, texts, Viber messages and web pushes link to pages that open **without a sign-in**: an order's page, the unsubscribe page, a parcel's tracking, a review invitation, a cart brought back. The hash, code or waybill in the link is the only key. These links point at the store's domain.

On a Nitrogen storefront each such page is answered either by the platform, which keeps the path on a routed domain, or by the storefront, which builds the page from a Storefront API operation made for it. Since late November 2026 the API has an operation for each of them, and the starter ([[headless-starter]]) has a route for each page in the table below but the invoice links.

## Scope

Covered:

- Each e-mail link: its path, who answers it on a routed domain, and the operation behind it.
- The signed links to an order's invoice and to product files.
- Campaign links: counting the click, crediting the order, and the buy link.

Not covered:

- Gift card and wallet links — see [[headless-wallet-gift-cards]].
- Signing in from a confirmation or password link — see [[headless-sign-in-methods]].

## Contrasts

- **Routed domain vs `{slug}.cloudcart.dev`** — on a routed domain the platform answers the paths it keeps, with its own page in the store's theme. On the `cloudcart.dev` address nothing but `/api/sf` is kept, so the storefront's routes answer every path; the e-mails still link to the store's domain.
- **A hash link vs a signed-in account page** — `/account/order/i/{hash}` shows one order to whoever holds the link. `/account/orders` is the signed-in customer's list and is the storefront's own page.

## Where it applies

### The links and who answers them

| Link | Path | On a routed domain | Operation |
|---|---|---|---|
| An order's page | `/account/order/i/{hash}`, older `/account/order/{hash}` | Platform | `orderByHash(hash, kind)` |
| An invoice | `/account/invoice/i/…`, `/account/invoice/download/i/…` | Platform | `Order.invoice` |
| Unsubscribe and channels | `/subscribers/subscriptions/{hash}` | Platform | `subscriberSubscriptions`, `subscriberSubscriptionsUpdate` |
| A subscriber's e-mail confirmation | `/subscribers/verify/{hash}` | Platform | `subscriberEmailVerify` |
| A campaign's cart or checkout link | `/subscribers/cart/{hash}` | Platform | `cartRestoreForSubscriber` |
| An abandoned cart | `/restore-abandoned/{code}/{source}/{discountCode}` | Platform | `cartRestoreAbandoned` |
| A product file | `/download/product/public/…`, `/download/product/private/…` | Platform | `productFileLink` |
| A shared cart | `/cart/{key}` | Storefront | `cartAddFromLink` |
| A parcel's tracking | `/tracking/{waybill}` | Storefront | `parcelTracking(waybill)` |
| A review invitation | `/product_preview/create/s/{hash}` | Storefront | `productReviewInvitation`, `productReviewCreateFromInvitation` |
| A campaign's buy link | `/cart/add/{variant}/{quantity}` | Storefront | Its own add to cart |

None of these operations needs a customer token. They fall under the `read_orders`, `write_marketing`, `write_checkouts` and review scopes, all in the public defaults ([[headless-storefront-api-scopes]]).

### Orders and their documents

- `orderByHash` opens the order in any status, as the platform's own page does. A hash that does not match, one of the other link shape, or an order since deleted answers null, with no reason given.
- `Order.statusUrl` is the order's own link (`/account/order/i/{hash}`), for an order read any other way.
- `Order.invoice` answers while the store issues invoices and the order has one. `Order.proforma` answers for an order paid by bank transfer and not yet invoiced; the invoice replaces it. Each gives a number and two links, to view and to download the PDF, which expire 15 minutes after the order was read.

### Subscribers

- `subscriberSubscriptions` lists the subscriber's channels. `subscriberSubscriptionsUpdate` keeps the channels sent and unsubscribes every other; an empty list unsubscribes all. The merchant sees the change in the subscriber's history ([[marketing-subscribers]]).
- `subscriberEmailVerify` confirms the e-mail, as the platform's link does for a store that asks new subscribers to confirm.

### Carts brought back

- `cartRestoreAbandoned` adds the abandoned cart's lines to the buyer's cart and applies the link's discount code. For the same signed-in customer it brings back the discount, delivery and billing address too. The link's source is kept for the merchant's statistics ([[orders-abandoned]]).
- `cartRestoreForSubscriber` merges the subscriber's latest cart in, when the store's cart merging is on, and says whether the link asked for the checkout.
- `cartAddFromLink` copies a shared cart's lines: a product already in the cart takes the linked cart's quantity. The linked cart is not changed.

Each makes a new cart when the buyer has none. A code, hash or key that matches nothing is `INVALID`, and the cart is answered as it is.

### Tracking, reviews and files

- `parcelTracking` answers once the order is fulfilled: the order's number, the courier and the courier's events, nothing else of the order. A courier that does not answer gives no events.
- `productReviewInvitation` lists the subscriber's bought and not yet reviewed lines, in the order statuses the Product Reviews app takes reviews for ([[apps-product-review]]). `productReviewCreateFromInvitation` writes the review of one, published at once or after approval as the merchant set. A reviewed line leaves the invitation.
- `productFileLink` follows the platform's rules: an active product's public file; a private file once ordered, or by the hash of an order that holds the product. Its links expire 15 minutes after the query ([[products-digital]]).

### Campaign links

Links in campaign messages carry `cc_campaign` and `cc_subscriber`. On a headless storefront:

- `campaignLinkOpen(campaign, subscriber)` counts the click for the campaign and its message, as the platform's storefront counts it, and moves a campaign waiting for a click on. It always answers `true`.
- `CartAttributionInput.campaignLink` passes the `cc_campaign` value to the cart, so an order placed within seven days counts for the campaign. The platform's storefront keeps the same campaign for its seven-day session ([[campaigns-stats-full-attribution-mechanic]]).

Nitrogen 2.4.6 and later does both itself: it reports the opened link, takes the two values out of the address, and keeps the campaign for seven days in the browser.

A campaign's buy link (`/cart/add/{variant}/{quantity}`) opened as a page reaches the storefront on a routed domain since 30.11.2026, so the storefront needs a route for it; the starter has one. The classic storefront's own add-to-cart calls under `/cart/add` stay with the platform.

## Related

- [[headless-storefront]] — hub.
- [[headless-legacy-vs-nitrogen]] — the paths the platform keeps on a routed domain.
- [[headless-storefront-api]] — the signed file links under `/api/sf`.
- [[headless-storefront-api-scopes]] — the scopes these operations need.
- [[headless-starter]] — the starter and its routes.
- [[customer-orders]] — the classic storefront's order pages.
- [[storefront-notifications]] — the classic subscriber pages.
- [[restore-abandoned]] — the classic abandoned-cart link.
- [[campaigns-stats-full-attribution-mechanic]] — how a campaign gets credit for an order.

## Open Questions

_None._
