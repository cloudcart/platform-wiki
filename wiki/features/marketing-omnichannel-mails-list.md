---
type: feature
nav_path: "Marketing → Channels → Email notifications"
route_name: marketing-mails-list
route_path: /admin/marketing/omnichannel/mails/list
aliases: ["Email notifications", "Customer emails", "Transactional emails", "Customer mails", "Имейл известия", "Транзакционни имейли", "Имейли към клиенти"]
tags: [marketing, omnichannel, email, notifications, transactional]
plan_gates: ["change_email_notifications", "abandoned_orders"]
created: 2026-05-21
updated: 2026-12-11
source_count: 5
---

# Email notifications

## Purpose

The **Email notifications** screen is where the merchant edits the **transactional / system emails** that CloudCart sends to **customers** on platform events — *"Welcome"*, *"Order confirmation"*, *"Order status changed"*, *"Payment received"*, *"Abandoned cart restore link"*, *"Password reset"*, *"Email confirmation"*, and many others. There is no back-in-stock email here: that one is a campaign ([[products-missing-product]]). These are the **per-event customer-facing emails**, distinct from the **promotional campaigns** the merchant builds under [[marketing-campaigns]]: campaigns are merchant-authored marketing blasts targeting subscribers; mails are platform-authored event responses with merchant-customisable templates.

Per template, the merchant edits the **Name**, **Subject**, and **HTML body** with a per-label allow-list of variables (`{$customer_first_name}`, `{$order_id}`, `{$total}`, `{$tracking_link}`, etc.). A **global on/off switch** at the top (*Send notifications to customers*) applies only to the sends that ask for it; order, status, shipment, invoice, account and abandoned-cart mails are stopped by their own **Active** switch instead — see [[omnichannel-mails-toggles-gating]]. **Last edited** timestamps surface in the list.

This is one of two screens reached from **Channels** in the sidebar — its sibling is the channels-setup hub (Email / SMS / Viber / Web Push providers).

## Where to find it

Sidebar → **Marketing** → **Channels** → **Email notifications**.

Route: `/admin/marketing/omnichannel/mails/list`, component `MarketingMailsListPage`; the sidebar link opens it. The legacy Smarty list was removed on 2026-10-21.

The page header reads **"Email notifications"** (BG: **"Имейл известия"**) with an envelope icon.

## What the merchant can do here

- See all transactional mail templates in a table: **Name**, **Subject**, **Source**, **Last edited**, **Active** (a per-mail switch, disabled on locked mails). No pagination.
- Toggle the global switch **"Send notifications to customers"** in the page header; what it stops is narrower than its name — see [[omnichannel-mails-toggles-gating]].
- Click a row's Name cell to open the **template editor modal** — see [[omnichannel-mails-editor-modal]] for the editor anatomy and Unlayer designer details.

## Settings & fields

| Field | Setting key | Default | Effect when OFF |
|-------|-------------|---------|-----------------|
| **Send notifications to customers** | `customer_email_notifications` | `yes` | Store-wide switch; only sends that ask for it check it, and the event emails (orders, statuses, account, abandoned cart) do not. See [[omnichannel-mails-toggles-gating]]. |

A second backend-only setting controls rendering format:

| Field | Setting key | Values | Default |
|-------|-------------|--------|---------|
| Email body format | `customer_email_notification_type` | `plain` / `html` | `plain` |

The default `plain` makes HTML templates render as literal tags in the recipient's inbox. Almost every store wants `html`. See [[omnichannel-mails-customisation-limits]].

Each row corresponds to one **mail label** (e.g., `order_add`, `abandoned_restore_link`, `welcome`). The full label catalogue + trigger events is on [[omnichannel-mails-labels]].

## Sub-pages (in this cluster)

Drill into the aspect page that matches the question:

- [[omnichannel-mails-labels]] — the fixed catalogue of platform mail labels (`welcome`, `order_add`, `abandoned_restore_link`, etc.) and what triggers each.
- [[omnichannel-mails-editor-modal]] — the shared editor (Unlayer designer, variables legend, Send example).
- [[omnichannel-mails-order-confirmation]] — the four order-confirmation templates by payment method, the VAT line, the `{$product_list}` block (captions, brand line, colours), the language sent.
- [[omnichannel-mails-toggles-gating]] — global `customer_email_notifications` toggle + per-mail Active switch + locked (forced-on) mails.
- [[omnichannel-mails-variables]] — per-label `allowed_vars` / `allowed_subject_vars` / `required_subject_vars` allow-lists, server-side filtering, variable-insertion via the legend.
- [[omnichannel-mails-abandoned-cart]] — the `abandoned_restore_link` recovery subsystem; `AbandonedCartSend` job on the `system` queue; `abandoned_remainder` + `abandoned_remainder_interval` settings; `abandoned_orders` plan gate.
- [[omnichannel-mails-customisation-limits]] — what the merchant CAN / CANNOT edit; per-locale `MailLanguage` rows; `customer_email_notification_type` (plain vs HTML); re-firing workflows on existing orders.

