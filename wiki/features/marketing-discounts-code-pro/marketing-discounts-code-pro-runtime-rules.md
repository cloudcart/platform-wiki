---
type: feature
nav_path: "Marketing → Discounts → Code PRO codes"
route_name: discounts-code_pro-list
route_path: /admin/marketing/discounts/code-pro/:id
aliases: ["Code PRO checkout rules", "Code PRO plan gating", "Code PRO uses counter", "Code PRO one code per cart", "Code PRO permission"]
tags: [marketing, discounts, coupons, code-pro, checkout, plan-gates]
plan_gates: ["discount-code-pro", "discount-code-pro-generator"]
created: 2026-11-17
updated: 2026-12-11
source_count: 7
---

> Part of [[marketing-discounts-code-pro]]. See the hub for the other aspects.

# Code PRO — runtime, API and plan rules

## Purpose

The cluster-wide rules that decide whether a Code PRO code works once it exists: the `uses` counter, the checkout checks, one code per cart, the JSON-API v2 path and its generate cap, plan-gating and the permission. Most link to the aspect page holding the detail.

## Where to find it

From the [[marketing-discounts]] list, click the "Codes management (N)" link on any **Code PRO** discount row. The breadcrumb reads "Marketing → Discounts → Code PRO codes". The modern Vue route is `/admin/marketing/discounts/code-pro/:id` (the old URL `/admin/discounts/code-pro/{discount_id}` redirects to it).

## What the merchant can do here

- Check why a code is refused at checkout against the active-scope below.
- Combine several codes in one cart only through Container codes ([[marketing-discounts-codes]]).

## Settings & fields

The counted statuses come from the store's `discounts_used_statuses` setting ([[discounts-lifecycle]]); the per-code fields are on [[code-pro-fields]].

## Business rules

- **Uses counter recomputes async on counted statuses.** Orders contribute to `uses` only on the store's `discounts_used_statuses` (default `paid` / `completed` / `fulfilled` — see [[discounts-lifecycle]]); cancels / refunds free the code back up. See [[code-pro-checkout]].
- **Checkout active-scope** combines the campaign's active flag, dates and usage limit with the code's active flag, date window, `max_uses > uses`, customer-group match, and `geo_zone_id` match. Any failure yields *"Invalid discount code"*. See [[code-pro-checkout]].
- **One Code PRO code per cart.** Typing a second replaces the first; combining codes requires Container codes ([[marketing-discounts-codes]]). Lookup is **case-insensitive** (`summer25` / `SUMMER25` match). See [[code-pro-checkout]].
- **JSON-API v2 has its own validation.** It writes the same codes and conditions as the admin save; neither path writes an audit-log entry. Generate is capped, like the admin generator, at the plan's `discount-code-pro-generator` value (5,000 when the plan sets none), never more than **10,000** per call, in random and range mode alike; without Code Pro on the plan it answers 402. See [[code-pro-endpoints-api]].
- **Plan-gating.** In the admin, creating a campaign requires the `discount-code-pro` feature; without it the type-picker opens the upgrade modal (*"To create a discount code, you need to upgrade your plan."*). The Admin GraphQL API and JSON-API v2 check the same `discount-code-pro` feature (JSON-API v2 answers 402 Payment Required). Adding or generating codes needs it too; editing an existing code does not, so a campaign kept after a downgrade stays editable.
- **Permission.** All admin endpoints are protected by the `marketing.discounts` permission.

## Related

- [[marketing-discounts-code-pro]] — hub.
- [[code-pro-checkout]] — checkout active-scope, case-insensitive lookup, one code per cart, `uses` recompute.
- [[code-pro-endpoints-api]] — admin endpoints, JSON-API v2, the generate cap.
- [[code-pro-overview]] — the `discount-code-pro` plan-gate.
- [[discounts-lifecycle]] — `discounts_used_statuses`.
- [[marketing-discounts-codes]] — Container codes for several codes per cart.

## Open questions

No outstanding questions.
