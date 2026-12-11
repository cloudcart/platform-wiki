---
type: feature
nav_path: "Settings → Payment methods → CloudCart Pay → Checkout flow"
route_name: apps.cloudcart_pay.overview
route_path: /admin/payment-providers/cloudcart_pay
aliases: ["CloudCart Pay capture", "CloudCart Pay payment session", "CloudCart Pay 2 hours", "CloudCart Pay abandoned payment", "CloudCart Pay double charge", "CloudCart Pay order reference", "CloudCart Pay currency", "CloudCart Pay subscription card", "Плащане с карта в поръчката"]
tags: [paymentproviders, payment-providers, cloudcart-pay, checkout]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 3
---

> Part of [[payment-providers-cloudcart-pay]]; an aspect of the [[cloudcart-pay-checkout-flow|checkout flow]].

# CloudCart Pay — payment session, capture and currency

## Purpose

What happens to a CloudCart Pay card payment around the checkout form: it is captured at once, how long a payment session stays payable, how a retried checkout avoids a second charge, the order reference each payment carries, which currency is charged, and why a subscription always saves the card.

## Where to find it

The behaviour is on the **storefront checkout**, payment step (see [[checkout-flow]]). The method is set in Settings → Payment methods → CloudCart Pay → **Settings** — see [[payment-providers-cloudcart-pay-settings]].

## What the merchant can do here

- Nothing is set on this aspect: it applies to every CloudCart Pay checkout payment, whatever the card form display.
- Find a payment on the Transactions tab by its order reference.

## Settings & fields

No fields of its own. The card form display and wallets are on [[cloudcart-pay-checkout-flow]]; **Save Customer Card** on [[cloudcart-pay-save-card]].

## Business rules

### Automatic capture

Every payment is captured at once on success. There is no authorize-then-capture option, so [[orders-payment-capture|manual capture]] does not apply to CloudCart Pay.

### Payment window and abandoned payments

A payment session stays payable for **2 hours**. A declined card does not end it: the shopper can try another card in the same form, and the payment is marked failed only once the session can no longer be paid. A payment that is still open after **3 hours** is closed as timed out by a background check, so the order does not stay "requested" — see [[cloudcart-pay-refunds-webhooks]].

### Cancelling an unpaid order

Cancelling the order in the admin does not touch its CloudCart Pay payment: the session cannot be closed early, so it stays payable until its 2 hours run out, and the payment's status is not changed by the cancel. A payment completed on that session afterwards is not refused; it is recorded as paid on the order, like any late payment ([[order-status-auto-transitions]]).

### No double charge for the same cart

On a retried checkout, or a second press of the finish button after closing the popup, the earlier attempt is checked first. **Paid:** the payment is settled and the shopper goes to the order's confirmation page. **Being paid** (3-D Secure pending): the shopper is asked to wait. **Popup session still open for the same amount:** it is reopened. An open unpaid session cannot be closed early and is left to its expiry. The session confirmed must match the payment's amount and currency.

### Order reference on the payment

Each payment carries a description of the form "Order #<number> | <store domain>" and the order number, so it can be found on the [[payment-providers-cloudcart-pay-transactions|Transactions tab]] by **Order Reference**.

### Currency

The popup charges in the order's currency. The inline form is prepared in the store's main currency. Payouts are made in the settlement currencies listed on the [[payment-providers-cloudcart-pay-payouts|Payouts tab]].

### Subscriptions

When the basket holds a subscription product, the card is always saved for the renewals, even if **Save Customer Card** is off — see [[cloudcart-pay-save-card]].

## Related

- [[payment-providers-cloudcart-pay]] — hub.
- [[cloudcart-pay-checkout-flow]] — the card form: inline, popup, wallets.
- [[cloudcart-pay-refunds-webhooks]] — how payment statuses are updated afterwards.
- [[cloudcart-pay-save-card]] — saved cards and subscriptions.
- [[payment-providers-cloudcart-pay-transactions]] — find a payment by order reference.
- [[orders-payment-capture]] — manual capture, which does not apply here.

## Open questions

- What a shopper sees when the inline form is prepared in the store's main currency but the order is placed in another currency on a multi-currency store.
