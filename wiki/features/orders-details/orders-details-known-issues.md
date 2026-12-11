---
type: feature
nav_path: "Orders → Details → Known issues + by-design"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Order details quirks", "Order details gotchas", "Moderator lock on open", "Auto-complete on save", "Waybill EUR hard-error", "Draft pill only Cancelled"]
tags: [orders, order-details, known-issues, by-design, moderator-lock, auto-complete, quirks]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[orders-details]]. See the hub for the other aspects.

# Order details — Known issues + by-design quirks

## Purpose

A catalogue of non-obvious behaviours on the order details page that surprise merchants and support agents. Each entry is labelled **by-design** (intentional) or **gotcha** (surprising but documented), to quickly triage *"why is this happening on my order"* tickets.

## Where to find it

These behaviours surface everywhere on `/admin/orders/details/<order_id>`. Some are silent (auto-promotion on save); others show error messages (waybill EUR hard-error, order-locked-by-another-moderator).

## What the merchant can do here

The first place to look when the order page behaves unexpectedly. Each entry names the surprise, the mechanism, and the canonical settings or aspect page.

## Settings & fields

This page has no fields of its own. The settings that drive these behaviours:

- [[settings-cart]] — `order_complete`, `order_status_for_quantity_decrease`, `manual_order_payments`.
- [[settings-general-operational-toggles]] — `lock_orders`, `lock_orders_time` (**Settings → General**).
- [[settings-statuses]] — status taxonomy (no per-status customer-email switch).
- [[settings-invoicing]] — invoice numbering mode (`invoice_generate`).

## Business rules

The catalogue is split by topic. This page keeps the access, display and control entries; two topic pages hold the rest:

- [[orders-details-known-issues-editing]] — the invoice edit-lock and its automatic early arrival, the three edit gates, customer-edit statuses, address propagation, manual invoice generation.
- [[orders-details-known-issues-status]] — auto-promotion to `completed`, statuses the pill omits, the draft pill, the **Fulfilled** badge, what cancellation reverses and clears, custom vs canonical gates, the draft flag, per-transition side effects.

### Opening the page LOCKS the order to the current moderator (by-design)

When the **Lock orders** setting is ON (`lock_orders` on **Settings → General** — see [[settings-general-operational-toggles]] — default yes), opening this page writes a moderator lock. Owner accounts bypass it. If a SECOND admin opens the same order within 7 minutes (configurable via `lock_orders_time`), they get an access-denied screen *"Поръчката се обработва от <username>"* (EN *"Order is opened from <username>"*). The lock expires silently — there's no "Release lock" button.

**Nothing on the page shows the lock was written.** This is the most common "Why can't I open this order?" question — the answer is "another admin has it open". The lock is checked only on opening; saves are never blocked by it ([[orders-products-courier-requote]]).

### Waybill EUR variant — hard-error after 2026-01-01 (by-design)

After the Bulgarian BGN→EUR transition, generating a waybill for an order still in `BGN` throws *"Orders in BGN cannot be shipped after 01.01.2026. Please convert the order to EUR."* Use **Convert to EUR** first. See [[orders-details-shipping]] + [[orders-details-actions]].

### A pending return hides the Fulfill-products button (by-design)

While any return on the order is still `pending`, the Shipping row shows a warning instead of **Fulfill products**. A frequent *"why can't I generate the waybill?"* cause, made harder to spot because the Returns box that explains it is in the sidebar. See [[orders-details-returns]].

### Drafts, guest orders and archived orders lose whole controls (by-design)

Three states silently strip parts of the page, which reads as "the button is missing":

| State | What disappears |
|---|---|
| **Draft** (`is_draft`) | The entire header toolbar, all payment and shipping action buttons, and the history timeline. Only the draft alert's **Create order** path is available. |
| **Guest order** (no registered customer) | The Customer-card settings cog — so no **Edit customer info**, no **View customer profile** — and the **Notify customer** switch. |
| **Archived** | Saving the admin note and saving the customer edit are both refused with *"Cannot perform this operation on archived order"* — even though the fields still render. Unarchive first ([[orders-archive]]). |

### Notify-customer is a flag, NOT a manual re-send (by-design, gotcha)

The Notify-customer switch sets the order's `notify_customer` field. It is a TOGGLE that gates FUTURE automated emails — it does NOT re-send the current status's email, and choosing the current status again sends nothing; only a move to a different status sends one. See [[orders-notify-customer]].

### Recalculate-lock is SEPARATE from the moderator lock (by-design, naming gotcha)

The page has TWO different "locks" that are easy to confuse:

- **Moderator lock** — written on opening; stops another moderator opening it (`lock_orders`).
- **Recalculate lock** — toggled by a lock icon next to the shipping subtotal; prevents auto-recalculation of totals on save and logs history codes 54 / 55 (see [[orders-details-history]]). Auto-engaged when payment is `completed`; unlocked otherwise.

### "Order no longer exists" (by-design)

If the order id doesn't resolve, the page returns *"Order no longer exists"*. Note this is **not** a merchant-triggered delete — there is no delete action for an order anywhere in the admin panel or the API; orders are archived instead ([[orders-archive]]).

### Payment provider dropdown locks after certain statuses (by-design)

The provider dropdown is HIDDEN once the order reaches `authorized`, `completed`, `paid`, or `refunded`, or once fulfillment is done — the provider is then locked. It is also auto-DISABLED when the order has no products, or no shipping (non-digital orders). See [[orders-details-payment]].

## Related

- [[orders-details]] — hub. (Sibling aspects are linked inline above where each quirk is described.)
- [[orders-notify-customer]] — notify flag vs manual re-send.
- [[orders-credit]] — cancellation clears credit-note linkage.
- [[orders-archive]] — archive is the only "remove from the list" path; archived orders reject note / customer saves.
- [[settings-cart]] — `order_complete`, `manual_order_payments`.
- [[settings-general-operational-toggles]] — `lock_orders`, `lock_orders_time`.
- [[settings-statuses]] — canonical 11 vs custom statuses.
- [[settings-invoicing]] — invoice-numbering modes.
- [[inventory-decrement-timing]] / [[inventory-restock]] — stock effects on transitions.
- [[order-processing-pipeline]] — chained side-effect pipeline.

## Open questions

None.
