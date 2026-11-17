---
type: feature
nav_path: "Orders → List → Archive & permissions"
route_name: admin.orders
route_path: /admin/orders/list
aliases: ["Delete order", "Archive orders", "Only completed orders can be archived", "Orders permission", "Moderator order restrictions"]
tags: [orders, list, archive, permissions, smarty]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 13
---

> Part of [[orders]].

# Orders list — archive, permissions & UI notes

## Purpose

The rules that shape daily work on the Orders list: why it is the merchant's main working surface, why archive is the only cleanup path and which orders it accepts, what to expect from its older UI, and how the orders permission and moderator restrictions narrow the list.

## Where to find it

Sidebar → **Orders**. Breadcrumb reads "Orders". Route `/admin/orders` (or `/admin/orders/list`), route name `admin.orders`.

## What the merchant can do here

Archive / unarchive orders (one by one or in bulk — [[orders-list-bulk-actions]]), and see archived ones again with **Archived = Yes**. There is no delete action anywhere.

## Settings & fields

- [[settings-staff]] — the orders permission section and moderator restrictions.
- [[settings-general-operational-toggles]] — the **Lock orders** concurrent-edit protection (**Settings → General**).

## Business rules

### List is the canonical merchant working surface

The list is where merchants spend most of their daily time — checking new orders, dispatching them, tracking payment status, archiving completed work. Typical filter workflows: "Show me orders to fulfill today" → Status = Paid + Fulfillment = Not fulfilled + Date added = Today. See [[orders-list-filters]] for the full filter catalogue.

### Archive is the only cleanup path — and it is NOT unconditional

There is **no delete**. Archiving hides an order from the default list while keeping all its data; it stays queryable via **Archived = Yes** ([[orders-list-default-visibility]]).

But archiving is **status-gated**: an order can only be archived when its status is `completed` or `cancelled`. Anything else — `pending`, `paid`, `refunded`, … — is refused with *"Only completed orders can be archived."* (Drafts are the one exception: a draft can be archived in any state.) Unarchiving has no restriction at all.

This matters most in **bulk**: the whole selection runs as a single transaction, so **one ineligible order aborts the entire batch** — nothing is archived, and the merchant only sees the error. The fix is to filter to `completed` / `cancelled` first, then select. See [[orders-archive]] and [[orders-list-bulk-actions]].

### Older list UI

This page is an older revision of the admin UI than the modern screens in [[settings]] / [[customers]] / [[products-products]]. Merchants should expect full-page reloads on most interactions and classic browser confirmation dialogs. When the replacement ships, the route will likely move to `/admin/orders-new/...` while merchant-facing behaviour is preserved.

### Permission

Requires the **orders** permission section. Per [[settings-staff]] restrictions, moderators may be restricted to seeing only orders matching certain criteria — the list auto-applies those restrictions. Concurrent-edit protection: [[orders-list-locking]] (configured on **Settings → General**, see [[settings-general-operational-toggles]]).

## Related

- [[orders]] — hub.
- [[orders-archive]] — archive toggle flow.
- [[orders-list-bulk-actions]] — bulk archive / unarchive.
- [[orders-list-default-visibility]] — **Archived = Yes** and the default exclusion.
- [[orders-list-filters]] — typical filter workflows.
- [[orders-list-locking]] — moderator-collision protection.
- [[settings-staff]] — moderator restrictions.

## Open questions

None.
