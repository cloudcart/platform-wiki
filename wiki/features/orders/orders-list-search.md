---
type: feature
nav_path: "Orders → List → Search & saved filters"
route_name: admin.orders
route_path: /admin/orders/list
aliases: ["Orders search box", "Order search", "Find an order by phone", "Find an order by waybill number", "Saved filters", "Запазени филтри"]
tags: [orders, list, filters, search, saved-filters, smarty]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 6
---

> Part of [[orders]]. Aspect of [[orders-list-filters]] (the filter bar).

# Orders list — search box & saved filters

## Purpose

The two quickest ways to get to the orders the merchant wants on `/admin/orders`: the free-text **search box** (what it matches for each kind of input) and **Saved filters** presets that store a filter combination per admin.

## Where to find it

Filter bar above the list table on `/admin/orders`. The search box and the **Saved filters** menu sit in the same bar.

## What the merchant can do here

### Free-text search box

A single keyword field, and the fastest way to find one specific order. What it matches depends on what is typed:

| Input | Matched against |
|---|---|
| A **number** | order number, invoice number, receipt number, product SKU, product barcode |
| A number (always) | shipping **and** billing **phone** — matched from the END, with leading zeros ignored, so `888123456` finds `+359888123456` |
| **Text** | customer email, customer first name, customer last name, the customer's checkout note, and product name / category / vendor |
| Anything containing **`@`** | customer email |
| Anything else | courier **waybill number**, payment hash, payment provider reference, and the order's checkout hash |

Practical consequences: searching a **phone number** or a **waybill number** is usually the quickest route to a customer's order; text matches are **prefix** matches, so searching `ivanov` finds *Ivanov* but searching `vanov` finds nothing.

Using the search box counts as applying a filter — so it also drops the silent default exclusion and reveals archived / cancelled / voided orders (see [[orders-list-default-visibility]]).

### One term at a time

The box takes one search term. A number is compared with each field above, so one number can return several orders: the order with that number, an order whose invoice or receipt number is the same, orders whose phone ends in those digits, and orders containing a product with that SKU or barcode. A number starting with `0` is not compared with order, invoice or receipt numbers. Several order numbers typed together (`1001 1002`) are read as text, so they match none of those orders; the list cannot be narrowed to a typed list of numbers, and the export follows whatever the list shows ([[orders-export-filter-scope]]).

### Saved filter presets

The filter bar has a **Saved filters** menu. Once a filter combination is applied, **Save filter** stores it under a name (up to 30 characters), per admin — so each staff member keeps their own set. Saved presets can be deleted from the same menu, and can be **pinned as tabs** above the list for one-click switching. When the merchant has none, the menu reads *"No saved filters"*.

This is the right answer to *"I run the same filter every morning"* — no need to bookmark URLs.

## Settings & fields

Saved presets are stored per admin account; page size and page number are remembered separately from the filters themselves.

## Business rules

- Using the search box counts as applying a filter, so it drops the default exclusion of archived / cancelled / voided orders — see [[orders-list-default-visibility]].
- Text matches are prefix matches (see the table above).

## Related

- [[orders]] — hub.
- [[orders-list-filters]] — the structured filter types.
- [[orders-list-filter-quirks]] — remembered filters and other pitfalls.
- [[orders-list-default-visibility]] — why a search reveals hidden orders.

## Open questions

None.
