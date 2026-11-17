---
type: feature
nav_path: "Orders → Details → Payment"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Order payment row", "Payment action row", "Change payment provider", "Mark paid", "Capture authorization", "Cancel authorization", "Payment refund", "Mokka confirm", "Klear confirm", "Payment details", "Payment View more", "Payment log", "Full LOG", "Лог на плащанията", "Истор на плащанията"]
tags: [orders, order-details, payment, refund, capture, mark-paid, payment-log]
plan_gates: ["authorize_payment"]
created: 2026-06-10
updated: 2026-11-17
source_count: 6
---

> Part of [[orders-details]]. See the hub for the other aspects (header, products, addresses, shipping, history, actions, known issues).

# Order details — Payment

## Purpose

The **Payment action row** in the main column of the order details page surfaces the payment provider, the current payment status, primary action buttons (mark paid, sync, capture / cancel authorisation, refund, manual confirm, lease), a cog dropdown with secondary actions, and an inline **View more** panel with the full payment record. A separate sub-row appears for BNPL providers (Mokka, Klear) awaiting platform-side confirmation. Each action has its own detail page, linked inline.

## Where to find it

Main column of `/admin/orders/details/<order_id>`, below the products table, alongside the **Shipping** + **Fulfillment** rows. Rendered whenever the order has a payment record.

## Aspect pages

- [[orders-details-payment-rules]] — what narrows or locks the **Change provider** dropdown, the Refund permission and its two behaviours, authorisation auto-cancel, the capture plan gate.
- [[orders-details-payment-log]] — the **View more** payment-details panel and the **Full LOG** request / response history (provider allowlist).

## What the merchant can do here

- Provider icon + name.
- **Change provider** dropdown (when status allows) — gating under "Business rules".
- Primary action button(s) — depend on payment status (table below).
- Cog icon → secondary actions dropdown (table below).
- **View more** link → inline expansion of the full payment record.
- **Authorized amount row** (capture-style payments only): formatted authorised amount + the primary capture action.
- **Mokka / Klear confirm row**: appears for BNPL orders with status `paid` or `completed` and a missing provider confirmation flag. Surfaces a **Confirm** button opening the manual-confirmation modal.

### Primary action button — by payment status

| Payment status | Primary action(s) |
|---|---|
| `authorized` (authorisation hold) | **Capture authorization** (formatted amount in label) + **Cancel authorization** — both only if the gateway supports `captureAuthorization`. Capture hides unless `allow_capture_authorization` is `true`. Full flow: [[orders-payment-capture]]. |
| `completed` (paid) | **Refund** (only if admin has `orders.refund` permission AND provider supports refund). On a **returnable** order this opens the return modal, not a plain refund — see Business rules and [[orders-details-returns]]; otherwise [[orders-payment-refund]]. |
| `requested` / `pending` | Offline: **Mark as paid** (modal below; [[orders-payment-mark-paid]]). Online: **Synchronize** if supported (no Mark as paid). |
| Other statuses | No primary action. |

### Cog dropdown — secondary actions by status

| Payment status | Secondary actions surfaced |
|---|---|
| `authorized` | **Capture** + **Cancel authorization**. |
| `completed` | **Refund** + **Sync** (only if provider supports `sync` — re-queries the gateway for the latest status). |
| `requested` / `pending` | Offline: **Mark as paid** + **Lease** (credit type only, not `fusion_pay` / `klear` / `dsk_bnpl` / `fibank_bnpl`; re-sends the leasing email). Online: **Sync** if supported. |
| `cancelled` | **Sync** (only if provider supports sync). |
| Other statuses | No secondary actions. |

### Mark-as-paid modal (offline payments)

Triggered by **Mark as paid**. POSTs to `admin.orders.payment.mark_paid`. One field: **Provider reference ID** (`provider_reference_id`, text input, prefilled with the existing value) — the bank-transfer reference, cheque number, or any provider-side ID for cross-referencing. Full flow: [[orders-payment-mark-paid]].

### Mokka / Klear manual-confirmation modal

Triggered by **Confirm** in the Mokka / Klear sub-row. POSTs to `admin.orders.payment.manual`. One field: **Document number** (`document_number`, text input, autofocused, prefilled with the next invoice number when available). Full flow: [[orders-payment-manual]].
### View more panel and Full LOG

**View more** expands a read-only payment table inline (auto-open for unpaid payments); its **Full LOG** link opens the full request / response history with the provider, shown only for an allowlist of 17 providers. Detail on [[orders-details-payment-log]].

## Settings & fields

The payment row reads from the order's payment record. The visible action set is computed from the payment status, the provider's capability flags (`captureAuthorization`, `refund`, `sync`, `allow_capture_authorization`), and the merchant's permissions (`orders.refund` for Refund).

The selectable providers in **Change provider** are gated by:

- [[settings-payment-providers]] — installed + enabled providers for the store.
- `manual_order_payments` setting on [[settings-cart]] — for orders created in the admin, only providers whose codes are in this list are surfaced.

## Business rules

### Provider dropdown, Refund and authorization rules

**Change provider** is narrowed by `manual_order_payments` (admin-created orders), by digital-only contents and shipping type, and is hidden once the order is `authorized` / `paid` / `completed` / `refunded` or fulfilled. **Refund** needs the `orders.refund` permission and opens the return modal on a returnable order. A negative status auto-cancels an authorisation hold; capture is plan-gated. Detail on [[orders-details-payment-rules]].

### Mokka / Klear confirmation is a separate flow

Mokka and Klear BNPL providers route through a manual-confirmation modal distinct from **Mark as paid**. It asks for a document number (typically the invoice number) and POSTs to `payment.manual`. Used only after the lender approves the customer's BNPL application. See [[orders-payment-manual]].

### Lease action is one-click

The **Lease** action (cog dropdown, credit-type providers) re-sends the leasing-application email to the customer. No modal — just a toast *"Leasing request sent successfully"*. Used for consumer-credit providers.

### The paid amount does not follow a later edit

The amount in the payment row is the amount of the order's latest payment. An edit that changes the order total (products, discounts, shipping, a shipping address that changes VAT) moves that amount only while the payment is open: cash on delivery not yet collected, bank transfer, an unpaid online attempt, an authorization hold. A **completed** or **refunded** payment keeps what was actually paid, so the order total and the paid amount can differ after the edit. See [[order-pipeline-recalculation]].

### `order.updated` webhook fires on every payment action

Every action that changes the payment status (mark-paid, refund, capture, cancel-authorisation, manual-confirm) fires the `order.updated` webhook via [[settings-hooks]]. Receivers must be idempotent.

## Related

- [[orders-details]] — hub.
- [[orders-payment-mark-paid]] — canonical Mark-as-paid detail page.
- [[orders-payment-refund]] — canonical Refund detail page (the non-returnable path).
- [[orders-details-returns]] — the return modal the Refund button opens on a returnable order.
- [[orders-payment-capture]] — canonical Capture-authorisation detail page (plan-gated by `authorize_payment`).
- [[orders-payment-manual]] — canonical Mokka / Klear manual-confirmation page.
- [[orders-sync-cod]] — COD-sync sub-action that pairs with the payment row.
- [[orders-status-change]] — status-change side effects (auth auto-cancel etc.).
- [[settings-payment-providers]] — provider catalogue + capability flags.
- [[settings-cart]] — `manual_order_payments` (draft-order provider whitelist).
- [[settings-staff]] — `orders.refund` permission.
- [[settings-hooks]] — `order.updated` webhook.

## Open questions

None.
