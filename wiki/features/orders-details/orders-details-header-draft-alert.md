---
type: feature
nav_path: "Orders → Details → Header → Draft alert"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Draft alert", "Създай поръчка", "Create order button disabled", "Why can't I create the order", "Create order and send to client", "Manual order checkout link", "Copy checkout link on draft"]
tags: [orders, order-details, header, draft, manual-order]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 5
---

> Part of [[orders-details]]. Aspect of [[orders-details-header]] (breadcrumb, status pill, toolbar).

# Order details — Draft alert & Create order

## Purpose

The yellow guidance banner that sits directly under the breadcrumb on a draft order: which fragment appears for which missing piece, why **Create order** is disabled when any one piece is missing, how to read the banner against the order's data, the other button states, and the checkout link shown for a manual order awaiting online payment.

## Where to find it

Top of `/admin/orders/details/<order_id>`, directly under the breadcrumb — shown only for orders in draft state.

## What the merchant can do here

### Draft alert (only when `is_draft = 1`)

A warning banner is rendered for orders in draft state. The content is composed dynamically, and **each fragment appears only when that specific piece is missing**:

- No line items → *"… add products …"* fragment.
- No payment record on the order → *"… select payment …"* fragment.
- No shipping record on the order → *"… configure shipping …"* fragment. Skipped entirely when the order has **only digital products** (nothing to ship), so a digital-only draft is never held back for shipping.

### 🔴 ANY ONE missing piece disables Create order — not all three

The **Create order** button is disabled when **products OR payment OR shipping** is missing. It is not a case of "all three must be missing"; a draft that has products and payment but no shipping record is blocked exactly the same way.

This matters when reading a merchant's report. Because the fragments are per-piece, **the banner text tells you precisely what is missing** — a banner naming only delivery means products and payment are recorded and only the shipping record is absent. Conversely, a disabled button is **not** evidence that all three are missing, and it is not evidence of a validation fault: it is the designed response to the one piece that is not there.

Two traps when checking the order's data against the banner:

- **The payment shown is the newest record.** The order's payment is read as the most recent payment row, so older rows left behind by earlier changes of method are irrelevant — one current record is enough to satisfy the check, and several stale ones do not block anything.
- **A courier being visible and selected on screen is not the same as a shipping record existing.** If the courier returned a quote but the rate never got written to the order, there is no shipping record and the draft stays blocked — the screen shows a chosen courier while the banner correctly reports delivery as missing. Investigate why the rate is empty ([[orders-details-shipping]]), not why the button is disabled.

**Other button states:**

- Order ready but not confirmed → **Create order** (*Създай поръчка*) button enabled + (for online payments) a second **Create order and send to client** (*Създай поръчка и изпрати на клиента*) button (creates the order AND emails the customer a payment link).
- Order confirmed but waiting for online payment → manual-order help text + the customer's checkout URL with a copy-to-clipboard action and a **Send as email** button.

See [[orders-add]] for the manual-order-add flow that produces this draft state.

## Settings & fields

The banner has no editable fields; it reads the order's line items, payment record and shipping record. `manual_order_payments` (on [[settings-cart]]) limits the payment methods offered on the checkout link of an admin-created order.

## Business rules

### Manual-order copy-to-clipboard checkout link

When the order is a manually-created draft awaiting the customer's online payment, the draft alert surfaces the encrypted checkout-resume URL (`/checkout/order/<increment_hash>/<encrypted_order_number>`). The link is partially truncated for display but copyable in full — clicking it copies the URL, then a tooltip flips to *"Link copied"*. The same URL also drives a **Send as email** action. On this link, `manual_order_payments` limits the methods only for an order created in the admin. What the customer sees on the link (the order's own payment page, independent of any cart) is on [[orders-notify-customer-send-url]].

## Related

- [[orders-details]] — hub.
- [[orders-details-header]] — the rest of the header.
- [[orders-add]] — manual-order-add (produces the draft state).
- [[orders-add-wizard]] — **Create order** on offline vs online payment.
- [[orders-details-shipping]] — why a shipping rate can be empty.
- [[orders-notify-customer-send-url]] — what the customer sees on the checkout link.
- [[settings-cart]] — `manual_order_payments`.

## Open questions

None.
