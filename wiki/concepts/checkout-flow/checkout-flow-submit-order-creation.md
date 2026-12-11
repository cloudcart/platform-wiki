---
type: concept
nav_path: "Concept → Checkout flow → Submit → Order creation"
aliases: ["Place order pipeline", "Cart to order snapshot", "Order creation steps", "PreOrderCreated", "OrderCreated", "guest_to_customer", "Currency lock", "Locale lock", "Unit system lock", "Source attribution"]
tags: [orders, checkout, submit, order-creation, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[checkout-flow]]. See the hub for the other aspects (cart entity, abandoned detection, guest vs registered, lifecycle overview, discounts & rules, events & webhooks).

# Checkout flow — Submit → Order creation

## Definition

This aspect documents what runs when the customer clicks **Place order** on the storefront checkout page — the moment a Cart row is snapshotted into an Order row and the customer hands off to the payment provider. The pipeline is deterministic: final validation → discount/rule re-evaluation → Order row + child rows persisted (initial `status = pending`, `status_fulfillment = not_fulfilled`) → optional guest-to-customer promotion → payment record + redirect → conditional stock decrement → `OrderCreated` event fans out.

## Scope

Covered: the 8-step submit pipeline, the guest-to-customer conversion before the order is saved, the store values stamped on the order, attribution capture, and the confirmation page with its email.

Not covered here:

- The guest-vs-registered behaviour matrix — see [[checkout-flow-guest-vs-registered]].
- The `OrderCreated` event's fan-out (queues, webhooks, emails) — see [[checkout-flow-events-and-webhooks]].
- The post-creation order lifecycle (pending → paid → completed) — see [[checkout-flow-order-lifecycle-overview]] + [[order-status-workflow]].
- Discount + Cart Rule mechanics during submit — see [[checkout-flow-discounts-and-rules]].

## Contrasts

- **Submit pipeline vs draft-order creation** — when the merchant creates an order from [[orders-add]], no Cart exists, the order is `is_draft = 1` until **Create order** is clicked, and stock is NOT decremented during draft. The `OrderCreated` event fires only at draft-to-live conversion — see [[checkout-flow-events-and-webhooks]] for the gating.
- **Storefront submit vs return page** — submit creates the order in `pending` and sends the shopper to the provider, or straight on for an offline method; the **return** page `/checkout/return/{status}/{payment_hash}` is a separate request that shows the confirmation ([[checkout-return]]). Reloading it charges nothing and sends no second email.

## Where it applies

### The submit pipeline (verbatim from backend)

When the customer hits **Place order** on the checkout page:

