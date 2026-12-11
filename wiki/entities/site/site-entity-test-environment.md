---
type: entity
nav_path: "Entity → Site → Test environment and Go live"
aliases: ["Test environment", "Sandbox", "Sandbox store", "Test store", "Go live", "Start selling", "Тестова среда", "Магазинът е в тестова среда"]
tags: [multistore, lifecycle, entity, core, sandbox, go-live]
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---

> Part of [[site]]. See the hub for the other aspects (identity & config, tenancy & resolution, lifecycle, relationships, maintenance & data).

# Site — Test environment and Go live

## Identity

Every store created through sign-up starts in the **test environment** (sandbox). The store works in full — admin, storefront, apps, couriers, payments — but it takes orders only from the store owner's own e-mail. **Go live** ends the test environment once, for good, and clears the test orders and customers. This page covers what the test environment restricts, what it does not, and what Go live deletes and keeps. The wider phases of a store (sign-up, paid, expired, closure) are on [[site-entity-lifecycle]].

## Aliases

- **Test environment** / **Sandbox** / **Test store** — the state before Go live.
- **Go live** — the [[dashboard]] step that takes the store out of the test environment.
- Bulgarian: **Тестова среда**.

## Key Attributes

### Who can place an order

In the test environment an order is accepted only when its e-mail is the **store owner's** e-mail:

- **Compared e-mail:** the login e-mail of the owner administrator (not the store's contact e-mail, not a moderator's). The comparison is exact, letter case included.
- **Checked e-mail:** the e-mail submitted with the order form, or else the e-mail of the customer on the cart: a logged-in customer's account e-mail, or the e-mail a guest typed.
- **Where it applies:** the final checkout step (any payment method, cash on delivery and bank transfer included), the Fast Order app's order form, and the Storefront API's order calls — `cartSubmitForCompletion` and `fastOrderSubmit` — so a Nitrogen or other headless storefront is held to the same rule ([[headless-checkout-submit]]). A checkout opened through the cart's `checkoutUrl` is the store's own checkout and checks the same way. The Storefront API reports the store's state as `testStore` in its checkout settings.
- **The message** any other e-mail gets, on the e-mail field: *"Този магазин е в тестова среда. Поръчки се приемат само от акаунти с имейла на собственика на магазина."*
- **Orders created in the admin** are not checked.

### What the test environment does not change

- **The storefront is public.** Visitors can open and browse every page; only placing an order is limited. To keep the store out of public view while building it, the merchant uses maintenance mode ([[settings-general-maintenance]]) or the [[apps-private-store]] app.
- **Orders behave as real orders.** An order the owner places runs the normal pipeline: stock is taken, webhooks subscribed in [[settings-hooks]] are sent, and a courier waybill issued for it is a real booking with the courier.
- **Customer e-mails** follow the plan's `test_mail` switch, not the test environment ([[order-pipeline-known-edge-cases]]).

### How long a store can stay in the test environment

On the free Start Up plan the test environment is one of the inactivity conditions: it is counted from the day the store was created ([[plans-free-expiry]]). Nothing but Go live stops that count; there is no switch that turns the test environment off.

## Lifecycle — Go live

**Go live** ([[dashboard]] → **Go live** step) is allowed **once**, only from a **paid plan**, and cannot be undone. It switches the test environment off and deletes the test data:

- all orders with their payments, history, status history, fulfilments and waybill records, returns and carts;
- all customers with their addresses, saved cards, wallet balances and social logins;
- the records apps keep for those orders and customers: gift cards issued by orders, Subscriptions app contracts, Loyalty Program points, myDATA documents, Bulk print history, MPL posting lists;
- the analytics data.

Kept: products and their stock levels as they stand (stock taken by test orders is **not** returned), categories, content, settings, discounts, marketing subscribers, app settings, and files the apps generated before Go live, such as the [[apps-n18-audit]] monthly files. The plan's next billing date moves forward by the days since the plan subscription started, up to 30.

## Where it appears

- [[dashboard]] — the Go live step.
- [[headless-checkout-submit]] — Storefront API order calls under the same e-mail rule.
- [[apps-fast-order]] — the Fast Order form under the same rule.
- [[plans-free-expiry]] — the test-environment condition on the free plan.

## Related

- [[site]] — hub.
- [[site-entity-lifecycle]] — the phases around Go live.
- [[settings-general-maintenance]] / [[apps-private-store]] — keeping the storefront out of public view.
- [[order-pipeline-known-edge-cases]] — the `test_mail` switch.

## Open Questions

None.
