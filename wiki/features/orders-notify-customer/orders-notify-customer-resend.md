---
type: feature
nav_path: "Orders → Order details → Notify customer → Manual re-send"
route_name: admin.orders.notify-customer
route_path: /admin/orders/action/other/:order_id/notify-customer
aliases: ["Re-send customer email", "Manual resend", "Resend invoice", "Resend confirmation", "Resend download link", "Изпрати отново имейл"]
tags: [orders, notification, customer, email]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 2
---

> Part of [[orders-notify-customer]]. See the hub for the other aspects (the toggle, suppression scope, send-URL flow).

# Notify customer — manual re-send by email type

## Purpose

The [[orders-notify-customer-toggle]] only suppresses FUTURE automated emails — it never re-sends. To MANUALLY re-fire a transactional email that was already sent (or was suppressed while the toggle was OFF), the merchant uses a different per-email-type path. This page is the lookup table mapping each customer email to the action that re-sends it, plus the rule for how the toggle gates each path.

## Where to find it

There is no single "re-send" button on [[orders-details]]. Each email type re-sends from its own screen / action (invoice from [[orders-invoice]], credit note from [[orders-credit]], abandoned-cart link from [[orders-abandoned]], etc.) — see the table below.

## What the merchant can do here

Re-fire a specific transactional email by taking the matching action below. The merchant CANNOT trigger customer-account emails (welcome / password reset / 2FA / email confirmation) from the admin — those are customer-initiated from the storefront account area only.

## Settings & fields

### Re-send paths by email type

| Email type | How to re-send | Mail label |
|------------|---------------|------------|
| Order confirmation / status email | No re-send action. Choosing the status the order already has does nothing; only a move to a different status sends the status email (toggle ON) | `order_add` / `order_status_change` |
| Payment-request / checkout-resume link | Click **Send as email** on the draft alert ([[orders-notify-customer-send-url]]) OR re-trigger via [[orders-payment-manual]] | `manual_order` / `order_payment_add` |
| Invoice | No re-send action. The `send_invoice` email goes out once, when the merchant creates the invoice on the order; with automatic invoicing the PDF rides as an attachment on the confirmation, status-change and shipped emails ([[orders-invoice-single-customer-email]]) | `send_invoice` |
| Receipt | No send action of its own: the receipt PDF rides as an attachment on the new-order, status-change and shipped emails ([[orders-receipt-surfaces]]) | attachment on `order_status_change` |
| Credit note | **Send credit note to the customer** on the return's row in **Returns & exchanges** ([[orders-credit-actions]]) | `send_credit_notify` |
| Shipping / fulfillment notification | No re-send action; the email goes out each time the order becomes fulfilled (see below) | `order_product_fulfil` |
| Digital-product download link | Re-trigger via order status → `paid` / `completed` | `send_order_files_download_link` |
| Abandoned-cart restore link | Use [[orders-abandoned]] → **Send restore link** (per-cart or bulk) | `abandoned_restore_link` |
| Welcome / password reset / 2FA / email confirmation | Customer-initiated only (from storefront account area); merchant CANNOT trigger from admin | `welcome` / `send_password_reset_link` / `cc2fa_email` / `email_confirmation` |

## Business rules

### Toggle gates the status-driven re-sends

For any order-scoped re-send that runs through a status transition or an automated dispatch (confirmation, payment link, fulfilment, digital link), the [[orders-notify-customer-toggle]] must be ON or the path suppresses — see [[orders-notify-customer-suppression-scope]] for the full suppressible set. So if a re-send "does nothing", the first thing to check is whether `notify_customer = no`.

### Explicit sends bypass the toggle

The explicit document sends — the invoice email on **Create Invoice** ([[orders-invoice]]) and **Send credit note to the customer** ([[orders-credit-actions]]) — are direct merchant actions, NOT status-driven dispatches, so they fire regardless of the per-order `notify_customer` flag. The store-wide `customer_email_notifications` switch does not stop them either; each template's own Active flag does ([[email-template-transactional]]).

### Choosing the current status sends nothing

Selecting the status the order already has (e.g. Paid → Paid) is not a status change: nothing is saved and no email goes out. A status email is sent only when the order moves to a different status with its switches on ([[orders-status-change-notification]]). There is no "re-send confirmation" button.

### The shipping email follows each fulfilment

There is no "re-send shipping notification" button. The `order_product_fulfil` email goes out whenever the order becomes fulfilled with the toggle ON. Getting it again therefore means un-fulfilling and fulfilling the order again; on a courier order **Mark as unfulfilled** also asks the courier to cancel the stored waybill ([[orders-details-shipping]]), so a new waybill is generated on the way back.

## Related

- [[orders-notify-customer]] — hub.
- [[orders-notify-customer-toggle]] — the flag that gates the status-driven re-sends.
- [[orders-notify-customer-suppression-scope]] — which emails the flag suppresses vs bypasses.
- [[orders-notify-customer-send-url]] — the payment-link / checkout-resume re-send.
- [[orders-status-change]] — a move to a different status sends its email.
- [[orders-invoice]] — the invoice email on creation.
- [[orders-receipt-surfaces]] — where the receipt reaches the customer (email attachment only).
- [[orders-credit-actions]] — credit-note send.
- [[orders-payment-manual]] — payment-request re-trigger.
- [[orders-abandoned]] — abandoned-cart restore-link re-send.
- [[email-template-transactional]] — why the store-wide switch does not stop explicit sends.

## Open questions

None.
