---
type: feature
nav_path: "Payment Providers → Cash on delivery"
route_name: apps.cod.settings
route_path: /admin/payment-providers/cod
aliases: ["COD order status", "COD payment requested", "Mark COD as paid", "COD refund", "Who pays shipping with COD", "Наложен платеж статус", "Наложен платеж връщане на сума", "Заявена"]
tags: [paymentproviders, payment-providers, cod, cash, offline, orders]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 1
---

> Part of [[payment-providers-cod]]. See the hub for the settings and the other rules.

# Cash on delivery — order, payment and refund flow

## Purpose

What happens to an order paid with **Cash on delivery** after checkout: the order and payment statuses of an offline payment, how the payment becomes completed (by hand or by a courier's sync), why checkout never fails on COD, who pays shipping, and why there is no refund flow.

## Where to find it

On the order (see [[orders-payment-mark-paid]]); COD itself is set up in Payment Providers → **Cash on delivery** (`/admin/payment-providers/cod`).

## What the merchant can do here

- Click **Mark as paid** when the courier remits the cash.
- Rely on a courier's COD sync to complete the payment ([[orders-sync-cod]]).
- Refund by hand outside CloudCart (cancel the delivery, mark the order Cancelled, return the cash).

## Settings & fields

No fields of its own; the COD settings are on [[payment-providers-cod]].

## Business rules

### COD is an "offline" payment type

COD is tagged `offline` in the provider's `type` field:

- After checkout the **order** status is **`pending`** and the **payment record** is **`requested`** (shown as „Заявена“ / *Requested*); there is no separate COD `pending` payment state.
- The merchant clicks **Mark as paid** when the courier remits the cash: the payment becomes `completed` and the order `paid` (or `completed` if already fulfilled and *Automatic completion of the order* is on).
- With a courier's [[orders-sync-cod]] sync, a collected COD sets the payment `completed` and the order straight to **`completed`**, never `paid` ([[orders-sync-cod-status-flip]]).
- COD is **excluded** from [[settings-cart]]'s "online payment" group — e.g., "Reserve stock only after successful online payment" doesn't apply to COD orders.

### Purchase is a no-op

On checkout submission with COD selected, the payment record is set to `requested`, with no redirect, popup or external call; the order commits at once and the customer sees the success page. No external API, webhook or signature can fail.

### Seller pays shipping is FALSE for COD

The seller-pays-shipping flag (`is_seller_payer_shipping`) is FALSE for COD: the *customer* pays shipping (added to the cart total), not the seller. Compare online card payments, where the merchant can elect to absorb shipping.

### No refund flow

There is no refund flow. To refund a COD order, the merchant cancels the courier delivery, marks the order Cancelled, and physically refunds the cash if the goods were already received — CloudCart never received money to "pull back".

## Related

- [[payment-providers-cod]] — hub.
- [[orders-payment-mark-paid]] — manual "Mark as paid" for COD orders.
- [[orders-sync-cod]] — automatic "paid by recipient" sync from courier APIs.
- [[orders-sync-cod-status-flip]] — why a synced COD order goes straight to completed.
- [[settings-cart]] — the "online payment" group COD is excluded from.

## Open questions

(none)
