---
type: feature
nav_path: "Apps → N18 Audit"
route_name: apps.n18_audit.overview
route_path: /admin/apps/n18_audit, /admin/apps/n18_audit/list
aliases: ["N18 Add new period", "generate N18 XML", "download N18 file", "N18 backfill past month", "regenerate N18 period", "N18 file list", "генериране на XML Н-18", "нов период Н-18"]
tags: [apps, administration, fiscal, audit, compliance, bulgaria, export]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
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

1. The merchant presses **Add new period**. When the company registration number (EIK, `company_bulstat`) is empty in the invoicing company details, a **Company data** panel opens first (*"Your company registration number (EIK) and details are required to generate the audit file."*); saving it saves the same company details as [[settings-invoicing-issuer-block]] and continues to the month picker.
2. The merchant picks a reporting month (e.g., `2026-04`) and saves. If no order of that month qualifies as a sale, nothing is queued and the modal shows *"There are no orders for this period, so an audit file cannot be created."*; if the EIK is still empty, *"Please fill in your company details before generating an audit file."*
3. CloudCart queues a background task that selects the month's sales and reversals (the rules are on [[apps-n18-audit-report-contents]]) and emits the Annex 38 XML (`dec_audit.xsd` schema, Windows-1251 encoding).
4. The file is stored in CloudCart; the merchant is notified by in-app alert (`"A task to generate an XML file has started. When task done, you'll be notified."`).
5. The merchant downloads the XML from the list view and uploads it to the NAP portal manually.

The list shows one row per generated file: **ID #**, **Name**, **Period** (first – last day of the month), **Last modified**, and the **Validate**, download and delete actions. **Validate** checks the stored file in the browser against the NAP schema and the file's own sum rules and lists errors and warnings per order (*"The file is valid"* when there are none). When the store's file storage is nearly full, **Add new period** opens the storage purchase window instead (*"Storage space at 100%, you cannot upload any more files or generate files. You need to purchase more storage space to proceed generating."*, see [[plan-feature]]); after the purchase it continues to the month picker.

### "Add new period" modal (single-month picker)

A right-side slide-out modal with one month-picker input (`MM-YYYY`) and a static notice: *"…This file cannot be generated in real time and you will need to wait for it to be generated. This process usually takes a few minutes. The generation process may take several hours under load."* Buttons: **Cancel** (closes), **Save** (POSTs `period` to `/admin/api/n18_audit/create`). On the API response:
- `status === 'error'` shows the returned `msg` as a toast and keeps the modal open.
- Success shows a confirmation toast and closes the modal.
- Validation errors on `period` render under the picker (e.g., missing or wrongly formatted month).

Each save creates one period entry. To backfill, the merchant repeats the flow per month. The N18 Audit **install** date does not matter — the file is built from **orders whose status changed in that month**, so a past period still has its sales / reversals. The only invoicing caveat is that each sale's **document number** is drawn from invoicing, so invoicing should have been active back then for a fully compliant file (see "The document number comes from invoicing" on [[apps-n18-audit-report-contents]]).

## Business rules

### Regenerating a period creates a new file

Each generation of a month produces a **new, separate file** (its name carries the generation timestamp) — it does **not** overwrite the previous one. If the merchant regenerates a month, **both** files exist; the merchant downloads the correct one and deletes the obsolete file manually. (Starting a new generation for a period cancels any generation of that period still in progress.) The new file takes the sales already stamped with that month again, plus any that qualified since; sales stamped with another month stay out.

### A stored file keeps the values it was generated with

The XML is written once, at generation, and stored; downloading streams that stored file. The UIN, the store address, the EIK, the return method, the terminal numbers and provider IDs, and the orders' data are those of the moment of generation. A later change to the settings, the company details or the store's primary domain reaches a file only by generating the month again. The downloaded file is named `n18_audit-<store host>-<generation date and time>.xml`.

### Deleting a file

Deleting removes the file from CloudCart's storage only. The month stamps on the orders it held stay, so those sales are not pulled into another month's file; generating the same month again takes them again.

## Related

- [[apps-n18-audit]] — hub.
- [[apps-n18-audit-report-contents]] — which orders the file holds and how they are written.
- [[apps-n18-audit-settings]] — the UIN and the other settings the file uses.

## Open questions

(none — questions about merchant-facing behaviour have been resolved against backend)
