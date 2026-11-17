---
type: feature
nav_path: "Orders → Details → Payment → Provider, refund & authorization rules"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Change payment provider", "Payment method missing from dropdown", "Refund opens return modal", "Refund permission", "Authorization auto-cancel", "Capture authorization"]
tags: [orders, order-details, payment, refund, capture, manual-order-payments]
plan_gates: ["authorize_payment"]
created: 2026-11-17
updated: 2026-11-17
source_count: 6
---

> Part of [[orders-details]]. Aspect of [[orders-details-payment]] (the Payment action row).

# Order details — Payment: provider, refund & authorization rules

## Purpose

The rules behind the Payment row's controls: which providers the **Change provider** dropdown offers and when it locks, who can see **Refund** and why it sometimes opens a return modal instead of refunding, what happens to an authorisation hold on a negative status, and the plan gate on capture.

## Where to find it

Main column of `/admin/orders/details/<order_id>`, below the products table — the **Payment** row's **Change provider** dropdown and its action buttons.

## What the merchant can do here

- Switch the provider through **Change provider** while the order's status and contents allow it.
- **Refund** a `completed` payment (with permission), **Capture** / **Cancel authorization** on an `authorized` one. The buttons themselves are listed on [[orders-details-payment]].

## Settings & fields

The selectable providers in **Change provider** are gated by:

- [[settings-payment-providers]] — installed + enabled providers for the store.
- `manual_order_payments` setting on [[settings-cart]] — for orders created in the admin, only providers whose codes are in this list are surfaced.

## Business rules

### Payment provider dropdown — gated by `manual_order_payments`

The provider select omits providers by order type:

- **Storefront-created orders**: all installed providers (except `tbi`). A payment link sent for such an order also keeps every method.
- **Orders created in the admin**: only providers whose codes are in `manual_order_payments` (on [[settings-cart]]), also after the draft is confirmed and on the payment link; if the setting is null, all are listed.

The dropdown is also auto-DISABLED when the order has no products yet, or no shipping configured (for non-digital orders).

### Payment provider dropdown — filtered by digital + shipping type

On top of the gating above, the offered providers are filtered by the order's **contents** and **shipping type** — so the merchant can't always switch to every installed method:

- **Digital-only order** → only **online** payment providers are listed; offline methods (Cash on delivery, bank transfer) are hidden, since a digital order has nothing to collect on delivery.
- **Local-pickup (marketplace) shipping** → **Cash on delivery is hidden**, and the pay-on-pickup provider (`pop`) appears **only** for marketplace shipping (it's hidden for normal courier shipping).

This is why a method that exists on the store can still be missing from a specific order's Change-provider dropdown — the order's digital-ness and shipping type narrow the list.

### Payment provider dropdown — locked after certain statuses

The dropdown is HIDDEN once the order reaches any of `authorized`, `completed`, `paid`, `refunded` — or once fulfillment is done. The provider is then locked.

### Refund permission

**Refund** requires the `orders.refund` permission on the admin's role AND a gateway that supports refund. Without either, the button is hidden even on a `completed` payment. See [[settings-staff]].

### The Refund button does TWO different things

Same red **Refund** label, two behaviours, decided by whether the order is **returnable** (invoiced or ready to be, not already fully returned, not in a negative status):

- **Returnable** → clicking **Refund** opens the **full return modal**, pre-set to the *By card* refund method. The merchant ends up creating a return record — which is what drives the restock and the credit note. See [[orders-details-returns]].
- **Not returnable** → clicking **Refund** fires the direct gateway refund behind a plain confirmation dialog. See [[orders-payment-refund]].

Merchants who expect "one click = money back at the gateway" are surprised by the modal. It is the intended path: refunding an invoiced order without a return would leave the fiscal documents inconsistent.

### Authorization auto-cancel on negative status

When the merchant moves an order to ANY negative status (cancelled / refunded / voided / failed / chargebacked / disputed / timeouted) AND there's an outstanding authorisation hold, the platform automatically cancels the authorisation with the provider. No need to click **Cancel authorization** first.

### Capture authorization is plan-gated

The capture flow requires the `authorize_payment` plan-feature — see [[orders-payment-capture]].

## Related

- [[orders-details]] — hub.
- [[orders-details-payment]] — the Payment row, its buttons and modals.
- [[orders-details-returns]] — the return modal the Refund button opens on a returnable order.
- [[orders-payment-refund]] — canonical Refund detail page (the non-returnable path).
- [[orders-payment-capture]] — canonical Capture-authorisation detail page (plan-gated by `authorize_payment`).
- [[orders-status-change]] — status-change side effects (auth auto-cancel etc.).
- [[settings-payment-providers]] — provider catalogue + capability flags.
- [[settings-cart]] — `manual_order_payments` (draft-order provider whitelist).
- [[settings-staff]] — `orders.refund` permission.

## Open questions

None.
