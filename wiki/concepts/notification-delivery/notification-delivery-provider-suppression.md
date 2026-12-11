---
type: concept
aliases: ["Elastic Email suppression", "Provider suppression list", "Unsubscribed at the email provider", "Recipient status Unsubscribed", "Recipient status Bounced", "Manage Notifications link", "Order email rejected Unsubscribed", "Hard bounce and soft bounce", "Отписан адрес не получава имейл за поръчка"]
tags: [notifications, email, elastic-email, suppression, unsubscribe, bounce, concepts]
created: 2026-11-18
updated: 2026-12-11
source_count: 9
---

> Part of [[notification-delivery]]. See the hub for the other aspects (event spine, retry, admin alerts, email inventory, sending accounts).

# Notification delivery — the email provider's suppression (Elastic Email)

## Definition

Elastic Email, the provider behind CloudCart's email, keeps a **status for every recipient address in each sending account**. An address in a blocking status gets no email from that account: the provider refuses the message before any delivery attempt. These are **Elastic Email's rules**, each with the page of its documentation; the accounts are on [[notification-delivery-email-accounts]].

## Scope

The provider's statuses, how they arise and reach, order emails, lifting, bounces. The store's own flags (Unsubscribed, Bounced, Accepts marketing) are a different layer — [[subscriber-deliverability]].

## The statuses (Elastic Email's)

Source: `https://help.elasticemail.com/en/articles/2300589-what-are-the-contact-statuses` (read 18.11.2026).

| Status | Meaning | Receives email |
|---|---|---|
| Active, Engaged | No history, or opened / clicked in the last six months | Yes |
| Transactional | Chose to receive only transactional email | Only messages marked transactional |
| Unsubscribed | "Has unsubscribed from all emails" | No |
| Invalid (called Bounced in the API) | A message to it hard-bounced | No |
| Complaint (called Abuse in the API) | Reported a message as unsolicited | No |
| Inactive, Not Confirmed | Paused by the account owner; did not confirm a double opt-in | No |
| Stale | Not opening for a long time, when the account uses contact pruning | Transactional only |

Addresses in Invalid, Unsubscribed, Complaint and Inactive form the account's **Suppressions list** (`https://help.elasticemail.com/en/articles/16180114-how-to-use-the-suppressions-list-in-elastic-email`).

## How an address becomes Unsubscribed or Complaint

- **The provider's link.** Elastic Email adds an unsubscribe link to every email by itself, mail sent through its API included; in a transactional email the link reads **"Manage Notifications"** instead of "Unsubscribe" (`https://help.elasticemail.com/en/articles/4808492-unsubscribe-settings`). The platform's notification templates hold no unsubscribe link of their own.
- **The mailbox's own "Unsubscribe" button.** It comes from an unsubscribe header Elastic Email adds to promotional email when the account has that setting on; the same page says the header is not sent on transactional email.
- **A spam report**, in the mail program or by choosing "I did not ask to receive this email" on the unsubscribe page, gives the status Complaint (`https://help.elasticemail.com/en/articles/2300675-what-are-abuse-reports`).

Until 06.10.2026 every CloudCart notification reached the provider as promotional, so order emails carried the provider's "Unsubscribe" link (and the mailbox button, where the header setting was on). A shopper who used either became Unsubscribed in the shared account.

## How far a status reaches

- **Not per list, per account.** Unsubscribed covers all email from that account.
- **For notifications the account is shared by all stores.** An address Unsubscribed, Invalid or Complaint in the shared notification account gets no notification from any CloudCart store: an unsubscribe made from one store's email also stops order confirmations from another store.
- **Campaigns are per store.** Each store's campaigns use that store's own account, with its own statuses.

## Does it stop order confirmations

Yes. A store-side unsubscribe (the subscriber's flags, the customer's marketing flag) never stops a notification — [[notification-delivery-suppression]]. The provider's status does:

