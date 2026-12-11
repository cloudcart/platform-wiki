---
type: feature
nav_path: "Marketing → Discounts → Percent → Programmatic access"
route_name: discounts-create
route_path: /admin/marketing/discounts/create/global
aliases: ["Percent discount API", "Percent discount GraphQL", "Percent discount JSON-API v2", "Percent discount webhooks"]
tags: [marketing, discounts, percent, api, graphql, webhooks]
plan_gates: ["discount_global", "discount_coupon"]
created: 2026-06-10
updated: 2026-12-11
source_count: 2
---

> Part of [[marketing-discounts-percent]]. See the hub for the other aspects (editor, fields, targeting, stacking, validity, plan gates).

# Percent discount — programmatic access (JSON-API v2 + GraphQL + webhooks)

## Purpose

Percent discounts can be created, updated, toggled, and deleted via two API surfaces: the JSON-API v2 `discounts` resource and the GraphQL endpoint. This page documents the available surfaces, what each validates and triggers, and what the merchant gets in the way of audit trail (currently nothing).

## Where to find it

JSON-API v2 base URL is `<store>/api/v2/discounts` — authenticated via Site ID + API key headers managed at [[settings-api-keys]]. The GraphQL endpoint takes the admin login session or a personal access token — see [[json-api-v2]] for the broader API surface. Webhooks fired (`discount.*`) are subscribed via [[settings-hooks]].

## What the merchant can do here

- Create / update / delete Percent discounts (no-code and code variants) via JSON-API v2.
- Toggle status, bulk-delete, and run the same field updates via GraphQL mutations ([[discounts-admin-graphql]]).
- Subscribe to `discount.created` / `discount.updated` / `discount.deleted` webhooks to follow saved changes in an external system; *Webhooks fired* lists what sends none.
- Provision the same target combinations through any surface. Validation and plan checks differ by surface.

## Settings & fields

GraphQL takes nearly the same field shape as the admin form. JSON-API v2 uses `discount_type` and a `target` object (`target.type` of `all`, `product`, `category`, `vendor`, `category_vendor`, `selection` or `order_over`). JSON-API v2 also differs from the form on **`type_value`** (see the value note below the table):

| Surface | Endpoint / mutation | Writes accepted |
|---|---|---|
| JSON-API v2 | `<store>/api/v2/discounts` (GET / POST / PATCH / DELETE) | `discount_type ∈ {flat, percent, shipping, fixed, code-pro}` — Quantity + Countdown NOT writable here. |
| GraphQL | `createDiscount`, `updateDiscount`, `discountsBulkDelete`, `changeDiscountsStatus` | Same field set as the admin panel. |
| Webhooks | `discount.created`, `discount.updated`, `discount.deleted` | See *Webhooks fired*. |

> **`type_value` differs by path.** The admin form and the Admin GraphQL API take the whole percent: `15` is 15 %, stored as `1500`. JSON-API v2 stores `type_value` exactly as sent, so 15 % is `1500` there, and `15` gives 0.15 %. GraphQL returns `typeValue` in whole percent too.

> **GraphQL target and start date.** `settings` takes the target in the singular (`selection`, not `selections`) with its id list; `date_start` goes in full form (`"2026-07-17 00:00:00"`), and always sent, as the form requires it. Details: [[discounts-admin-graphql]].

## JSON-API v2 — REST endpoint

Resource: `discounts` (see [[api-discounts]]). Full CRUD plus status toggle. Both no-code and code-based Percent variants are supported via the same resource — set the `code` attribute to switch between them. Base URL and authentication: see *Where to find it*.

Quantity and Countdown discounts are **NOT** writable via JSON-API v2 (allowed `discount_type` values in the table above); they are created through the admin panel or the Admin GraphQL API.

## GraphQL endpoint

Resource: `Discount` with the four mutations in the table above; authentication in *Where to find it*.

## What each path validates and triggers

The three paths have separate validation:

- **Admin form** — name, code format and uniqueness on create, percent above 0 and up to 100, limits up to 100,000, target values. See [[percent-discount-fields]].
- **JSON-API v2** — `name`, `discount_type`, `date_start` (`Y-m-d`), integer `type_value`, target type and ids, `code` (alphanumeric, max 20, unique). It does not limit a percent to 100.
- **GraphQL** — the percent above 0 and up to 100 (two decimals at most), the Orders-over threshold above 0. `updateDiscount` keeps every field it is not sent, the target and customer groups included.

Plan checks differ too — see [[percent-discount-plan-gates]]. A save on any path then runs the same *Save flow* (below).

## No audit-log row captured

There is **no audit-log row** captured for the create / update — the platform does not record actor identity, request source (admin vs API), or a diff between revisions. Merchants and integrations who need a change trail (attribution) must keep their own log externally.

## Webhooks fired

| Webhook event | When it fires |
|---|---|
| `discount.created` | When a discount record is created. |
| `discount.updated` | When a discount record is saved. |
| `discount.deleted` | On `DELETE /api/v2/discounts/{id}`, a delete from the admin list (single or bulk) and `discountsBulkDelete`. |

None fires on the Active switch, `changeDiscountsStatus`, the expiry sweep or the uses recount.

Receivers must be idempotent — see [[settings-hooks]].

## Save flow (admin + API + GraphQL)

Creating / updating a Percent discount runs:

1. Validates the input, as far as that path does (see above).
2. Persists the discount row with `type = percent` and `type_value` stored as percent × 100 (see the value note above).
3. Syncs `customer_groups[]`, targets (products / categories / vendors / selections / regions), customers.
4. Fires `discount.created` / `discount.updated` events to [[settings-hooks]].
5. Refreshes what the storefront shows:
   - **Per-product attachment recompute** (no-code discounts) — rewritten as part of the save; updates the price-grid rendering on category and product pages for products covered by the discount.
   - **Smart-collection refresh** — recomputes "On sale" smart collections so they include / exclude the newly-discounted products.
   - **Listing engine repath** — patches the storefront listing cache with the new "was / now" pricing.

The Active switch and `changeDiscountsStatus` change only the status. They take effect immediately and trigger none of these steps.

## Order-level discount records

When an order is placed with a Percent discount, a per-order-discount row links `discount_id` + `order_id`. These rows feed:

- The `uses` recount (orders in a counted status — see [[percent-discount-validity]]).
- [[analytics-top-order-discounts]] (most-used order-level discounts dashboard).
- The merchant's order view (shows the applied discount as a line item).

## Business rules

- Unlike Quantity and Countdown, both no-code and code-based Percent variants are JSON-API v2 writable.

## Related

- [[marketing-discounts-percent]] — hub.
- [[api-discounts]] — the JSON-API v2 resource page.
- [[json-api-v2]] — authentication, rate-limit.
- [[settings-api-keys]] — Site ID + API key authentication.
- [[settings-hooks]] — `discount.created` / `discount.updated` / `discount.deleted` webhooks.
- [[percent-discount-fields]] — the admin form's validation rules.
- [[percent-discount-targeting]] — target values.
- [[percent-discount-plan-gates]] — plan checks per path.
- [[percent-discount-validity]] — date window and uses counter.
- [[analytics-top-order-discounts]] — uses-counter dashboard.

## Open questions

- None known.
