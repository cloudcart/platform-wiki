---
type: feature
nav_path: "Profile → My subscriptions → Actions"
route_name: subscriptions-list
route_path: /admin/details/subscriptions
aliases: ["Subscriptions actions", "Cancel subscription button", "Renew subscription button", "Subscription action column", "Per-row Cancel Renew", "Бутон Отказ Подновяване", "Поднови", "Откажи"]
tags: [subscriptions, actions, cancel, renew, billing]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 0
---

> Part of [[subscriptions]]. See the hub for the other aspects (list columns, status state machine, renewal retry, types, notifications & pricing).

# Subscriptions — per-row actions (Cancel / Renew)

## Purpose

This aspect documents the **Actions column** on the [[subscriptions]] list — the per-row Cancel and Renew buttons. It covers which buttons appear in which status, the endpoints they fire, the messages the merchant sees, the backend rejections the merchant may hit (LTA-contract, unfinished plan change), and the plan-purchase modal that surfaces when the merchant tries to renew a subscription whose underlying plan has been retired.

## Where to find it

The **Actions** column is the rightmost column of the [[subscriptions]] list at `/admin/details/subscriptions`. Each row exposes 0, 1, or 2 buttons depending on the subscription's status and contract metadata. See [[subscriptions-feature-list-columns]] for the full grid context.

## What the merchant can do here

- **Cancel** an Active or Past-due subscription — sets status to Canceled. The merchant continues to have access until `next_billing_date`; no proration / refund. See [[subscriptions-feature-status-state-machine]] for what Cancel actually does to access.
- **Renew** a Canceled / Past-due / Expired subscription — fires an immediate charge against the saved card on file (see [[billing-cards]]); on success, the cycle resets. A Canceled row whose paid period is still running (renewal date after today, UTC, and no failed renewal) is instead switched back to Active with no charge ([[subscription-cancellation]]).
- **Both buttons** appear on Past-due rows — the merchant can either cancel the subscription outright or attempt to renew immediately (which retries the charge ahead of the auto-retry schedule).

What the merchant **cannot** do here: bulk-cancel / bulk-renew (every row is one-at-a-time), cancel an LTA-contract subscription, cancel a plan subscription with an unfinished automatic plan change, or pause a subscription (Cancel is the only off-switch).

## Settings & fields

### Per-row Action button matrix

The action column adapts to the subscription's status. Buttons only appear when `next_billing_date` is set AND the subscription is NOT tied to an LTA (long-term agreement) contract.

| Status | Action button(s) |
|--------|------------------|
| **Active** | **Cancel** |
| **Canceled** | **Renew** |
| **Past due** | **Renew** + **Cancel** |
| **Expired** | **Renew** |
| One-time (Billing period *One time*, nothing recurs — [[subscriptions-feature-types]]) | (no buttons) |
| LTA-contract subscription | (no buttons — managed by account manager) |

### Button behaviour

Both buttons fire AJAX calls (no full-page reload):

- **Cancel** → opens a confirmation modal (*"Are you sure you want to cancel?"*). For a non-plan subscription it is one step: at least one reason ticked (a comment is optional), then **Cancel subscription**. For a plan it has two steps: **Confirm plan cancellation**, then *"Let us know why do you want to cancel"* — at least one reason and a short comment (*"Please add a short comment about your reason."*) before **Submit and cancel plan**. A successful cancel shows *"Cancellation confirmed"*.
- **Renew** → routes to the renew endpoint, waits for the charge to be answered, then shows toast *"Subscription is renewed successfully"* and updates the row's status. The status is the result: **Active** after a successful charge or free reactivation, **Past due** (one more failed attempt) after a declined charge. With no saved card the request is refused with *"No payment method found. Please add a payment method to renew the subscription."* shown as an error, with no success toast.

## Business rules

### Backend rejections — Cancel may still fail

Even though the UI shows the Cancel button, the cancel endpoint may still reject the request with one of two server-side messages:

- *"This subscription has a related contract. Contact your account manager!"* — fires when `lta_contract_id` is set. LTA-contract subscriptions are managed by an account manager; the merchant must contact them.
- *"This subscription has an unfinished plan change. Contact your account manager!"* — fires when an automatic move to a higher plan by turnover was started on this plan subscription and not completed ([[subscription-plan-turnover]]).

### Backend rejections — Renew may redirect to Plans

When the merchant tries to **Renew** a Plan subscription whose underlying plan is no longer active, the backend returns `renew_error: 'plan_inactive'` with message *"This plan is not active. You can buy a new plan to renew the subscription."* — the UI surfaces this in a **plan-purchase modal** prompting the merchant to buy a new plan from [[plans]].

The backend also forces such a subscription to Past due.

If an automatic move to a higher plan by turnover was left unfinished, Renew completes that move instead, with no charge ([[subscription-plan-turnover]]). The move itself is never invoiced, so there is no turnover amount or invoice to pay before Cancel or Renew. If it cannot, the message is *"The subscription could not be renewed. Please try again."*

### Renew triggers an immediate charge

Renew immediately fires a charge against the saved card on file (see [[billing-cards]]). On success, the cycle resets — new invoice issued, new `next_billing_date` set to `now + billing_cycle months`, `failed_attempts` zeroed, and an invoice email is sent to the recipient. On failure, `failed_attempts` increments and the subscription flips (or stays) Past due. Renew can be clicked manually at any point regardless of `failed_attempts` — it bypasses the auto-retry backoff and fires a fresh charge immediately. The one exception is a free reactivation: while no renewal attempt has failed and the renewal date is after today (UTC), Renew flips the row back to Active without a charge (see [[subscriptions-detail-cancel-renew]]). See [[subscriptions-feature-renewal-retry]] for the auto-retry schedule.

### Cancel does NOT immediately terminate access

The Cancel button writes `status = Canceled` but does NOT cut off the service mid-cycle. The merchant keeps using the feature / app / plan until `next_billing_date`. After that date passes, the platform stops including this subscription in active-feature checks. There is no proration / refund. See [[subscriptions-feature-status-state-machine]] for the full transition semantics.

### LTA-contract subscriptions are managed by an account manager

Subscriptions with `lta_contract_id` set (long-term agreement / enterprise contracts) have **no Cancel button** and the cancel endpoint will reject as above. Renewals of LTA-contract subscriptions go through the contract's offer-item flow rather than the standard merchant-clicked Renew. See [[subscriptions-feature-types]] for the LTA carve-out semantics.

### No Pause — Cancel is the only off-switch

There is NO **Pause** action on this surface. **Cancel** is the only way to stop billing. After cancellation, the merchant can later renew via the **Renew** action (which starts a new billing cycle from today). For pause-like behaviour on LTA contracts (e.g. seasonal businesses needing a months-off window), the merchant must contact their account manager — standard self-service subscriptions only support **Cancel → Renew**.

## Related

- [[subscriptions]] — hub.
- [[subscriptions-feature-status-state-machine]] — what Cancel / Renew do to status + access.
- [[subscriptions-feature-renewal-retry]] — auto-retry schedule that Renew bypasses.
- [[billing-cards]] — saved card that Renew charges against.
- [[plans]] — destination when Renew hits an inactive plan.
- [[plans-purchase]] — buy-new-plan flow surfaced in the plan-purchase modal.

## Open questions

(None.)
