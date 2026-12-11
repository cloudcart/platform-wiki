---
type: feature
nav_path: "Settings → Payment methods → CloudCart Pay → Refunds & payment updates"
route_name: apps.cloudcart_pay.overview
route_path: /admin/payment-providers/cloudcart_pay
aliases: ["CloudCart Pay refunds", "CloudCart Pay partial refund", "CloudCart Pay webhooks", "CloudCart Pay status mapping", "CloudCart Pay order stuck in requested", "CloudCart Pay refunded status", "Връщане на пари CloudCart Pay", "Частично възстановяване CloudCart Pay", "When will my customer get the money back", "Кога клиентът ще получи парите", "CloudCart Pay refund in progress", "CloudCart Pay is processing the refund", "CloudCart Pay обработва възстановяването"]
tags: [paymentproviders, payment-providers, cloudcart-pay, refunds, webhooks]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[payment-providers-cloudcart-pay]]. See the hub for the other aspects (account model, activation gate, checkout flow, express checkout, Apple Pay domain, saved card) and the six tabs.

# CloudCart Pay — refunds & payment updates

## Purpose

What happens to a CloudCart Pay payment after the shopper pays: how full and partial refunds are made, how payment notifications keep the order's payment status current, and the background check that closes payments nobody finished.

## Where to find it

- **Full refund** — a full return refunded to the card, or the **Refund** button on an order that is not returnable ([[orders-payment-refund]]).
- **Partial refund** — an order return refunded to the card ([[orders-returns]], [[orders-payment-refund-partial-refunds]]), or a partial withdrawal in the **Withdraw from contract** app ([[apps-aftercare]]).
- The result shows on the order and on the [[payment-providers-cloudcart-pay-transactions|Transactions tab]]. Payment notifications and the background check run on their own and have no screen.

## What the merchant can do here

- **Refund a whole payment** from the order.
- **Refund part of a payment** through a return, and refund further parts later.
- **See the refunded amount** on the Transactions tab (**Partially Refunded** / **Refunded**), and each refund as a minus line with the payout it was taken from.
- **Rely on automatic status updates**, or press **Synchronize** on the payment row to check one payment at once.

## Settings & fields

None. The refund amount comes from the return, or is the whole payment for the direct refund.

## Business rules

### Full refund

A full return refunded to the card, or the direct **Refund** on an order that is not returnable, refunds the whole payment through CloudCart Pay. When the refund succeeds, the payment's status becomes **Refunded** (see [[payment-status]]). A refusal is shown as *"The refund failed and the payment is unchanged: CloudCart Pay refund error: <reason>"*.

### Refund in progress

When CloudCart Pay does not answer a refund within 20 seconds, or accepts it without finishing it, the refund is not treated as failed. The payment row shows *"CloudCart Pay is processing the refund. The payment updates itself within a few minutes."*, **Refund** is hidden, and CloudCart follows the refund up until it is paid, refused or not confirmed after 20 minutes. **Synchronize** (Синхронизирай плащането) checks at once and never sets a **Refunded** payment back to **Completed**. Messages and steps: [[cloudcart-pay-refund-in-progress]]. When the money reaches the shopper's card is up to the card issuer.

### Partial refund

CloudCart Pay supports partial refunds. They are made from an **order return** whose refund goes back to the card: a partial return refunds only the returned amount, a full return refunds the whole payment. The **Withdraw from contract** app uses the same partial refund for a partial withdrawal.

- After a partial refund the payment **stays Completed** and the order status does not change; the rest of the payment can be refunded later in further parts.
- Errors: *"CloudCart Pay partial refund error: <reason>"* or *"CloudCart Pay refund failed: <status>"*.
- The direct refund has no amount field; it always refunds in full.

On the [[payment-providers-cloudcart-pay-transactions|Transactions tab]] the payment then shows **Partially Refunded**, or **Refunded** once the refunded amount reaches the payment amount. The payment platform keeps the payment itself as succeeded and records the refund next to it, which is why the tab works out the refund label from the refunded amount — see [[cloudcart-pay-transactions-status-amount]]. Each refund also appears as a line of its own once CloudCart Pay has made it, dated when it was made, with a minus amount ([[cloudcart-pay-transactions-refund-lines]]).

### Refunds and payouts

A refund made **before** the payment was paid out is not taken from any payout: the payment is paid out with less (**Not Deducted**, or **Pending Payout** while a partly refunded payment still waits for its payout). A refund made **after** the payment was paid out is taken from a later payout: it shows **To Be Deducted** until that payout's contents are published, then **Deducted** with the payout's day, and it is listed among that payout's refunds in the [[cloudcart-pay-payouts-history|payout history]]. See [[cloudcart-pay-transactions-payouts]].

### Payment notifications

CloudCart receives payment notifications for all CloudCart Pay stores at one platform address. It is treated as a signal only: CloudCart reads the payment's current state from CloudCart Pay and updates the order from that. Notifications come for a completed checkout, an authorized or captured payment, a successful payment and a failed attempt. There is no notification for a refund, a cancellation or an expired session; refunds made from CloudCart update the payment directly.

The same notification address carries account events too; those become the account alerts described in [[ccpay-onboarding-review-alerts]].

### How the payment status is set

| State of the payment at CloudCart Pay | Payment status on the order |
|---|---|
| Paid / checkout complete | Completed |
| Processing, or waiting for the shopper (e.g. 3-D Secure) | Pending |
| Session expired | Timed out |
| Cancelled | Cancelled |
| Declined and the session can no longer be paid | Failed |
| Declined but the session is still open | Unchanged — the shopper can retry |

A payment that is already **Completed** is never moved back, and completing it happens only once — even if the notification, the shopper's return from the bank page and the background check all arrive at the same moment. Stock, invoices and saved cards are therefore processed once.

### Background check: orders no longer stay "requested"

When a payment starts, a background check is scheduled. It looks at the payment **10 minutes** later, then every **5 minutes**, and updates the status as in the table. If the payment is still open **3 hours** after it started, it is closed as **timed out**, so the order no longer sits in "requested". The payment session itself stays payable for 2 hours (see [[cloudcart-pay-checkout-flow]]).

## Related

- [[payment-providers-cloudcart-pay]] — hub.
- [[cloudcart-pay-refund-in-progress]] — a refund CloudCart Pay has not finished yet, and its messages.
- [[orders-payment-refund]] — the full refund from the order.
- [[orders-payment-refund-partial-refunds]] — partial refunds across payment methods.
- [[orders-returns]] — returns that refund to the card.
- [[apps-aftercare]] — withdrawals that can refund part of a payment.
- [[payment-providers-cloudcart-pay-transactions]] — where refunds show.
- [[cloudcart-pay-transactions-status-amount]] — how the refund labels are worked out.
- [[cloudcart-pay-transactions-payouts]] — refund lines and their deduction from payouts.
- [[cloudcart-pay-payouts-history]] — the payouts refunds are taken from.
- [[payment-status]] — payment status definitions.
- [[cloudcart-pay-checkout-flow]] — the payment session.

## Open questions

- A partial refund made outside CloudCart (for example by CloudCart Pay's own team) does not reach the order, since no refund notification exists; a full one does once the payment is synchronized. On the Transactions tab either shows within about a day ([[cloudcart-pay-transactions-live-read]]).
- How long a refund takes to reach the shopper's card, and whether the transaction fee is returned: neither is in the code (CloudCart Pay's terms and the card issuer decide). Which payout a refund is taken from is shown once that payout's contents are published (see *Refunds and payouts*).
