---
type: feature
nav_path: "Invoices → Download → Scope"
route_name: admin.core.export
route_path: /admin/api/core/export-import/download_invoices
aliases: ["Invoice download scope", "Download invoices filters", "Download invoices everything", "No targeted orders nor all"]
tags: [orders, invoices, download, filtering, accounting]
plan_gates: ["invoices"]
created: 2026-06-10
updated: 2026-12-11
source_count: 7
---
# Invoices bulk download — scope

> Part of [[orders-invoices-download]]. See the hub for related aspects (entry point, sync/async, rendering, permissions/plan).

## Purpose

Documents **which** invoices go into the ZIP. The bundle contains the invoices the [[orders-invoices]] list shows under its applied filters. There is no separate date-range picker and no per-row selection.

## Where to find it

The scope comes from the [[orders-invoices-list-filters|filter panel]] on [[orders-invoices]] (the filter chips + the search box). The **Download** button in the header (see [[invoices-download-entry-points]]) forwards whatever the list currently shows.

## What the merchant can do here

- **Filter the on-screen list** — by **Date** (Between / Exactly / Before / After; the order's **placement date**, not the invoice-issue date — see [[orders-invoices-list-filters]]), **Customer**, **Credit note**, or the **search box** (order / invoice number, customer name).
- **Download everything** — leave the list unfiltered; Download then bundles the whole invoiced set from the start.

### What the merchant CANNOT do here

- Pick individual rows — there is no per-row selection on this list; scope is filter-based, not selection-based.

## Settings & fields

The scope controls are the list's own filters and search box — the full field table lives on [[orders-invoices-list-filters]]. This page only describes how the Download button consumes them:

- **Filter applied to the download** — the filters in place when Download is clicked are kept with the verification step and applied to the bundle.
- **No filter → everything** — with nothing applied, the action covers every invoiced order.

## Business rules

### Scope — the filtered list

The filters applied when Download is clicked (date / credit-note / customer / search) scope the bundle, since 27 July 2026; before, the bundle contained every invoiced order whatever the filter. The button does not depend on ticked rows (there is no row selection) and there is no header date-range picker.

### Unfiltered list downloads everything

With no filter applied, the action's base set is every invoiced order (orders that have an `invoice_number`). On a large store this is a "download everything" job that goes async — see [[invoices-download-sync-async]].

### Empty scope returns a specific error

If the applied filters match zero invoices, the action returns `status: error` with the message *"No targeted orders nor all"* (keyed `global.err.invoice.no_targeted_orders_nor_all`). This is distinct from a failure — it means the filter scope is empty, not that the operation broke. Nothing is downloaded or queued.

### Only invoiced orders are ever in scope

The list — and therefore any download from it — only ever contains orders that already have an invoice number. Orders without an invoice are never included.

## Open questions

(none.)

## Related

- [[orders-invoices-download]] — hub.
- [[orders-invoices]] — parent invoices list where the filters live.
- [[orders-invoices-list-filters]] — the filter panel + search box that define the scope (and the placement-date note).
- [[invoices-download-sync-async]] — how the scoped count decides sync vs async delivery.
- [[invoice]] — entity page (`invoice_number`, `invoice_date`).