1. **Final validation** runs — required fields filled, cart amount ≥ `cart.min_amount` and ≤ `cart.max_amount`, per-product quantity ≤ `cart.max_quantity_per_product`, total quantity ≤ `cart.max_quantity_total`.
2. **Discount re-evaluation** — all matching discounts ([[discount]]) re-attach to the cart against the final state. See [[checkout-flow-discounts-and-rules]].
3. **Cart Rules re-evaluation** — Cart Rules ([[cart-rule]]) fire AFTER discounts on the post-discount cart total. See [[checkout-flow-discounts-and-rules]].
4. **Order row is created** — the Cart's lines are snapshotted into Order + Order Products + Order Discounts + Order Addresses + Order Payment rows. The order's initial `status` is `pending` and `status_fulfillment` is `not_fulfilled`. The `currency` and `locale` are locked at this moment and never change afterward (so historical invoices stay correct even if the store later switches currency or language).
5. **Customer linkage** — `customer_id` is the logged-in customer, or for a guest the **Guests**-group Customer record found or created by email. The email lookup ignores letter case, so the request handler.bg` and `ivan@x.bg` are one profile, and one email belongs to one customer record. With **Convert guests into members** ON, that guest record becomes a registered account and a generated password is emailed. See [[checkout-flow-guest-vs-registered]].
6. **Payment record** — a payment row is attached to the order, initially in `initiated` status. The customer is redirected to the payment provider, or, for an offline method (cash on delivery, bank transfer), straight to the return page.
7. **Stock decrement** — whether stock decrements at order creation or only on payment confirmation depends on the **Reduce items on Paid order** setting (`order_status_for_quantity_decrease`) on [[settings-cart]]: when set to `paid`, only `paid` / `authorized` / `completed` orders decrement; when set to `pending`, `pending` orders also decrement immediately. See [[inventory-decrement-timing]] for the full matrix.
8. **`OrderCreated` event fires** — the event bus fans out to: the merchant's new-order notification, the per-order analytics job (`analytics2` queue, 60s delay), the merchant's `order.created` webhooks ([[settings-hooks]]), and any app-specific listeners. See [[checkout-flow-events-and-webhooks]] + [[notification-delivery]].

### Pre-order event runs guest-to-customer conversion

When the `guest_to_customer` setting is ON, the store does not take guest-only orders, and the cart belongs to a customer, the pre-order step converts that guest record into a registered account (generated password emailed) **before** the order row is saved, so the order is born linked to the account.

### Order creation snapshots `unit_system` from store, not cart

Three fields are snapshotted onto the new order at create time from the **store settings** rather than the cart:

| Field | Source | Notes |
|---|---|---|
| `currency` | `site('currency')` | Immutable, except for the one-way BGN → EUR conversion on [[orders-details]] (blocked once the order is invoiced). |
| `locale` | `site('language')` | Immutable. |
| `unit_system` | `site('unit_system')` | `metric` or `imperial`. Immutable — guarantees weight-based shipping stays correct after a store-level unit-system change. |

They are stamped at create time only when the order does not already carry them.

### Source / attribution capture

The new order captures:

- `cart_id` — the originating cart row.
- `campaign_id` / `campaign_action_id` — the marketing campaign + action that drove the order, if attribution data was set in the visitor's session (cookie / UTM).
- `subscriber_id` — the newsletter subscriber row, if the customer was on a subscribed list.
- `customer_ip` + `customer_geoip` — for fraud investigation + banned-IP matching ([[settings-banned-ip]]).

These fields feed the source-of-sales analytics dashboards ([[analytics-orders-by-social-source]] / [[analytics-sales-by-traffic-source]]).

### Confirmation page and order email

Every storefront order ends on `/checkout/return/{status}/{payment_hash}`: an offline order goes there straight after **Place order**, a card or bank-redirect order when the provider sends the shopper back. That page sends the customer's "order received" email, plus the "paid" email (and the download link for digital products) when the payment is already authorized or completed, or the "payment failed" email for an online payment that did not go through. It sends them once per order: the order's `email_sent` flag is set, so a reload sends nothing. The placement itself sends no customer email, only the merchant's new-order notification. An order paid server-side through the Storefront API, without the return page, sends the same emails when the payment finishes. See [[checkout-return-emails-tracking]].

A registered customer also sees the order in their account area (as does a guest converted in step 5).

## Related

- [[checkout-flow]] — hub.
- [[checkout-flow-cart-entity]] — the cart row this pipeline reads from.
- [[checkout-flow-guest-vs-registered]] — what differs at step 5.
- [[checkout-flow-discounts-and-rules]] — what runs at steps 2-3.
- [[checkout-flow-order-lifecycle-overview]] — what happens to the order AFTER `pending`.
- [[checkout-flow-events-and-webhooks]] — what fans out at step 8.
- [[inventory-decrement-timing]] — full decrement matrix for step 7.
- [[order-processing-pipeline]] — the post-submit pipeline this hands off to.
- [[settings-cart]] — `cart.min_amount` / `cart.max_amount` / `cart.max_quantity_*` / `order_status_for_quantity_decrease` / `guest_to_customer` settings.
- [[settings-banned-ip]] — IP filter that runs against `customer_ip`.
- [[orders-details]] — the merchant's per-order view after submit.
- [[orders-add]] — admin-side draft-order alternative entry.

## Open Questions

None.
