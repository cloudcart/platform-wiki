---
type: feature
nav_path: "Orders → Order details → Notify customer → Suppression scope"
route_name: admin.orders.notify-customer
route_path: /admin/orders/action/other/:order_id/notify-customer
aliases: ["What notify_customer suppresses", "Notification suppression scope", "Digital download link exception"]
tags: [orders, notification, customer, email]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[orders-notify-customer]]. See the hub for the other aspects (the toggle, send-URL flow, manual re-send).

# Notify customer — suppression scope

## Purpose

Exactly which emails the `notify_customer = no` flag suppresses, which it never blocks, the one non-suppressible digital exception, why the store-wide switch is not a gate, the queue-delay timing that defeats last-second suppression, and the channels the flag governs. This is the canonical "will the customer get an email?" reference for a single order.

## Where to find it

The flag is the per-order toggle on [[orders-details]] ([[orders-notify-customer-toggle]]). Each mail's own active flag (and the store-wide `customer_email_notifications` switch, which does not stop these emails) live on [[marketing-omnichannel-mails-list]]. There is no per-status notification setting — one status-change template covers every status. The combined two-switch model is documented on [[orders-status-change-notification]].

## What the merchant can do here

The merchant reasons about a single order's outbound emails:
- Flip `notify_customer = no` to suppress this order's automated emails (the suppressible set below).
- Know which emails will go out regardless (the non-suppressible set below).
- When NO order is emailing, check the template's own Active flag; the store-wide switch is not the cause.

## Settings & fields

### What `notify_customer = no` SUPPRESSES

The flag gates these automated customer emails:
- **Status change** — every transition that has a notification template configured in [[settings-statuses]].
- **Product fulfillment** — fires when the order becomes fulfilled: a courier waybill saved, **Fulfill products** saved, or the fulfilment set from the status menu. No courier confirmation is waited for.

### What it does NOT suppress

- **Digital download link on paid / completed.** For orders containing DIGITAL products that transition to `paid` or `completed`, the platform STILL sends the file-download-link email even when `notify_customer = no` — the customer needs the link to access what they paid for. An order without a digital product never gets this email. This is the only non-suppressible automated path.
- **Explicit merchant sends.** Manually-triggered invoice / credit-note / receipt sends are direct merchant actions and proceed regardless of the flag. See [[orders-notify-customer-resend]].

### Channels — email only

The platform's customer notifications are email-only. The `notify_customer` flag gates the email pipeline. SMS / push are NOT part of the built-in notification system, so the flag has no effect on them.

## Business rules

### The store-wide switch is not a gate here

The store-wide setting `customer_email_notifications` (on [[marketing-omnichannel-mails-list]]) is **not** a top-level gate for order emails: the store-wide *Send notifications to customers* switch (`customer_email_notifications`) is not checked for this send: the customer-mail helper reads it only for a send that asks for it, and the event-driven customer emails do not ([[email-template-transactional]]). A merchant troubleshooting "why aren't emails firing on this order?" checks the per-order toggle and the template's own Active flag.

### The three-gate model

A status-change email fires when BOTH allow it: the per-order `notify_customer` flag and the status-change template's own active flag. Either OFF blocks the email; the store-wide *Send notifications to customers* switch (`customer_email_notifications`) is not checked for this send: the customer-mail helper reads it only for a send that asks for it, and the event-driven customer emails do not ([[email-template-transactional]]). The canonical cross-aspect model is on [[orders-status-change-notification]].

### Email queue delay — under 5 minutes typical

When `notify_customer = yes` AND a status change occurs, the customer email is dispatched onto the `order-events2` queue with a built-in 10-second delay. It is NOT sent synchronously with the status-change request. Typical delivery is a few minutes (depends on queue depth + email-provider throughput). A quick double-click that flips status twice may deliver only the FINAL email — or both, depending on timing — so the merchant cannot rely on instant suppression of an in-flight email. The double-flip behaviour is detailed on [[orders-status-change-notification]].

### Banned-IP auto-suppression

When an order is auto-cancelled because the customer's IP matches the banned-IP list ([[settings-banned-ip]]), the platform automatically sets `notify_customer = 0` BEFORE performing the cancel — so the banned customer is NOT notified of the cancellation. This is one of two automatic flips the platform performs.

### Online-payment commit flow flips notify ON

When the merchant commits a draft with an online payment provider (the "Create order and send to client" / send-URL flow), the platform sets `notify_customer = 1` so the customer receives the checkout-link email. Drafts START with notifications effectively off but get flipped ON when the merchant explicitly commits via the online-payment send flow — see [[orders-notify-customer-send-url]]. This is the second automatic flip.

## Related

- [[orders-notify-customer]] — hub.
- [[orders-notify-customer-toggle]] — the per-order switch this scope governs.
- [[orders-status-change-notification]] — the canonical three-gate model + double-flip detail.
- [[marketing-omnichannel-mails-list]] — the status-change template's active flag; the store-wide switch is not checked.
- [[email-template-transactional]] — what the store-wide switch does and does not stop.
- [[settings-banned-ip]] — auto-cancel auto-flips `notify_customer`.
- [[orders-notify-customer-send-url]] — commit flow auto-flips `notify_customer` ON.
- [[orders-status-change]] — the gated mechanism.
- [[order-processing-pipeline]] — the flag gates emails at every pipeline stage.

## Open questions

None.
