---
type: concept
aliases: ["Which account sends which email", "Sending accounts", "Shared sending account", "noreply@cloudcart.com", "Transactional or promotional email", "Email delivery record", "Notification email status", "От кой адрес се изпращат имейлите", "Shopper did not get the order email"]
tags: [notifications, email, elastic-email, sending, transactional, concepts]
created: 2026-11-18
updated: 2026-12-11
source_count: 2
---

> Part of [[notification-delivery]]. See the hub for the other aspects (event spine, retry, admin alerts, email inventory, suppression).

# Notification delivery — sending accounts, sender and delivery record

## Definition

Every email the platform sends leaves through **Elastic Email**, CloudCart's email provider, or through the store's own mail server when the [[apps-smtp|SMTP app]] is active. Which Elastic Email account carries a message depends only on the **kind of email**, not on the plan, the domain or the Email channel. This page says which account, which sender, how the message is marked at the provider (transactional or promotional), and what record of delivery comes back.

## Scope

The provider's own rules for unsubscribed, bounced and complaint addresses are on [[notification-delivery-provider-suppression]]; campaign sending is on [[marketing-channels-email]].

## Which account sends what

| Kind of email | Sent through | From / Reply-To |
|---|---|---|
| Notifications to shoppers (order confirmation, status change, invoice, password reset and the rest of [[notification-delivery-email-inventory]]) | CloudCart's **shared notification account**, one for all stores | From `noreply@cloudcart.com` with the store's name; Reply-To the store's email |
| Notifications to the store's administrators (new order, low stock, alerts — [[notification-delivery-admin-alerts]]) | A second shared CloudCart account, one for all stores | From and Reply-To `noreply@cloudcart.com`, name CloudCart; the Contact request email carries the visitor's name and replies go to the visitor's email ([[contacts]]) |
| Sign-in and two-factor codes (to shoppers and to administrators, the e-mailed admin sign-in code included) | A third shared CloudCart account, always, even with the SMTP app active | From `noreply@cloudcart.com`; to an administrator the name is CloudCart and Reply-To `auth@cloudcart.com`, to a shopper the store's name and email |
| Campaign emails and the subscriber confirmation email | The **store's own account** at the provider, created when the Email channel is set up ([[email-channel-elastic-email-account]]) | The sender address chosen in the channel setup, the store's name |
| A campaign's **Send example email** (demo) | The shared notification account (the SMTP app's server when active) | From `noreply@cloudcart.com`, or the store's email through the SMTP app; Reply-To the store's email |
| Bulk e-mails to customers sent through the Admin API | The second shared account (the SMTP app's server when active) | From `noreply@cloudcart.com`; Reply-To the store's email |
| CloudCart's own emails to the merchant (invoices, billing and account notices) | The same account as notifications to shoppers; offer emails and the partner and expert programme emails go through the second shared account | From `noreply@cloudcart.com` |

Rules that follow from this:

- **Only the SMTP app changes the route of notifications.** When it is active and fully filled in, notifications to shoppers and administrators, campaign example sends and bulk Admin API e-mails go through the store's own mail server and Elastic Email plays no part in them ([[apps-smtp]]). Notifications to shoppers then come From the store's email; notifications to administrators keep CloudCart's sender. Nothing else moves them: a verified sending domain and a connected Email channel affect campaigns only.
- **The shared accounts are shared by every store.** What Elastic Email records about a recipient address in the shared notification account applies to notification email from all stores — see [[notification-delivery-provider-suppression]].
- **A store's own account is separate.** A broken Email channel does not stop order notifications, and a healthy one says nothing about them.

## Transactional or promotional

Elastic Email treats a message as transactional or as promotional (marketing) according to a mark the sender sets on each message.

- **Since 06.10.2026** every email sent through the shared accounts is marked **transactional**, except three kinds marked promotional: the abandoned-cart reminder (`abandoned_restore_link`), bulk e-mails to customers sent through the Admin API, and CloudCart's own promotional emails to merchants.
- **Before 06.10.2026** nothing was marked transactional: every notification, order confirmations included, reached the provider as promotional.
- **Campaign emails** are never marked transactional.

The platform adds no unsubscribe link and no unsubscribe header of its own to a notification; what the provider adds, and what the mark changes for an unsubscribed address, is on [[notification-delivery-provider-suppression]].

## The delivery record

For every notification sent through a shared account the platform keeps a record: store, recipient, reply address, subject, content, time and a status. It starts as **Sent** and is updated when Elastic Email reports an event for that message: **Delivered**, **Opened**, **Clicked**, **Unsubscribed**, **Error** (a bounce or a refusal by the provider) or **AbuseReport** (a spam complaint).

- **The merchant has no screen for it.** The admin panel lists no sent notifications and no delivery status; CloudCart support can read the record for a store.
- **A notification sent through the SMTP app leaves no such record** and brings back no provider event: its delivery, bounces and complaints are known only to the store's mail server, and the subscriber flags below are not changed by them.
- Campaign emails have their own log, visible to the merchant — [[email-channel-webhook-feedback]].

## What a provider event changes in the store

An event on a **notification** also updates the store's [[subscriber]] with that email address, if one exists:

| Event | Effect on the subscriber's Email channel |
|---|---|
| Opened, Clicked | **Verified** becomes Yes |
| Unsubscribed | **Unsubscribed** becomes Yes |
| Error, AbuseReport | **Bounced** becomes Yes |

So a failed order confirmation can take an address out of the store's campaigns: campaigns skip a channel that is Unsubscribed or Bounced ([[email-channel-send-pipeline]]). Any Error counts, a temporary one too. The merchant sees and can change these flags on the subscriber's channel — [[subscribers-channels]]. The customer record and its marketing flag are not touched.

## A shopper did not get a notification: what to check

1. The mail's **Active** switch and the store-wide switch — [[notification-delivery-email-inventory]].
2. The order's **Notify customer** flag for status mails — [[notification-delivery-suppression]].
3. The plan: without the `test_mail` plan feature, notifications go only to the store's own email address ([[orders-abandoned-plan-gates]]).
4. The delivery record (through CloudCart support): no record means nothing was sent; **Error** means the provider or the recipient's mail server refused it.
5. The recipient's status at the provider — [[notification-delivery-provider-suppression]].
6. Status Sent or Opened: the message was accepted by the recipient's mail server; the spam folder is the recipient's side.

## Contrasts

- **Reply-To vs. From**: a shopper's reply reaches the store's email although the message comes From `noreply@cloudcart.com`. The Reply-To of a shopper notification comes from the store's email in Store Details ([[settings-general-store-details]]); no notification template has a sender or Reply-To field of its own.

## Where it applies

- [[marketing-omnichannel-mails-list]] — the notification templates sent this way.
- [[apps-smtp]] — the only setting that moves notifications off the shared accounts.
- [[marketing-channels-email]] — the store's own account, campaigns only.

## Related

- [[notification-delivery]] — hub.
- [[notification-delivery-provider-suppression]] — Elastic Email's statuses and what they block.
- [[notification-delivery-email-inventory]] — the notification list and its switches.
- [[email-channel-elastic-email-account]] — the store's own account.
- [[email-channel-webhook-feedback]] — events for campaign emails.
- [[subscribers-channels]] — the flags the events set.

## Open Questions

- Whether the three shared accounts are sub-accounts of one Elastic Email account or unrelated accounts is not visible in the platform: it is account configuration at the provider.
