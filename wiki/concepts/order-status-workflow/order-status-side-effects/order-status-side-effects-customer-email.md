---
type: concept
nav_path: "Concept → Order status workflow → Side-effects → Customer email & gateway suppression"
aliases: ["Status change notifications", "Customer did not get status email", "Paid email never went out", "notify_customer", "customer_email_notifications", "Silence emails for one status", "Digital files email", "Gateway callback suppression", "Имейл при смяна на статус", "Клиентът не получи имейл за платена поръчка"]
tags: [orders, statuses, side-effects, notifications, payments, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-18
source_count: 5
---

> Part of [[order-status-workflow]] — split from [[order-status-side-effects]], which keeps the cascade order and the custom-status participation.

# Order status — side-effects: customer email and gateway suppression

## Definition

Whether a status change emails the customer — the two switches that must both allow it, why there is no per-status control, how the queue delay shapes what the email shows, the digital-files exception — and why a routine online payment produces no email, webhook or history row at all.

## Scope

Covered: the two customer-notification switches (and why the store-wide switch is not one); queue timing; the digital-files exception; gateway-callback suppression of the post block.

Not covered here: the cascade order itself and custom-status participation — see [[order-status-side-effects]]; the extra rules of the negative statuses — see [[order-status-negative-semantics]].

## Contrasts

- **`notify_customer = 0` suppression vs digital-files exception** — suppression silences the status-change email but does NOT block the digital-files download-link email for paid orders containing digital products.
- **Admin-triggered change vs gateway callback** — an admin / API change runs the whole cascade. A routine gateway `pending → paid` on the payment-return or payment-webhook path runs only the first half.

## Where it applies

### Customer notification — the two real switches

There is **one** status-change email template shared by every status — it is not per-status, and the status editor on [[settings-statuses]] has nothing but a name field. The email goes out only when both of these allow it:

1. The order's **`notify_customer`** flag is on (default at placement; toggled per order via [[orders-notify-customer]]).
2. The status-change mail template is **active** in the customer-mail list ([[marketing-omnichannel-mails-list]]).

The store-wide **`customer_email_notifications`** switch (*Send notifications to customers*) does not stop it: the switch is checked only for sends that ask for it, and this one does not.

Because there is no per-status control, "silence emails for this one status" is not a thing the merchant can configure. To run a large bulk change quietly, the options are: pre-flip `notify_customer` off on the selected orders, or deactivate the status-change template for the duration.

**Queue timing matters.** The email is queued with a ~10 second delay and carries only the order's identifier — the template is rendered when the job runs, from whatever the order looks like **then**. Two status changes inside that window therefore produce **two emails that both show the final status**.

**Digital-files exception**: for `paid` / `completed` orders containing digital products, the platform still queues the digital-files download-link email even when `notify_customer = 0` — the customer paid for those files and must receive them regardless of the suppression toggle.

### Gateway callbacks suppress the post block

On the payment-return and payment-webhook routes the post block (webhook + customer email + history rows) is deliberately **not** run, because the order's arrival was already announced by `order.created`. Two exceptions still get it: a **cancellation** (a declined or timed-out payment counts, as it leaves the order `cancelled`), and a **recovery** (a negative status moving back to `paid` / `authorized` / `completed`, so partners see the correction).

The practical consequence: a routine online payment that flips the order `pending → paid` produces **no customer email, no `order.updated`, and no history row**. Merchants regularly report this as *"the paid email never went out"* or *"my ERP never saw the order go paid"* — it is the designed behaviour, not a delivery failure. The storefront's checkout-submit route suppresses the same block for the same reason.

Stock, invoice / receipt numbers, income recomputation, discount recount, authorisation release and the auto-created return all still run on those paths.

## Related

- [[order-status-side-effects]] — the cascade fired by every status change.
- [[order-status-workflow]] — hub.
- [[settings-statuses]] — the status editor (name field only).
- [[orders-notify-customer]] — per-order suppression toggle.
- [[marketing-omnichannel-mails-list]] — the status-change mail template + its active switch.
- [[notification-delivery]] — how the platform actually sends those emails.

## Open Questions

None.
