---
type: feature
nav_path: "Profile → Choose plan → (comparison matrix)"
route_name: plans
route_path: /admin/plans
aliases: ["Plan comparison matrix", "Compare plans", "Plan feature comparison", "Which plan includes a feature", "Plan features table", "Hide full list", "Show full list"]
tags: [plans, pricing, catalog, comparison, plan-gates]
plan_gates: []
created: 2026-11-18
updated: 2026-11-18
source_count: 1
---

> Part of [[plans]]. See the hub for the other aspects (catalog display, country / partner filtering, LTA override, free-plan expiry, downgrade behavior, plan-feature cache).

# Plans — comparison matrix

## Purpose

The **Compare plans** matrix under the price cards of the Choose plan screen lists every plan feature and what each plan gives for it. It is the place where a merchant, or a support agent, reads **which plan includes a given feature** and with what limit.

## Where to find it

Profile dropdown → **Choose plan** (`/admin/plans`), below the price cards ([[plans-catalog-display]]). The same matrix is in the **Plans** side panel that opens from the **Plans** button at the top of [[subscriptions]] and from upgrade prompts. The **Plan: `{current plan}`** line of the profile dropdown opens that panel with the matrix of the store's current plan only.

## What the merchant can do here

- Read, feature by feature, what each plan includes.
- Collapse or expand a group of features with **Hide full list** / **Show full list**.
- Start a purchase with the **Choose** button under a plan's name in the strip above the matrix.

## Settings & fields

### Layout

| Element | Notes |
|---------|-------|
| **Title** | *Compare plans*; *Plan details* when a single plan is listed |
| **Price strip** | One column per plan: the plan's name, the name of the active billing cycle, the per-month price, and a **Choose** button |
| **Feature groups** | Collapsible groups of features. Every group is open when the screen loads. The group names and the features in them come from CloudCart's plan catalogue |
| **Rows** | One row per feature, one value per plan |

Only the plans sold on the billing cycle of the active tab have a column.

### How a value reads

| Kind of feature | What the cell shows |
|-----------------|---------------------|
| **Yes / no feature** | ✓ when the plan includes it, ✗ when it does not |
| **Counted limit** | The number and its unit, e.g. *500 Products*, *3 Administrators*. **∞** means no limit. A limit of 0 shows ✗ |
| **Storage** | A size, e.g. *5 GB*. A plan without a storage limit shows *Unlimited* |
| **Fee** | A percentage |
| **Paid extra** | A **$** sign: the feature is available on that plan for an extra charge |

The matrix shows the plans as they are sold. A feature pack the store has bought on top of its plan is not reflected in it.

## Business rules

- **The values are catalogue data.** Which plan includes which feature, and with what limit, is set by CloudCart per plan. It can differ between the plan sets of different invoicing countries ([[plans-country-partner-filter]]) and it can change over time. The matrix on the merchant's own screen is the current statement for their store.
- **A feature can be left out of the matrix.** CloudCart can mark a feature as hidden for a plan. A feature hidden for any plan in the list has no row at all: it is not shown as ✗. On the single-plan view opened from the profile dropdown, only the features hidden for that plan are left out.
- **The matrix does not decide access by itself.** What the store may do is checked against the store's own plan and feature packs every time: see [[plan-gates]]. A plan that is no longer sold has no column here; a store that is still on it sees its values through the **Plan: `{current plan}`** line of the profile dropdown.
- **The Choose button of the strip** opens the plan side panel like a card button does, but it does not follow the active tab: see [[plans-catalog-display]].

## Related

- [[plans]] — hub.
- [[plans-catalog-display]] — the price cards above the matrix and what their buttons do.
- [[plan-gates]] — how a plan's values are enforced in the admin.
- [[plan-entity-feature-restrictions]] — what a plan stores per feature.
- [[plan-features]] — feature packs that raise a single limit without a plan change.

## Open questions

- Which plans include each yes / no feature (for example the customer export, [[customers-export-plan-permissions]]) is not in the platform's code: it is catalogue data. It is read from the matrix in a live admin or from CloudCart's plan catalogue.
- Bulgarian labels not in the code: *Compare plans*, *Plan details*, *Choose*, *Hide full list*, *Show full list*. The texts of the current admin are kept in the platform's label store, not in the code.
