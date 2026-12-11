---
type: feature
nav_path: "Marketing → Discounts → Countdown"
route_name: discounts-create
route_path: /admin/marketing/discounts/create/countdown
aliases: ["Countdown plan gates", "Countdown plan limit", "urgency_timers", "Countdown upgrade your plan"]
tags: [marketing, discounts, countdown, plan-gates]
plan_gates: ["discount_global", "urgency_timers", "total_discounts"]
created: 2026-11-17
updated: 2026-12-11
source_count: 4
---

> Part of [[marketing-discounts-countdown]]. See the hub for the other aspects.

# Countdown discount — plan gates

## Purpose

Which plan features a Countdown discount is checked against, when each check runs, and what the admin answers when the plan does not allow it.

## Where to find it

From the [[marketing-discounts]] list, click **+ Add discount** and pick the **Countdown discount** type card from the type-picker modal. The form opens at `/admin/marketing/discounts/create/countdown`. The breadcrumb reads **Marketing → Discounts → Create discount**.

The type-picker card description reads: *"With this discount you will be able to lower the price of the entire order for a certain amount of time."*

A second Countdown can be saved, but checkout uses only the first active one found — see [[countdown-discount-single-instance]].

## What the merchant can do here

- Create a Countdown while under the plan's limits.
- Run a Countdown, with its checkout pop-up and ticking totals row, on a plan without `urgency_timers`: that feature does not apply to it.
- Free a slot by deleting a discount (deactivating does not lower the count).

## Settings & fields

This feature is gated by these plan-features (see [[plan-gates]], [[plan-vs-feature-pack]], [[plan-features]]):

| Mapping | Shape | What it controls |
|---|---|---|
| `discount_global` | Numeric | Checked when a Countdown is created, on every path: refused once usage reaches the limit. A Countdown counts in it, active or not; only deleting lowers it. |
| `urgency_timers` | On / off | Gates the end-date timers of other discounts (in listings or on the product page). The Countdown form sends no such timer, so a Countdown is never refused for it and its checkout timer runs on any plan. |
| `total_discounts` | Numeric | The overall count of all discounts, checked on create. |

## Business rules

The admin answers HTTP 403 *"This feature is not enabled for your plan. To access it, please upgrade your plan."* with the plans that include it. The Countdown type-picker card never greys out (only the **Discount code** (PRO) card is plan-gated; see [[marketing-discounts]] → Plan gates).

## Related

- [[marketing-discounts-countdown]] — Countdown hub.
- [[countdown-discount-single-instance]] — the plan check alongside the single-instance rule.
- [[marketing-discounts]] — type-picker plan gates.
- [[plan-gates]] / [[plan-vs-feature-pack]] / [[plan-features]] — plan-gate mechanics.

## Open questions

None.
