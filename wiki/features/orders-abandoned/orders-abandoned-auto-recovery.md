---
type: feature
nav_path: "Orders → Abandoned → Auto recovery"
route_name: (scheduled — every 180 seconds)
route_path: (no route — cron-driven)
aliases: ["Abandoned auto recovery", "Scheduled abandoned recovery", "Abandoned cart cron", "3-minute recovery job", "Abandoned cart reminder", "Автоматично възстановяване на изоставени колички"]
tags: [orders, abandoned, scheduled-job, cart-recovery, background-job]
plan_gates: ["abandoned_notification"]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[orders-abandoned]]. See the hub for the other aspects (list view, detail view, eligibility, restore link, plan gates, cart lifecycle).

# Abandoned carts — Auto-recovery

## Purpose

Documents the **scheduled abandoned-cart recovery job** that runs every 180 seconds (3 minutes), automatically sending the restore-link email to every newly-abandoned cart that crosses the inactivity threshold — provided the store-wide **Abandoned cart reminder** master switch is ON.

When this is enabled, the merchant typically does NOT need to bulk-send manually from [[orders-abandoned-list-view]] — the cron already takes care of every newly-abandoned cart within minutes of crossing the threshold. The manual Send actions are for one-off nudges (per-cart resend, VIP customer, etc.).

## Where to find it

Not a screen — runs in the background. The merchant configures it via:

- The `abandoned_remainder` master switch on store settings ([[settings-cart]]).
- Observes its effect on [[orders-abandoned-list-view]] (sent carts get a `date_sent` timestamp and stop appearing in the "needs send" subset).

The job is catalogued alongside other background processes in [[background-queue-inventory]].

## What the merchant can do here

Nothing directly — this is a platform background job. The merchant influences it by:

- Toggling **Abandoned cart reminder** (`abandoned_remainder = yes` / `no`).
- Lowering / raising `abandoned_remainder_interval` to shift the threshold. See [[orders-abandoned-cart-lifecycle]].
- Putting a recovery discount code into every restore link, by writing it into the email template's link variable (below).

## Settings & fields

The job reads two store settings:

- `abandoned_remainder` (yes / no) — master switch. When `no`, the job exits without doing anything. When `yes`, the job iterates over eligible carts.
- `abandoned_remainder_interval` (minutes, default 60, floor 30) — the inactivity threshold. See [[orders-abandoned-cart-lifecycle]] for the floor-clamp rule.

Plus the `abandoned_notification` plan cap (the job checks this BEFORE sending each email) — see [[orders-abandoned-plan-gates]].

## Business rules

### Runs every 180 seconds (3 minutes)

The platform runs the abandoned-cart sweep automatically every **180 seconds**. The job:

- Only runs when the store-wide setting **Abandoned cart reminder** is turned ON (`abandoned_remainder = yes`) — when OFF, the job exits without doing anything.
- Picks up every abandoned cart matching the same eligibility rules as the merchant's manual Send. See [[orders-abandoned-eligibility]] for the 7-rule check.
- Sends the restore link ONCE per cart, ever — carts that already have a `date_sent` timestamp are skipped (the auto-job filters `whereNull('date_sent')`). The auto-job CANNOT re-send.
- Counts toward the same `abandoned_notification` allowance as the per-cart Send action. Only e-mails that actually went out count.

### Same eligibility gate as manual sends

The scheduled job applies the same 7-rule eligibility gate as manual Send actions. See [[orders-abandoned-eligibility]]. Carts outside the abandoned selection are left alone; a selected cart that fails a send-time check (no email, no key, no products, already ordered) is deleted, as on manual Send.

### When the email goes out

Each sweep starts one task per store on the background queue, and that task sends the emails of the store's carts directly, one after another. End to end, from the cart's last change:

- `abandoned_remainder_interval` (default 60 minutes) until the cart counts as abandoned;
- + up to 3 minutes until the next sweep;
- + the time the queue takes to run the store's task.

With the default interval and no queue backlog, the email goes out about 60 to 63 minutes after the cart was last changed. The cart must stay unchanged all that time: a change restarts the wait.

### One automatic email per cart

The sweep stamps `date_sent` on the cart and never sends to a cart that has it. Nothing clears the stamp, so a cart that the customer edits again after its reminder gets no second automatic reminder; only the per-cart Send on [[orders-abandoned-detail-view]] sends to it again.

### Subscriber-only carts

The email of a subscriber-only cart is the subscriber's email channel as it was when the cart was last changed; without one the cart is deleted instead of sent. See [[orders-abandoned-eligibility]].

### Auto-job + manual Send do not collide

The bulk Send from [[orders-abandoned-list-view]] and the auto-job apply the same `date_sent` skip — so manually bulk-sending a list of carts that the auto-job ALSO picks up that same minute can race, but only one Send actually fires (whichever updates `date_sent` first; the other observes the timestamp and skips). The merchant never observes a duplicate send caused by this race.

### Recovery discount code: written into the template

There is no separate setting for a recovery code. The code goes into the abandoned-cart email template ([[omnichannel-mails-abandoned-cart]]): write the link variable with the code after a colon, `{$link:COMEBACK10}` instead of `{$link}`. Every email then carries a restore link with that code in its `{discount_code?}` segment, on the automatic and the manual sends alike, and the code is applied when the customer opens the link ([[orders-abandoned-restore-link]]). The code itself is created in [[marketing-discounts]]; only the first `{$link:…}` of the template is read.

### Plan-cap behaviour — sending stops, then the reminder is switched off

The auto-job checks the `abandoned_notification` allowance before each cart. Once the plan year's allowance is used up, the run stops at that cart, with no message at that moment; the list counter (the same value as `plan.count.email.abandoned_notification`) sits at the cap. Within 12 hours the platform's plan check switches **Abandoned cart reminder** OFF and posts an Important alert in [[notifications]]. The reminder stays off until the merchant turns it on again, even after a new plan year or a feature pack restores the allowance. See [[abandoned-cart-plan-quota]].

### Counter increments per send, restarts each plan year

Every e-mail the auto-job actually sends increments `plan.count.email.abandoned_notification`. A cart dropped without sending (no e-mail, no products, already ordered) uses no allowance. The count restarts when a later plan year starts, not on a plan renewal. See [[abandoned-cart-plan-quota]].

## Plan gates

- `abandoned_notification` — numeric cap on sends per plan year. The auto-job checks this per cart before dispatching; when exhausted, the run stops and the reminder is later switched off.

The auto-job also requires `abandoned_orders` (the access gate): on a plan without it, the job exits before sending anything. See [[orders-abandoned-plan-gates]].

## Related

- [[orders-abandoned]] — hub.
- [[orders-abandoned-eligibility]] — the 7-rule gate the auto-job applies.
- [[orders-abandoned-restore-link]] — the URL the auto-job emits.
- [[orders-abandoned-plan-gates]] — the numeric cap the auto-job checks.
- [[orders-abandoned-cart-lifecycle]] — the threshold the auto-job reads.
- [[settings-cart]] — `abandoned_remainder`, `abandoned_remainder_interval`.
- [[marketing-discounts]] — where the recovery discount code is created.
- [[background-queue-inventory]] — catalogue of background jobs (auto-recovery + hourly cart cleanup live here).

## Open questions

None.