- Since 06.10.2026 notifications are marked transactional, so that they reach shoppers who opted out of marketing only. That brings them to addresses in status **Transactional** and **Stale**.
- It does not bring them to an address that is **Unsubscribed**, **Invalid** or **Complaint**. Elastic Email's documentation gives no exception for transactional email in these statuses, and CloudCart's team confirms that such an address receives no email from the account, order confirmations included.
- The message is refused at once: the provider makes no delivery attempt (`https://help.elasticemail.com/en/articles/2300646-email-delivery-statuses`), the notification's delivery record turns to **Error**, and nothing reaches the recipient, not even the spam folder.

## Lifting a status

- **The merchant cannot do it in the admin panel.** The **Unsubscribed** and **Bounced** switches on a subscriber's channel ([[subscribers-channels]]) are the store's own flags. Changing them, a new subscribe-form submission, or the shopper's re-subscription on the store's subscription page changes nothing at the provider: the platform never sends a status change to Elastic Email.
- **Removing the address from the account's Suppressions list** clears **Bounced**, **Unsubscribed** and **Complaint** alike: the address's suppression entry and its contact record are both removed, and the next email goes out as to a new recipient (checked by CloudCart through the provider's API on 11.12.2026), without the re-subscription through Elastic Email's form that its help article describes (`https://help.elasticemail.com/en/articles/4891044-resubscribing-your-contact`).
- **Invalid** can be reactivated by removing that one address from the Suppressions list (Suppressions page above).
- **CloudCart support** can look up an address's status and its date in each shared account, see whether a given email (a sign-in code, for example) was sent to the address, the minute it was sent and whether it was opened, and lift a block at the request of the address's owner.
- **Each shared account keeps its own statuses.** An address can be healthy in the shopper-notification account and in the account for mail to store administrators, and still be blocked in the account that sends sign-in and two-factor codes, or the reverse ([[notification-delivery-email-accounts]]). A Bounced address there gets no sign-in code until the block is lifted.
- **Meanwhile** the merchant reaches the shopper by phone or another address. A store that sends notifications through its own mail server ([[apps-smtp]]) does not pass through Elastic Email at all, so these statuses do not apply to its notifications.

## Bounces

Elastic Email's side (`https://help.elasticemail.com/en/articles/2300650-what-are-the-bounce-error-categories-and-filters`, `https://help.elasticemail.com/en/articles/9444011-defining-email-bounce-and-its-types`):

- **Soft bounce**: a temporary refusal by the recipient's mail server. Elastic Email retries by itself for up to 48 hours.
- **Hard bounce**: a permanent refusal, most often a mailbox that does not exist. Not retried; the address becomes Invalid and later messages to it are refused.

The platform's side:

- **Notifications**: the platform does not resend. The delivery record turns to Error and the store's subscriber with that address gets **Bounced** = Yes, for a temporary error too ([[notification-delivery-email-accounts]]).
- **Campaigns**: the provider's error category decides between **Hard bounced** (the subscriber is flagged) and **Bounced** (not flagged) — [[email-channel-webhook-feedback]].

## Contrasts

- **Store flag vs. provider status**: the merchant sees and edits the first; the second lives at Elastic Email and wins.

## Where it applies

- [[notification-delivery-email-accounts]] — the accounts these statuses live in.
- [[marketing-channels-email]] — the store's own account for campaigns.
- [[subscriber-deliverability]] — the store-side flags.

## Related

- [[notification-delivery]] — hub.
- [[notification-delivery-suppression]] — store-side suppression.
- [[email-channel-webhook-feedback]] — events for campaign emails.

## Open Questions

- Elastic Email's documentation does not say in so many words that a message marked transactional is refused for an Unsubscribed address; the statement rests on its definition of the status and on the team's confirmation.
- Whether a status recorded in one account (a store's own, or one shared account) carries over to another account of the same owner is not stated in Elastic Email's documentation.
