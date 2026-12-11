---
type: feature
nav_path: "Marketing → Channels → Email notifications → Abandoned-cart recovery"
route_name: marketing-mails-list
route_path: /admin/marketing/omnichannel/mails/list
aliases: ["Abandoned cart recovery", "Abandoned cart email", "abandoned_restore_link", "abandoned_remainder", "abandoned_remainder_interval", "Cart restore link", "Изоставена количка", "Възстановяване на количка", "Имейл за изоставена количка"]
tags: [marketing, omnichannel, email, notifications, abandoned-cart, recovery]
plan_gates: ["abandoned_orders"]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[marketing-omnichannel-mails-list]]. See the hub for related aspects (mail labels, editor modal, toggles & gating, variables, customisation limits).

# Email notifications — abandoned-cart recovery

## Purpose

The `abandoned_restore_link` mail is the **single highest-marketing-impact** transactional email in CloudCart. It sends a "come back to your cart" email with a one-click restore link to customers / subscribers whose carts went stale. Unlike the other labels, its delivery is owned by a **platform-level background job** with its own plan gate, settings, and eligibility rules.

## Where to find it

- The **template** is edited from the **Email notifications** list at `/admin/marketing/omnichannel/mails/list` (label `abandoned_restore_link`; default row name **Reminder for an abandoned order**, BG **Незавършена поръчка**). See [[omnichannel-mails-editor-modal]].
- The **send settings** (`abandoned_remainder`, `abandoned_remainder_interval`) are in the **Abandoned cart reminder** box of Settings → Cart and checkout (`/admin/settings/cart`) — see [[settings-cart-abandoned-reminder]].
- The **plan gate** `abandoned_orders` is upsold at [[plan-features]].

## What the merchant can do here

- Edit the **template** (Name, Subject, HTML body, variables) like any other label.
- Use the **`{$link}`** variable to render the one-click restore URL (the most important variable in this template).
- Tune **`abandoned_remainder_interval`** on Settings → Cart and checkout — the choices are 30, 45, 60, 90 and 180 minutes; the box recommends 60.

## Settings & fields

### Send-pipeline settings

| Field | Setting key | Default | Effect |
|---|---|---|---|
| **Abandoned-cart reminder on** | `abandoned_remainder` | `yes` for a new store; a store where it was never set reads `no` | When `yes`, the job runs against eligible carts |
| **Reminder interval (minutes)** | `abandoned_remainder_interval` | `60` | Cart is considered abandoned when `updated_at` is older than now minus this interval |

Both are edited in the Abandoned cart reminder box of Settings → Cart and checkout, not on the Email-notifications list page.

### Template variables (sampling)

The `abandoned_restore_link` allow-list: `{$link}` (the one-click restore URL; `{$link:CODE}` adds a recovery discount code, see [[orders-abandoned-auto-recovery]]), `{$shop_url}`, `{$shop_name}`, `{$logo}`, `{$customer_first_name}`, `{$customer_last_name}`, `{$customer_email}`, `{$product_list}` (cart contents), `{$related_products}`, `{$best_sellers}`, `{$subtotal}`, `{$total}`, `{$shipping_price}`, `{$order_status}` (always empty here).

### UTM tagging on the link

The dispatched mail attaches `utm_campaign=abandoned_restore_link` to `{$link}` URLs. This lets the merchant slice abandoned-cart-driven revenue on the analytics side ([[analytics-pipeline]]).

## Business rules

### The `AbandonedCartSend` job — verified delivery path

- Runs on the **`system`** queue (NOT `campaigns`).
- Iterates abandoned carts where `date_sent IS NULL`.
- For each, calls `generateRestoreCode` which dispatches the actual email.
- For each e-mail that actually went out, increments the plan-year send counter `plan.count.email.abandoned_notification`.

### Job auto-destroy conditions

The job destroys itself (`EXECUTE_DESTROY`) at start if **any** are true:

- The merchant's plan does NOT include `abandoned_orders`.
- `abandoned_remainder` setting is NOT `yes`.
- No abandoned carts exist to send.

Mid-batch, if the plan-year allowance (`abandoned_notification`) is used up, the job stops processing further carts for that run. Within 12 hours the platform switches `abandoned_remainder` OFF and posts an Important alert in [[notifications]]; the remaining carts go out only after the allowance is restored AND the merchant turns the reminder back on.

