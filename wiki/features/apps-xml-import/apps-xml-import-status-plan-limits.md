---
type: feature
nav_path: "Apps → XML Import → Status"
route_name: apps.xml_import.status
route_path: /admin/apps/xml_import/status/:id
aliases: ["XML Import product limit", "XML Import limit reached", "The limit was reached by application XML Import", "XML Import total products", "XML Import task limit", "XML импорт лимит на продукти"]
tags: [apps, imports, xml, status, plan-gated, limits]
plan_gates: ["xml_import_limit"]
created: 2026-11-17
updated: 2026-11-17
source_count: 3
---

> Part of [[apps-xml-import]]; an aspect of the [[apps-xml-import-status|XML Import Status page]].

# XML Import → Status — plan limits

## Purpose

How the XML Import Status page shows and enforces the plan's limits: the cap on active tasks checked on Start, the cumulative product total across all tasks, and what happens when a run reaches the product limit.

## Where to find it

Sidebar → Apps → XML Import → click on a task → Status (`/admin/apps/xml_import/status/:id`): the plan-feature usage section and the upgrade modal.

## What the merchant can do here

- Read the product usage against the plan limit.
- Open the upgrade modal from the CTA and raise the limit.

## Settings & fields

The usage fields and the modal flow are on [[apps-xml-import-status]].

## Business rules

### Plan-feature gating

`featureTotalProducts` reflects the plan limit on total products imported across all tasks (not per-task): 5 tasks of 200 products = 1000 total, and a 1000 cap blocks further imports until the merchant upgrades. Full gate semantics: [[apps-xml-import-plan-gates]].

### `grand_total_products` shows cross-task usage

The Status response includes `grand_total_products` — every product on the store whose `app_import` field begins with `xml_import`, across ALL XML Import tasks (including deleted tasks' leftover products). This is the value compared against the plan's `xml_import_total_products` cap; deleting a task does NOT decrement it.

## Plan gates

The Status page enforces and surfaces the task-count cap (see [[plan-gates]], [[plan-vs-feature-pack]]):

| Mapping | Shape | What it controls on this screen |
|---|---|---|
| `xml_import_limit` | Numeric (max concurrent active tasks) | Start / activate from this view re-checks the cap — over cap returns HTTP 402 + opens the `PlanFeature` upgrade modal in place. After successful payment (`handleAfterPay`), the status is re-fetched with the new limits. |

The page also DISPLAYS (but does NOT directly enforce on Start) the cumulative product cap: `featureTotalProducts.current` vs `featureTotalProducts.limit`, sourced from the platform's `xml_import_total_products` plan-feature. The product-cap enforcement runs inside the importer pipeline, not on Start.

### When the product limit is reached during a run

When a run would import **more products than the plan's product limit** (`xml_import_total_products`) allows, the importer **processes only the products up to the cap and stops there — the products above the limit are NOT processed** (they are silently dropped from that run, not imported; the rest of the run completes normally with the allowed products). At the same time the platform raises an **in-app notification AND an email** to the store: *"The limit was reached by application XML Import."* To import the remaining products the merchant must raise the product allowance (buy the product feature pack — see [[plan-vs-feature-pack]]) and re-run. Upsell flows route through [[plan-features]].

## Related

- [[apps-xml-import]] — hub.
- [[apps-xml-import-status]] — the Status page.
- [[apps-xml-import-plan-gates]] — full gate semantics.
- [[plan-gates]] / [[plan-features]] / [[plan-vs-feature-pack]] — gating concept + upsell + extension.

## Open questions

_None._
