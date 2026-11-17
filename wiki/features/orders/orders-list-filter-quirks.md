---
type: feature
nav_path: "Orders → List → Filters → Quirks"
route_name: admin.orders
route_path: /admin/orders/list
aliases: ["Orders missing from list", "Wrong order totals in list", "Filter remembered", "filter_reset", "Recovered source filter", "Made through filter", "Made trough", "Направена чрез", "Pending filter hides fulfilled orders"]
tags: [orders, list, filters, known-issues, by-design]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 6
---

> Part of [[orders]]. Aspect of [[orders-list-filters]] (the filter bar).

# Orders list — filter quirks & pitfalls

## Purpose

The filter behaviours behind most "orders are missing" and "my numbers are wrong" reports on the Orders list: filters that stay remembered, the hidden not-fulfilled condition on **Pending**, the **Payment status** / **Order total** clash, the one-option **Recovered source** and **Made through** vocabularies, and the way any filter reveals cancelled, voided and archived orders.

## Where to find it

Filter bar above the list table on `/admin/orders` — the active filters show as chips.

## What the merchant can do here

Clear the filter chips (or open the list with `?filter_reset`), and apply clashing filters one at a time. The filter types themselves are listed on [[orders-list-filters]].

## Settings & fields

No settings — these behaviours are fixed.

## Business rules

### Filters are REMEMBERED — this is the top "wrong numbers" cause

Filter state is **persisted for the session**, not per page load. Once the merchant applies a filter, it is stored and **re-applied automatically** the next time they open Orders — even after navigating to a completely different part of the admin panel and back, and even though the URL then shows no `filters[...]`.

This produces the classic confusion: *"orders are missing"* / *"my totals are wrong"* / *"my export only had half the orders"* when in reality a filter set hours earlier is still active. Two ways out:

- clear the filter chips in the bar, or
- open the list with `?filter_reset` appended.

The sort column, sort direction, page and page size are handled separately and are not part of the remembered filter set. Because the export reads the same state, a forgotten filter silently narrows the export too — see [[orders-list-export]].

### Status = Pending silently ALSO filters to not-fulfilled

A hard-coded quirk with real consequences. Whenever **Pending** is among the selected values of the **Status** filter, the platform silently adds a second condition: fulfillment must be **not fulfilled**.

So an order that is `pending` **and** already fulfilled is **invisible** under Status = Pending. Nothing in the UI hints at it — the filter chip just reads *"Order status is Pending"*. The extra condition is applied even with the **Is not** operator, where it makes no sense at all.

Merchants hunting a pending-but-dispatched order should filter by fulfillment status, use the free-text search box, or clear the Status filter.

### Payment status and Order total cancel each other out

The **Payment status** filter and the **Order total** filter are registered under the same internal slot, so applying both means **Order total wins and Payment status is silently dropped** from the query.

The UI gives no warning: both chips stay on screen, both look active, and the result set is simply wrong — it is filtered by total only. The merchant should apply them **one at a time** (filter by payment status, then read the totals; or filter by total, then read the payment statuses) rather than stacking them.

### Recovered source vocabulary — email only in the UI

The **Recovered source** filter dropdown in the filters template exposes exactly ONE option (excluding "All"):

- **email** — *"Recovered from email"* (`order.filter.recovered_from_email`).

Although the platform's underlying `restore_source` meta field CAN hold other values (e.g., `messenger` for the Messenger Bot recovery flow), the filter UI does not surface them — so merchants can only filter for email-recovered orders from this screen. To find Messenger-recovered orders, the merchant has to use the URL query string directly (`filters[recoveredSource]=messenger`).

The "Order was recovered through `<source>`" banner in [[orders-history]] correctly renders ALL recorded sources, not just email.

### "Made through" vocabulary — one option

The **Made through** filter (Направена чрез; the English admin spells it *Made trough*) offers *"-- All --"* and one value: **Mobile app** (Мобилно приложение, `filters[madeThrough]=mobile-app`). It lists the orders placed in a store's own mobile app.

### Applying ANY filter reveals cancelled, voided AND archived orders

The default list silently hides cancelled, voided and archived orders. That exclusion is **all-or-nothing**: the moment **any** filter is applied — a date range, a customer, even just typing in the search box — the exclusion is dropped **completely**, and archived / cancelled / voided orders appear alongside everything else.

So a merchant who filters by *Date added = Today* sees MORE orders than the unfiltered list, including archived ones they did not ask for. See [[orders-list-default-visibility]].

## Related

- [[orders]] — hub.
- [[orders-list-filters]] — the filter types, operators and URL conventions.
- [[orders-list-search]] — the search box (also counts as a filter).
- [[orders-list-default-visibility]] — the default exclusion that any filter drops.
- [[orders-list-export]] — inherits the remembered filter state.
- [[orders-history]] — where ALL recovered-source values render (vs the filter-UI single option).
- [[fulfillment-and-warehouse]] — the fulfillment status silently added by the Pending filter.

## Open questions

None.