### Eligibility — who actually receives the mail

A cart fires `abandoned_restore_link` only if **all** are true:

- The cart has at least one item.
- The cart's `updated_at` is older than `now - abandoned_remainder_interval`.
- The cart's `date_sent IS NULL` (never previously reminded).
- The recipient is either:
  - A **registered customer** ([[customer]]) on the cart, OR
  - An **email-channel subscriber** ([[subscriber]]) linked to the cart who is **verified** — unless the channel's `unconfirmed_send` setting is `true`, in which case unverified subscribers are also eligible.
- The cart's `updated_at` is **after** the subscriber's email-identification timestamp (prevents sending to subscribers whose identification post-dates the cart activity).

### Sent as promotional mail

Through the platform's Elastic Email transport, `abandoned_restore_link` goes out as promotional: the service adds its unsubscribe link and skips contacts who unsubscribed. Every other customer notification goes out as transactional. See [[abandoned-cart-channels]].

### Plan-billing accounting

Every e-mail sent by the job increments `plan.count.email.abandoned_notification`, a tally per plan year on every billing period ([[abandoned-cart-plan-quota]]). When the store hits the allowance ceiling, the job stops and the reminder is later switched off. The merchant either waits for the next plan year or extends the allowance at [[plan-features]], then turns the reminder back on.

### `date_sent` is set after one send — no spam

Once the platform sends `abandoned_restore_link` for a cart, the platform code is timestamped and never cleared. The automatic sweep and the bulk **Send restore email** on the list skip a cart that has it, even if the customer edits the cart and abandons it again: there is no second automatic reminder. The per-cart Send on [[orders-abandoned-detail-view]] does not check the stamp: it sends again and overwrites it, and each such send counts against `abandoned_notification`.

### Not stopped by the global toggle

The global `customer_email_notifications` toggle (see [[omnichannel-mails-toggles-gating]]) is not checked for this send; the template's own Active switch is what stops it.

### NOT a campaign — anti-spam policy not required

Despite being marketing-impactful, `abandoned_restore_link` is a **transactional** email (cart event triggered by customer action), not a campaign. The anti-spam policy (see [[marketing-campaigns-policy]]) does NOT gate it.

### Subscriber + customer routing

When the cart's identifier is a [[subscriber]] (subscribed via popup / form to the Email channel), the abandoned-cart mail is sent to the subscriber's verified email. When the cart's identifier is a registered customer, it's sent to the customer's account email. This is the only label in the catalogue with subscriber-based routing (verify).

## Recommended merchant use

- **Tune `abandoned_remainder_interval`.** The choices are 30, 45, 60, 90 and 180 minutes; the box recommends 60.
- **Use `{$product_list}` in the body.** Listing the actual cart contents has measurable lift over generic "you left something" copy.
- **Add a discount.** Write the code into the link as `{$link:COMEBACK10}`: the code is applied when the customer opens the link.

## Related

- [[marketing-omnichannel-mails-list]] — hub.
- [[omnichannel-mails-labels]] — full label catalogue (this is one entry).
- [[omnichannel-mails-toggles-gating]] — the global toggle that gates this too.
- [[omnichannel-mails-variables]] — `{$link}` and cart-context variables.
- [[omnichannel-mails-editor-modal]] — editing the template.
- [[cart]] — the cart entity carrying `date_sent`.
- [[cart-vs-order-lifecycle]] — abandonment as a cart-lifecycle event.
- [[checkout-flow]] — where the cart's `updated_at` last bumps.
- [[subscriber]] — recipient when the cart is identifier-by-subscriber.
- [[customer]] — recipient when the cart is identifier-by-customer.
- [[marketing-channels-email]] — the channel hosting the `unconfirmed_send` flag.
- [[plan-features]] — `abandoned_orders` upsell screen.
- [[analytics-pipeline]] — UTM-driven abandoned-cart revenue attribution.

## Open questions

- 📡 **Second-reminder logic.** Whether a re-edited (post-restore) cart becomes eligible again (verify whether `date_sent` resets on edit).
- 📡 **Native A/B test of subjects.** Whether CloudCart will ever split-test transactional templates (verify roadmap).
