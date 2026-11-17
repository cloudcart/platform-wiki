---
type: feature
nav_path: "Apps → N18 Audit"
route_name: apps.n18_audit.overview
route_path: /admin/apps/n18_audit, /admin/apps/n18_audit/list
aliases: ["N18 Add new period", "generate N18 XML", "download N18 file", "N18 backfill past month", "regenerate N18 period", "N18 file list", "генериране на XML Н-18", "нов период Н-18"]
tags: [apps, administration, fiscal, audit, compliance, bulgaria, export]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 3
---

> Part of [[apps-n18-audit]].

# N18 Audit — generating and downloading the monthly file

## Purpose

How a month's N18 audit file is generated, listed, downloaded and regenerated: the **Add new period** modal, the background task that builds the XML, the file list, and what happens when the same month is generated again. What the file contains is on [[apps-n18-audit-report-contents]].

## Where to find it

Sidebar → Apps → **N18 Audit** → the list of generated files (`/admin/apps/n18_audit/list`), with the **Add new period** button.

## What the merchant can do here

- Add a reporting period (single month) and generate its XML audit file.
- Download a generated XML and upload it to the NAP portal manually.
- Delete an obsolete file.
- Backfill any past month, one month at a time.

## Settings & fields

### Generate-and-download flow

1. The merchant picks a reporting month (e.g., `2026-04`) via the **Add new period** modal and saves.
2. CloudCart queues a background task that gathers all paid + refunded orders for that month and emits the Annex 38 XML (`dec_audit.xsd` schema, Windows-1251 encoding).
3. The file is stored in CloudCart; the merchant is notified by in-app alert (`"A task to generate an XML file has started. When task done, you'll be notified."`).
4. The merchant downloads the XML from the list view and uploads it to the NAP portal manually.

The list view shows one entry per period, each with `period`, `name` (e.g., "N18 Audit 2026-04 - 2026-05-22 14:23:11.xml"), `size`, `created_at`, `downloadUrl`.

### "Add new period" modal (single-month picker)

A right-side slide-out modal with one month-picker input (`MM-YYYY`) and a static notice that the XML cannot be generated in real-time and may take "several hours under load." Buttons: **Cancel** (closes), **Save** (POSTs `period` to `/admin/api/n18_audit/create`). On the API response:
- `status === 'error'` shows the returned `msg` as a toast and keeps the modal open.
- Success shows a confirmation toast and closes the modal.
- Validation errors on `period` render under the picker (e.g., missing or wrongly formatted month).

Each save creates one period entry. To backfill, the merchant repeats the flow per month. The N18 Audit **install** date does not matter — the file is built from **orders whose status changed in that month**, so a past period still has its sales / reversals. The only invoicing caveat is that each sale's **document number** is drawn from invoicing, so invoicing should have been active back then for a fully compliant file (see "The document number comes from invoicing" on [[apps-n18-audit-report-contents]]).

## Business rules

### Regenerating a period creates a new file

Each generation of a month produces a **new, separate file** (its name carries the generation timestamp) — it does **not** overwrite the previous one. If the merchant regenerates a month, **both** files exist; the merchant downloads the correct one and deletes the obsolete file manually. (Starting a new generation for a period cancels any generation of that period still in progress.) The new file takes the sales already stamped with that month again, plus any that qualified since; sales stamped with another month stay out.

## Related

- [[apps-n18-audit]] — hub.
- [[apps-n18-audit-report-contents]] — which orders the file holds and how they are written.
- [[apps-n18-audit-settings]] — the UIN and the other settings the file uses.

## Open questions

(none — questions about merchant-facing behaviour have been resolved against backend)
