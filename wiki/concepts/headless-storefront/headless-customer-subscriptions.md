---
type: concept
nav_path: "Concept → Headless storefronts → Customer subscriptions"
aliases: ["Customer subscriptions API", "Headless subscriptions", "Nitrogen subscriptions page", "customerSubscriptionLinesUpdate", "subscriptionEligibleProducts", "productsEditableUntil", "allowedActions", "CHANGE_PRODUCTS", "customerSubscriptionReschedule", "customerSubscriptionSkip", "Абонаменти в headless магазин"]
tags: [nitrogen, headless, storefront-api, subscriptions, customer, concepts]
plan_gates: ["subscriptions"]
created: 2026-12-11
updated: 2026-12-11
source_count: 2
---

> Part of [[headless-storefront]]. See the hub for the other aspects (Storefront API, customer accounts, cart, checkout and the rest).

# Headless — customer subscriptions in the Storefront API

## Definition

A signed-in customer's subscriptions from the [[apps-subscriptions]] app are read and changed through the [[headless-storefront-api]], so a Nitrogen storefront can offer the same **My subscriptions** pages as the store's own account area. Every operation takes the customer access token from the e-mail-code sign-in ([[headless-customer-accounts]]) and works only on that customer's own subscriptions. The reads come under the `read_customers` scope; skipping, moving, pausing, resuming and cancelling under `write_customers` ([[headless-storefront-api-scopes]]). The merchant's settings and the subscription's status decide what is offered, exactly as on the classic account pages ([[apps-subscriptions-customer-controls]]).

## Scope

Covered:

- Reading the customer's subscriptions and one subscription.
- What `allowedActions` offers, and the mutations behind each action.
- Changing a subscription's products: `productsEditableUntil`, `subscriptionEligibleProducts`, `customerSubscriptionLinesUpdate`.

Not covered:

- Buying a subscription at the cart and checkout.
- The merchant's settings and the rules behind each action — see [[apps-subscriptions-customer-controls]] and [[apps-subscriptions-change-products]].

## Contrasts

- **`reference` vs row id** — a subscription is addressed by its `reference`, the code in the customer's own e-mails; every `id` argument takes the reference or the subscription's id.
- **Offered vs locked** — a missing `CHANGE_PRODUCTS` with a `productsEditableUntil` in the past means the products are locked for the next delivery; a null `productsEditableUntil` with no `CHANGE_PRODUCTS` means the change is not offered at all.

## Where it applies

### Reading

On the `customer` query:

- `subscriptions(first, after, last, before)` — newest first. An empty list, not an error, when the store does not run the app, so a storefront can ask without checking first.
- `subscription(id)` — one of theirs, or null.

A `CustomerSubscription` carries `reference`, `status` (`ACTIVE`, `PAUSED`, `PAST_DUE`, `CANCELLED`, `EXPIRED`), `planName`, `planLabel` (the delivery rhythm as agreed at signup, in the customer's language), `cycleIndex`, `minCycles`, `maxCycles`, `nextBillingDate`, `nextDeliveryDate`, `recurringTotal`, `lines`, `allowedActions`, `productsEditableUntil`, `orderNumber`, `address`, `payment` (provider, card brand, last four digits), `schedule` (each delivery with its status: `SCHEDULED`, `SKIPPED`, `BILLED`, `DELIVERED`, `FAILED`), `history` (event type, who did it — `CUSTOMER`, `MERCHANT` or `SYSTEM` — and when), `pausedAt`, `cancelledAt` and `createdAt`.

### What the customer may do: `allowedActions`

The list holds only the actions that would succeed now, after the merchant's switches and the subscription's status. A storefront shows those buttons and no others.

| Action | Offered when | Mutation |
|---|---|---|
| `SKIP` | active or past due, **Skip a delivery** on | `customerSubscriptionSkip` |
| `RESCHEDULE` | active or past due, **Move the next delivery to another date** on | `customerSubscriptionReschedule(date)` — after today, within two years; the deliveries after it follow from the new date |
| `PAUSE` | active or past due, **Pause the subscription** on | `customerSubscriptionPause` |
| `RESUME` | paused, whatever the switches say | `customerSubscriptionResume` — the schedule moves on to the next date not yet passed |
| `CANCEL` | not cancelled or ended, **Cancel the subscription** on | `customerSubscriptionCancel(reason)` — the reason reaches the merchant |
| `CHANGE_PRODUCTS` | active or paused, not prepaid, outside the lock, **Change the products in the subscription** on | `customerSubscriptionLinesUpdate(lines)` |

Each mutation takes `customerAccessToken` and `id` and answers with the subscription as it now stands, or a `customerUserErrors` entry: `TOKEN_INVALID` (*"Sign in to manage your subscriptions."*), `NOT_FOUND` (*"This subscription was not found."*) or `INVALID` with the platform's own refusal message, the same text the account page shows.

### Changing the products

1. **When.** `productsEditableUntil` is the moment the merchant's lock starts before the next delivery (**Lock product changes this many hours before a delivery**, 48 hours by default). It is null for a paused subscription, which never locks, and when the change is not offered at all.
2. **What may be added.** `customer.subscriptionEligibleProducts(id, query, first)` lists up to 20 products the subscription's plan is offered on, published and in stock, each with `productId`, `title`, `imageUrl` and its `variants` (`id`, `title` such as "Red / XL", `price`). The price is the option's own; the plan's discount is applied when the delivery is charged. The list is empty when `CHANGE_PRODUCTS` is not offered.
3. **Saving.** `customerSubscriptionLinesUpdate(customerAccessToken, id, lines)` takes the **whole** new list of `{ variantId, quantity }`: a line left out is removed, and quantity 0 removes. A line's `variantId` comes from `CustomerSubscriptionLine.variantId` or from an eligible variant's `id`. Up to 99 of one product and up to 30 products; at least one.

The change applies from the next delivery, the next charge follows the new products with the plan's discount, and the customer gets the changed-products e-mail when the merchant has it on. The full rules and refusal messages are on [[apps-subscriptions-change-products]].

## Related

- [[headless-storefront]] — hub.
- [[headless-storefront-api]] — the `/api/sf` endpoint and its tokens.
- [[headless-customer-accounts]] — the sign-in that yields the customer access token.
- [[apps-subscriptions]] — the Subscriptions app.
- [[apps-subscriptions-customer-controls]] — the merchant's switches behind `allowedActions`.
- [[apps-subscriptions-change-products]] — the rules for changing a subscription's products.

## Open Questions

_None._
