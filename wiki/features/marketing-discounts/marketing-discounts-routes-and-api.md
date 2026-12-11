---
type: feature
nav_path: "Marketing → Discounts"
route_name: discounts-list
route_path: /admin/marketing/discounts, /admin/marketing/discounts/edit/:id
aliases: ["Discount routes", "Discount sub-screens", "Discounts API", "Create discount via API", "Discount endpoints", "API за отстъпки"]
tags: [marketing, discounts, routes, api, json-api-v2, graphql]
plan_gates: ["total_discounts", "discount_global", "discount_fixed", "discount_coupon", "discount_quantity", "discount_banner", "discount-code-pro", "discount-code-pro-generator"]
created: 2026-11-17
updated: 2026-12-11
source_count: 8
---

> Part of [[marketing-discounts]]. The hub covers the list screen and the cross-cutting rules; this page lists the area's admin addresses and the programmatic paths.

# Discounts — sub-screen routes and programmatic access

## Purpose

Every admin address in the Discounts area (list, create, edit, Fixed products, Code PRO lists and generator, Container codes), the backend endpoints behind them (staff reference), and which discount types an integration can create through JSON-API v2 versus the Admin GraphQL API.

## Where to find it

**Sidebar → Marketing → Discounts** (`/admin/marketing/discounts`). The sub-screens below are opened from the list, a create form, or a per-type page.

## What the merchant can do here

- Open a sub-screen directly by its address (table below).
- Have an integration create discounts, generate codes and link products / categories through [[json-api-v2]], or create Quantity and Countdown discounts through the Admin GraphQL API.

## Settings & fields

### Sub-screens (routes)

| Label | Route name | Route path |
|-------|------------|------------|
| Discounts list | `discounts-list` | `/admin/marketing/discounts` |
| Create | `discounts-create` | `/admin/marketing/discounts/create/:type` |
| Edit | `discounts-edit` | `/admin/marketing/discounts/edit/:id` |
| Fixed-discount products | `discounts-products` | `/admin/marketing/discounts/products/:id` |
| Code PRO codes list | `discounts-code_pro-list` | `/admin/marketing/discounts/code-pro/:id` |
| Code PRO bulk generator | `discounts-code_pro-generator` | `/admin/marketing/discounts/code-pro/:id/generator` |
| Code PRO create / edit code | `discounts-code_pro-create` / `-edit` | `/admin/marketing/discounts/code-pro/:id/create` (or `/:codeId`) |
| Container codes list | `discounts-codes_list` | `/admin/marketing/discounts/codes` |

The backend API is namespaced under `admin.api.discounts.*` — CRUD + sub-routes for `products/{id}` (Fixed), `code-pro/{id}` (PRO), and `codes` (Container).


## Business rules

### Programmatic access

Discount creation, code generation, and product / category linkage can be driven via [[json-api-v2]] — see [[api-discounts]], [[api-discount-codes]], [[api-discount-codes-pro]], [[api-product-to-discount]]. Saving a discount sends the same `discount.created` / `discount.updated` webhooks as the form. API allowlist is **5 types** (`percent`, `flat`, `fixed`, `shipping`, `code-pro`); Quantity and Countdown are created in the admin panel or through the Admin GraphQL API ([[discounts-admin-graphql]]: amounts in whole units, checked like the form). See [[discounts-known-issues]].

## Related

- [[marketing-discounts]] — hub.
- [[marketing-discounts-type-cards]] — what each create form's type is.
- [[marketing-discounts-plan-gates]] — the plan check every path runs on create.
- [[json-api-v2]] — API conventions and authentication.
- [[api-discounts]] / [[api-discount-codes]] / [[api-discount-codes-pro]] / [[api-product-to-discount]] — JSON-API v2 resources.
- [[discounts-known-issues]] — the JSON-API 5-type allowlist + HTTP 402.
- [[settings-hooks]] — discount webhooks.
- [[marketing-discounts-products]] / [[marketing-discounts-code-pro]] / [[marketing-discounts-code-pro-generator]] / [[marketing-discounts-codes]] — the sub-screens in the table.

## Open questions

None.
