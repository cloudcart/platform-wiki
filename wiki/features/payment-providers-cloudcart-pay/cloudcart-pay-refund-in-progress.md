---
type: feature
nav_path: "Orders → Order details → Payment → Refund (CloudCart Pay refund in progress)"
route_name: admin.orders
route_path: /admin/orders
aliases: ["CloudCart Pay refund in progress", "CloudCart Pay refund pending", "CloudCart Pay refund not confirmed", "Refund button missing CloudCart Pay", "CloudCart Pay is processing the refund", "CloudCart Pay обработва възстановяването", "Възстановяването още се обработва", "Синхронизирай плащането"]
tags: [paymentproviders, payment-providers, cloudcart-pay, refunds, orders]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---

> Part of [[payment-providers-cloudcart-pay]]; an aspect of [[cloudcart-pay-refunds-webhooks]], which covers full and partial refunds as a whole.

# CloudCart Pay — refund in progress

## Purpose

What the order shows when CloudCart Pay has not finished a refund by the time the merchant's request ends: the "refund in progress" line under the payment, why **Refund** is hidden meanwhile, how the refund finishes by itself, and the messages for a refund that failed, was never made or was not confirmed. It is the page for "I pressed Refund and it says it is processing", "the Refund button disappeared" and "did the refund go through?".

## Where to find it

Orders → open the order → the **payment** row of a CloudCart Pay payment (Orders list at `/admin/orders`, then the order). The line shows under the payment; **Synchronize** (Синхронизирай плащането) is among the payment's actions. A refund made from a return shows its message in the return window as well ([[orders-returns-refunds]]).

## What the merchant can do here

- **Wait**: the refund updates itself, usually within a few minutes.
- **Press Synchronize** to read the payment from CloudCart Pay at once.
- **Refund again** only after a message says nothing was refunded.

## Settings & fields

None. The line and the messages below are shown by the platform.

## Business rules

### When a refund is "in progress"

CloudCart waits up to 20 seconds for CloudCart Pay to answer a refund, full or partial, whether it was asked from **Refund payment** or from a return refunded to the card. When no answer comes in that time, or CloudCart Pay has accepted the refund but not finished it, the refund is not treated as failed. The order then shows under the payment:

*"CloudCart Pay is processing the refund. The payment updates itself within a few minutes."* (CloudCart Pay обработва възстановяването. Плащането ще се обнови само до няколко минути.)

While it lasts, **Refund** is hidden on the payment, and another refund of the same payment (for example from a return) is refused with *"CloudCart Pay is still processing a refund for this payment. Wait for it to finish, or press Synchronize to check now."* (CloudCart Pay все още обработва възстановяване за това плащане. Изчакайте да приключи или натиснете „Синхронизирай плащането“, за да проверите сега.) The order status logic is not involved: the payment keeps its status until the refund is settled.

### How it finishes

CloudCart reads the payment from CloudCart Pay every 30 seconds:

| What CloudCart Pay did | What the order shows |
|---|---|
| Paid the refund | A full refund turns the payment **Refunded** ([[payment-status]]); a partial one keeps it **Completed**. The refund line is added to the [[payment-providers-cloudcart-pay-transactions|Transactions tab]], and the open card return waiting for that refund is marked refunded. The line under the payment disappears. |
| Refused the refund | *"CloudCart Pay could not refund the payment. Nothing was refunded."* (CloudCart Pay не успя да възстанови плащането. Нищо не е възстановено.) |
| Made no refund within 2 minutes, full refund | The full refund is sent once more. CloudCart Pay never refunds a payment twice, so this cannot return the money twice. |
| Made no refund within 2 minutes, partial refund | Not resent, since a second partial refund would be a second payment back: *"CloudCart Pay did not carry out the refund. Nothing was refunded, so you can try again."* (CloudCart Pay не извърши възстановяването. Нищо не е възстановено и можете да опитате отново.) |
| Still not confirmed after 20 minutes | The checks stop: *"CloudCart Pay has not confirmed the refund within 20 minutes. Press Synchronize to check it, and contact support before you try again."* (CloudCart Pay не потвърди възстановяването до 20 минути. Натиснете „Синхронизирай плащането“, за да проверите, и се свържете с поддръжката, преди да опитате отново.) |

A message stays under the payment until the payment's next refund succeeds or goes into progress.

If CloudCart Pay answers a refund at once with a refusal, the refund fails on the spot with the gateway's message ([[cloudcart-pay-refunds-webhooks]]) and nothing goes into progress; when the answer is a refund in a failed state, the *"could not refund"* line above also shows under the payment.

### Synchronize and late refunds

**Synchronize**, and every payment notification from CloudCart Pay, read the payment's charge as well as the payment. A charge refunded in full at CloudCart Pay turns a **Completed** payment **Refunded**, adds the refund line and settles an open full card return, even when the refund's own answer never arrived. A **Refunded** payment is never set back to **Completed** by a later sync or notification (CloudCart Pay keeps the payment itself as succeeded after a refund).

When the money reaches the shopper's card is up to the card issuer; CloudCart receives no notice of it.

## Related

- [[cloudcart-pay-refunds-webhooks]] — full and partial refunds, payment notifications, status mapping.
- [[payment-providers-cloudcart-pay]] — hub.
- [[orders-payment-refund]] — the **Refund payment** button.
- [[orders-returns-refunds]] — a return refunded to the card, and its warning when the refund is still running.
- [[cloudcart-pay-transactions-refund-lines]] — the refund line and its payout.
- [[payment-status]] — Completed and Refunded.

## Open questions

- None.
