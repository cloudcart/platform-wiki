---
type: feature
nav_path: "Orders → Ordered Products → Export → Permissions & plan"
route_name: admin.core.export
route_path: /admin/api/core/export-import/export_orders_products
aliases: ["Ordered Products export permission", "Ordered Products export on every plan", "Aggregated product export access", "products_by_orders.export grant", "Order products export legacy job"]
tags: [orders, products, export, permissions, plan-gates, staff]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[orders-ordered-products-export]]. See the hub for related aspects (trigger / 2FA, CSV schema, sync vs async, filter scope, delivery).

# Ordered Products export — permissions & plan

## Purpose

Documents **who can use the export** — the staff-permission boxes that gate it — and the fact that no plan feature gates it, plus the legacy job alias that keeps older queued exports completing. This is the access-control layer behind the Export button.

## Where to find it

- Staff permission grants are configured on [[settings-staff]] (per-role / per-staff).
- The **Export** button (**Експортирай**) on [[orders-ordered-products]] is shown on every plan.

## What the merchant can do here

- Grant or revoke **Ordered Products Export** (or the **Ordered Products** group, or the whole **Orders** box) to staff via [[settings-staff]].

A staff member CANNOT trigger the export without one of the boxes below.

## Settings & fields

### Staff permission mapping

The export is allowed by **any one** of these boxes ([[settings-staff-permissions-tree]]):

| Box | Level |
|-------|-------|
| **Orders** | section |
| **Orders** → **Ordered Products** | group |
| **Orders** → **Ordered Products** → **Ordered Products Export** | the export alone |

Without one of them the code window answers *"Not enough permissions granted"*. Since 3 November 2026 these are the boxes checked; before, the check looked at the **Customers** rights and the group box was never matched. See [[csv-exports]].

## Business rules

### No plan gate

The export is not plan-gated. The plan configuration has no entry for the ordered-products export, and its one orders-export entry (`export_orders`, mapped to the address `orders/export/orders`) matches neither this export's address nor the Ordered Products page, so the button shows and the export runs on every plan. The Ordered Products page is not under the Orders list's usage caps (`orders_amount`, `users_traffic`) either. The same holds for the orders export ([[orders-export-permissions-plan]]).

### Staff permission is the only gate

The action checks the boxes above when the code is sent (or at once, with the code step off). A staff member without one cannot trigger the export. This is the same staff-permission model as the orders export — see [[orders-export-permissions-plan]].

### Legacy method alias retained — `OrderProductsNewExport`

The queue dispatcher recognises both `OrderProductsExport` and `OrderProductsNewExport` as job types; the latter aliases to the former. This is a one-line bridge so older queued jobs from before the renaming continue to complete successfully. Merchants never see this distinction.

## Related

- [[orders-ordered-products-export]] — hub.
- [[orders-ordered-products]] — the page where the gated Export button appears.
- [[orders-export-permissions-plan]] — the orders export's permission layer (also not plan-gated).
- [[settings-staff]] — `products_by_orders.export` permission grant.
- [[plan-gates]] / [[plan-vs-feature-pack]] — plan-feature framework.

## Open questions

None.
