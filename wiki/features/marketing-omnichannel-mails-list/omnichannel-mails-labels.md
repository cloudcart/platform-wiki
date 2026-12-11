---
type: feature
nav_path: "Marketing → Channels → Email notifications → Mail labels"
route_name: marketing-mails-list
route_path: /admin/marketing/omnichannel/mails/list
aliases: ["Customer mail labels", "Transactional email types", "Mail label catalogue", "Customer notification events", "Имейл етикети", "Видове клиентски имейли"]
tags: [marketing, omnichannel, email, notifications, transactional, labels]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[marketing-omnichannel-mails-list]]. See the hub for related aspects (editor modal, toggles & gating, variables, abandoned-cart, customisation limits).

# Email notifications — mail labels

## Purpose

This page catalogues the **fixed set of platform mail labels** that drive transactional / system emails to customers. Each `label` is hard-wired to a platform event (order placed, password reset, etc.) and identifies the row in the **Email notifications** list. The merchant **cannot add new labels** — they're CloudCart-defined; new platform mail types are a code change.

## Where to find it

Each label appears as one row in the list at `/admin/marketing/omnichannel/mails/list`. Sidebar → **Marketing** → **Channels** → **Email notifications**.

## What the merchant can do here

For every label below, the merchant can open its row to customise **Name**, **Subject**, **HTML body**, and (implicitly) the `template_json` shape — see [[omnichannel-mails-editor-modal]]. The label itself is read-only.

## Settings & fields

### Mail label catalogue

The rows a new store's list holds, with their default names (the **Name** is editable per store in [[omnichannel-mails-editor-modal]]; apps such as Aftercare, Gift cards, Subscriptions and Membership add their own rows when installed):

| Label | Default name (EN / BG) | Trigger event |
|-------|------------------------|---------------|
| `welcome` | Welcome customer / Добре дошъл в сайта | New customer account created |
| `email_confirmation` | Confirm customer email / Потвърждаване на имейла | Account created; ask the customer to verify their email |
| `subscriber_email_confirmation` | Confirm subscriber email / Потвърждаване на имейл за абонамент | A subscriber confirms their email |
| `password_change` | Change customer password / Смяна на потребителска парола | Customer changed their password |
| `send_password_reset_link` | Password reset link / Забравена парола | Customer requested a password reset |
| `order_add` | New order / Нова поръчка | Order confirmation for every payment method except the three below — see [[omnichannel-mails-order-confirmation]] |
| `order_payment_via_bwt` | Order placed with Bankwire payment / Нова поръчка с банков превод | Order confirmation for bank transfer (with the bank details) |
| `order_payment_via_cod` | Order placed with COD payment / Нова поръчка с наложен платеж | Order confirmation for cash on delivery |
| `order_payment_via_voucher` | Order placed with voucher payment / Нова поръчка с ваучер | Order confirmation for voucher payment |
| `order_product_add` | New product added to an order / Добавен е нов продукт към поръчка | Product added to an order |
| `order_product_fulfil` | Order fulfilled / Поръчката е изпратена | The **shipment email**: products of the order fulfilled (Greek default name *Εκπληρώθηκε η παραγγελία σας*) |
| `order_status_change` | Order status changed / Промяна в статуса на поръчката | Order status changed; one mail shared by every status |
| `order_payment_error` | Error with the payment / Проблем с плащането | A payment failed for this order |
| `send_order_files_download_link` | Send a download link for digital files / Поръчка на дигитален продукт | Digital-products download link |
| `send_invoice` | Invoice / Фактура | Invoice attached / sent |
| `send_credit_notify` | Credit note / Кредитно известие | Credit note sent |
| `proforma_invoice` | Proforma invoice / Проформа фактура | Proforma invoice for a bank transfer order — see [[proforma-invoice]] |
| `manual_order` | Order confirmation / Потвърждаване на поръчка | Order created from the admin panel |
| `abandoned_restore_link` | Reminder for an abandoned order / Незавършена поръчка | Abandoned-cart recovery link — see [[omnichannel-mails-abandoned-cart]] |
| `cc2fa_email` | CloudCart two-factor authentication with a code / Двуфакторно удостоверяване в CloudCart с код | Customer two-factor code |
| `wallet_topup`, `wallet_adjusted`, `wallet_expiring` | Wallet top up / Зареждане на виртуален портфейл; Virtual Wallet Adjustment / Корекция на виртуален портфейл; Wallet Funds Expiring / Изтичащи средства в портфейла | Virtual Wallet events |

