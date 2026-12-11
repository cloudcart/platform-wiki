---
type: entity
aliases: ["Transactional email template", "Mail template", "Customer notification template", "Per-event email", "Транзакционен имейл шаблон"]
tags: [marketing, email, templates, transactional, entity]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[email-template]]. See the hub for the other aspects (campaign authoring, merge variables, channel delivery).

# Email Template — transactional family

## Identity

A **transactional Email Template** is the per-event customer email the platform sends automatically when something happens to an order or account — Order confirmation, Order status changed, Abandoned cart restore link, Welcome, Password reset, Invoice attached, and so on. There is exactly **one transactional template per platform event**, and the set of events is **fixed in code**: the merchant CANNOT add new transactional template types, only edit the wording and layout of the ones CloudCart defines (the full set is roughly 30 labels).

Transactional templates are managed on [[marketing-omnichannel-mails-list]] (Sidebar → Marketing → Channels → Email notifications) but are edited in the same Unlayer drag-and-drop editor that campaign templates use — see [[email-template-campaign-authoring]] for the editor itself.

Each transactional template has a **per-event allowed-variable list** (e.g., `{$customer_first_name}`, `{$order_id}`, `{$tracking_link}`) that the platform substitutes against the actual recipient's data at send time. The full merge-tag mechanics live on [[email-template-variables]].

## Aliases

- **Transactional email template** — the canonical term for the per-event family.
- **Mail template** — alternative phrasing tied to this list (the underlying Vue model is literally `Mail` + `MailLanguage`).
- **Customer notification template** — phrasing on the Email-notifications screen.
- **Транзакционен имейл шаблон** — Bulgarian phrasing for this family.

## Key Attributes

| Attribute | What the merchant controls | Notes |
|-----------|----------------------------|-------|
| **Label** | n/a (platform-defined) | The event key — e.g., `welcome`, `order_add`, `order_status_change`, `abandoned_restore_link`, `send_invoice`, `password_change`. The full ~30-label set is fixed in code; merchants cannot add new ones. |
| **Name** (`name`) | Free-text | The label the merchant sees in the list (e.g., *"Order confirmation"*). Capped at `max:191` chars. |
| **Subject** (`subject`) | Free-text per-language | The email subject line. May reference merge variables from the allowed list (e.g., *"Order #{$order_id} confirmed"*). Some events have **required subject variables** (order-related events require `{$order_id}`). Capped at `max:191`. |
| **HTML body** (`message_html`) | Edited in the Unlayer editor | The rendered HTML the customer receives. Stored alongside `template_json` for re-editing. |
| **Active flag** (`active`) | Per-template (the **Active** switch of its row on the Email notifications list) | When `active = 0`, this event's email is not sent; others still fire. This is what stops an event email; the page-level global toggle does not (below). |
| **Language** (`MailLanguage` row) | Per language the store supports | Each transactional template keeps one version per language. The list, the editor and every send use the version in the store's language (the storefront language), falling back to the English version when that language has none. The admin's own language and the shopper's language play no part. |
| **Last edited** (`last_edited`) | n/a (auto-bumped on save) | Drives the **Last edited** column on [[marketing-omnichannel-mails-list]]. |

Transactional templates are stored in the `mails` + `mails_language` tables.

### The `customer_email_notifications` switch stops less than its label says

The shared customer-mail helper checks the global switch only for a send that asks for the check. The customer emails sent through it on events (order confirmation and status changes, the digital download-link email, password reset, email confirmation and the like) do not ask, so they follow only their template's own **Active** flag; the switch does not silence them ([[omnichannel-mails-toggles-gating]]). To silence one event, set that template's `active = 0`.

### Transactional sends bypass the campaign anti-spam policy

Transactional sends are NOT subject to [[marketing-campaigns-policy]] (the anti-spam gate applies to campaign sends only). A customer removed from a campaign for an abuse complaint, or flagged Unsubscribed or Bounced in the store, is still sent transactional mail: those flags gate campaigns only. What does stop transactional mail to an address is its status at the email provider (Unsubscribed, Invalid, Complaint) in CloudCart's shared sending account — see [[notification-delivery-provider-suppression]].

## Where it appears

- [[marketing-omnichannel-mails-list]] — the master list of transactional Email Templates (Sidebar → Marketing → Channels → Email notifications). Includes the global *Send notifications to customers* on/off toggle.
- [[settings-invoicing]] — the `send_invoice` transactional template is emailed with each invoice PDF attachment.
- [[orders-invoice]] — the invoice-attached email uses the `send_invoice` template.
- [[checkout-flow]] — produces the order-related events that fire transactional templates.
- [[abandoned-cart-recovery]] — the concept that the `abandoned_restore_link` transactional template powers (the leaver receives it when they are a subscriber rather than a registered customer).

## Related

- [[email-template]] — hub.
- [[order]] — many transactional templates fire on Order events; they reference the order via merge variables — see [[email-template-variables]].
- [[customer]] — the recipient of most transactional templates.
- [[notification-delivery-email-accounts]] — the shared account and sender these templates go out through.
- [[marketing-channels-email]] — the Email channel; it delivers campaigns, not these templates.
- [[settings-invoicing]] — controls the invoice email that uses `send_invoice`.

## Open Questions

No outstanding questions.