## Business rules

### Customer mails vs Campaign emails

The single biggest source of confusion in this area. Two separate systems, one shared editor component:

| | Customer Mails (this page) | Campaign Emails ([[marketing-campaigns]]) |
|---|----|----|
| Trigger | Platform event | Merchant-built campaign |
| Recipient | Specific customer | Subscriber segment |
| Channel routing | Always Email | Email / SMS / Viber / Web push |
| Setup gate | None — works out of the box | Anti-spam policy + channel activation |
| Templates | Fixed list of platform events | Free-form merchant-authored |
| Variables | Fixed allow-list per event | Includes dynamic-discount + segment variables |

Both use the same editor.

The wallet mails ([[virtual-wallet-emails]]) and, once the app is installed, the gift card mails ([[apps-gift-card-emails]]) are edited here too.

### Two layers of gating apply at send time

1. The global `customer_email_notifications` setting, applied only where the send asks for it.
2. The per-mail **Active** switch on the list — except on locked mails, which always send.

See [[omnichannel-mails-toggles-gating]] for the mechanics.

### Per-locale templates with fallback

Each `Mail` has one `MailLanguage` row per store language. Editing is per-locale; the platform falls back to `config('app.fallback_locale')` if the current locale row is missing. See [[omnichannel-mails-customisation-limits]].

### `last_edited` timestamp bumps on every save

Every save of a template sets the **Last edited** date the list shows.

## Recommended merchant use

- **Localise + brand the high-traffic templates first.** `order_add`, `order_status_change`, `abandoned_restore_link` — these are seen most.
- **Tune the abandoned-cart email.** Subject line drives open rate, which drives recovery revenue. See [[omnichannel-mails-abandoned-cart]].
- **The global switch does not silence the event emails.** Order, status, password and account emails are stopped only by their own template's Active switch ([[omnichannel-mails-toggles-gating]]).
- **Flip `customer_email_notification_type` to `html`** if templates use HTML tables and arrive with literal tag text.

## Related

- [[marketing]] — parent hub.
- [[marketing-campaigns]] — promotional campaigns (the merchant-authored counterpart).
- [[marketing-campaigns-policy]] — anti-spam policy that gates campaigns but NOT this page.
- [[marketing-dashboard]] — marketing analytics (covers campaign emails, not these transactional ones).
- [[order-status-workflow]] / [[orders-status-change]] — order-status transitions fire most of these mails.
- [[checkout-flow]] — `order_add` and `abandoned_restore_link` are dispatched here.
- [[cart-vs-order-lifecycle]] — abandoned-cart concept the recovery mail depends on.
- [[notification-delivery]] — platform-wide outbound notification mechanism.
- [[settings-statuses]] — order statuses that trigger `order_status_change`.
- [[settings-payment-providers]] — payment providers whose status changes trigger `order_payment_status_change`.
- [[settings-general]] — `site_email` as the default sender.
- [[email-template]] — Email template entity.
- [[customer]] — recipient entity.
- [[subscriber]] — recipient entity for abandoned-cart when not a customer.
- [[order]] — data source for order-related mails.
- [[cart]] — data source for abandoned-cart recovery.

## Plan gates

This feature is gated by these plan-features (see [[plan-gates]], [[plan-vs-feature-pack]], [[plan-features]]):

| Mapping | Shape | What it controls |
|---|---|---|
| `change_email_notifications` | Access | Lower plans can see the list but cannot **edit** templates — the route `marketing/omnichannel/mails/edit/%` is gated. Defaults still send on lower plans; only customisation is blocked. |
| `abandoned_orders` | Access | Gates the **abandoned-cart recovery** subsystem at the `abandoned` route. The `AbandonedCartSend` job auto-destroys (`EXECUTE_DESTROY`) on plans without this feature. See [[omnichannel-mails-abandoned-cart]]. |

The global `customer_email_notifications` toggle is **independent** of these plan gates; it stops only the sends that ask for it ([[omnichannel-mails-toggles-gating]]).

## Open questions


None.