**Defined but never sent:** `order_payment_status_change`, `order_payment_add`, `order_product_remove`, `account_banned`, `account_ban_lifted`, `remove_account_request`, `email_confirmed`, `order_leasing` (leasing orders are confirmed with `order_add`) and `rate_orders_products` have variable lists but no code path sends them to the customer. Stores ask for reviews by campaign, see [[apps-product-review-campaign-link]].

**Store alerts, not customer mails:** `contact` (*Contact request* / *Запитване от клиент*), `product_out_of_stock`, `product_quantity_low`, `customer_newsletter_subscribe`, `customer_newsletter_unsubscribe`, `file_download`, `order_payment_status_change` (*Променен статус на плащане*) and the forced-on `email_confirmation`, `two_factor_action`, `alert_notification` go to the store's email and are switched on [[settings-admin-notifications]].

A label found both on this list and on the administrators' notifications table (for example `order_add`, `order_status_change`, `email_confirmation`) names two separate emails: each has its own template and its own switch, the customer one here and the store one on [[settings-admin-notifications]], and switching one off leaves the other as it is.

### Email on a payment

No customer email is tied to a payment as such. When a payment is marked paid and the order's status changes, the customer gets the status-change email (`order_status_change`) if the order's Notify-customer flag and that mail's **Active** switch allow it; an online payment's order confirmation is `order_add`.

## Business rules

### Label is the dispatcher key

Every event firing a customer email passes its `label` (e.g., `order_add`) into the send pipeline. The platform looks up the merchant's `Mail` row by `(site_id, label)`, picks the template's version in the store's language (the English version when there is none; never the recipient's or the admin's language), and renders. **Label collisions are impossible** — each label is unique per store.

### Recipient is fixed per label

- Order-prefixed labels (`order_*`, `send_invoice`, `send_credit_notify`, `proforma_invoice`, `manual_order`, `send_order_files_download_link`) → the order's customer.
- Account labels (`welcome`, `email_confirmation`, `password_change`, `send_password_reset_link`, `cc2fa_email`) → the [[customer]] account.
- `abandoned_restore_link` → the cart's customer OR the email-channel [[subscriber]] linked to the cart.
- `subscriber_email_confirmation` → the subscriber.

`product_review_added` ("New review added") is **not** a customer email: it is an admin alert to the store's email, see [[apps-product-review-internals]].

The merchant cannot override the recipient or add CC / BCC — see [[omnichannel-mails-customisation-limits]].

### Trigger sources per label group

- `order_*`, `send_invoice`, `send_credit_notify` → [[orders-details]] workflows + [[orders-status-change]]. Note `order_status_change` is a single mail shared by every status — there is no per-status variant.
- `manual_order` → admin-created order with online payment awaiting customer click — see [[orders-notify-customer]].
- `abandoned_restore_link` → the platform-level abandoned-cart job — see [[omnichannel-mails-abandoned-cart]].
- `welcome` / `email_confirmation` / `password_change` / `send_password_reset_link` → customer-account flows on the storefront.

### Each label has its own allowed-variable list

The variable allow-list is per-label, served by `GET /admin/api/core/marketing/customer-mails/{id}/variables`. `welcome` allows account variables but not order variables; `order_*` labels allow order variables but not subscriber variables. See [[omnichannel-mails-variables]] for the full mechanics.

## Related

- [[marketing-omnichannel-mails-list]] — hub.
- [[customer]] — recipient entity for most labels.
- [[subscriber]] — recipient entity for `abandoned_restore_link` and `subscriber_email_confirmation`.
- [[order]] — data source for order-prefixed labels.
- [[cart]] — data source for `abandoned_restore_link`.
- [[orders-details]] / [[orders-status-change]] / [[orders-invoice]] / [[orders-credit]] / [[orders-payment-manual]] — the workflows that re-fire labelled mails.
- [[orders-notify-customer]] — the per-order `notify_customer` flag gating `order_status_change`.
- [[settings-admin-notifications]] — the store-alert labels.

## Open questions

_None._
