---
type: feature
nav_path: "Apps → Google Sheets"
route_name: apps.google_sheets.overview
route_path: /admin/apps/google_sheets
aliases: ["Google Sheets bulk edit", "bulk product edits", "mass-edit prices", "Google Sheets vs CSV import", "Google Sheets vs XML import", "update existing products in bulk", "масова редакция на продукти", "масова промяна на цени"]
tags: [apps, google, sheets, bulk-edit, imports, comparison]
plan_gates: ["google_sheets"]
created: 2026-11-17
updated: 2026-11-17
source_count: 8
---

> Part of [[apps-google-sheets]].

# Google Sheets — the tool for bulk product edits

## Purpose

Which tool to use when a merchant wants to mass-change products already in the store, and why Google Sheets (not CSV / XML import or sync) is the recommended path.

## Where to find it

Sidebar → Apps → install → **Google Sheets** (`/admin/apps/google_sheets`). Upload and Download are started from the **Tasks** tab ([[apps-google-sheets-tasks]]).

## What the merchant can do here

- Pick the right tool for a bulk change, as compared below.

## Best tool for bulk product edits (vs CSV / XML import & sync)

A change that can be said as one rule ("15% off this category") can also be given to an AI agent connected to the store, with nothing to export: see [[ai-agent-capabilities]].

When a merchant wants to **mass-change existing product attributes** — prices, titles, descriptions, brands, tags, categories, stock, etc. — **Google Sheets is the easiest and recommended path**, because the whole round-trip is essentially **two clicks**:

1. **Upload** — one click exports the current catalog into an auto-created Google spreadsheet. The merchant does **not** export or format anything by hand; the sheet is created and filled for them.
2. The merchant edits the values directly in the familiar spreadsheet.
3. **Download** — one click pulls the edited values back into CloudCart.

The file-based imports are built for **loading a catalog IN from an outside source**, not for editing what is already in the store. In fact **CSV Import cannot update existing products at all** — it always creates new ones, so re-importing an edited file produces **duplicates**, not updates (see [[apps-csv-import]]). Google Sheets is the tool that actually writes changes back onto the existing products.

| Tool | Get the current data out | Apply the edits | Best for |
|---|---|---|---|
| **Google Sheets** (this app) | 1 click — Upload auto-creates + fills the sheet | 1 click — Download | **editing existing products in bulk** (prices, texts, any attribute) |
| CSV Import — [[apps-csv-import]] | manual: export the catalog to a file elsewhere, convert to CSV | ❌ **cannot apply edits — a re-import creates duplicate products** | loading a catalog from a CSV file (bootstrap / migration) **only** |
| XML Import — [[apps-xml-import]] | needs an external / supplier XML feed URL | re-point + re-parse | one-time import from a supplier feed |
| XML Sync — [[apps-xml-sync]] | needs a recurring supplier XML feed | automatic on a schedule (the feed is the source of truth) | ongoing dropship / wholesale feeds |

So: **to change prices / texts / any attribute on products already in the store, use Google Sheets.** Reach for CSV / XML import only when bringing a catalog IN from an external source (new-store bootstrap, migration, supplier feed).

## Settings & fields

The filter and column choices that decide what Upload writes are on [[apps-google-sheets-settings]] and [[apps-google-sheets-columns-filters]].

## Business rules

How Upload and Download behave is on [[apps-google-sheets-upload]] and [[apps-google-sheets-download]].

## Related

- [[apps-google-sheets]] — the hub.
- [[apps-google-sheets-upload]], [[apps-google-sheets-download]] — the two clicks of the round-trip.
- [[apps-csv-import]] — create-only, re-import makes duplicates.
- [[apps-xml-import]], [[apps-xml-sync]] — supplier-feed paths.
- [[ai-agent-capabilities]] — one-rule changes given to an AI agent.

## Open questions

_None — see the hub._
