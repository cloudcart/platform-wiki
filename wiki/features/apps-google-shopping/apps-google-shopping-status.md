---
type: feature
nav_path: "Apps → Google Shopping → Status"
route_name: apps.google_shopping.status
route_path: /admin/apps/google_shopping/status
aliases: ["Google Shopping Status", "GMC feed status", "Google Shopping progress", "Upload history", "Google Shopping upload log", "who started the Google upload"]
tags: [apps, google, shopping, status, progress, sync]
plan_gates: ["google_shopping"]
created: 2026-05-21
updated: 2026-12-11
source_count: 2
---
# Google Shopping → Status

> Part of [[apps-google-shopping]]. See the hub for the other aspects (settings, attributes, products, auto-sync, feed formatter, batch upload).

## Purpose

The **Status** tab follows the **bulk uploads** to Google Merchant Center: the progress of the current run with its **Stop** control, and the **Upload history** of earlier runs. Per-product statuses are on [[apps-google-shopping-products]]; what Google reports for the whole account is the **Your products in Google** card on the Overview and Products tabs ([[apps-google-shopping-account-issues]]).

## Where to find it

Sidebar → Apps → Google Shopping → **Status tab**. Route: `/admin/apps/google_shopping/status`.

## What the merchant can do here

### Progress monitor + Stop control (top)

The top module monitors the current feed task and exposes a single control:
- **Active state** (`is_active`) — is a sync currently running?
- **Stop button** — appears only when `is_active` is true; clicking it halts the in-flight sync. The merchant **cannot start** a fresh batch from this tab — to begin an upload they go to the **Products tab → + Add products** to open the upload modal. The Status tab is a read-only progress monitor plus a Stop control.

The progress module (shown once a sync has ever run) displays:
- Title *"Uploading products to Google merchant center"*.
- A large **{progress}% completed** badge.
- A right-aligned counter *"{complete} of {total}"* when both values are present.
- A green progress bar.
- A status message under the bar, computed from state: *"Task complete"* (progress 100), *"Task not active"* (not active), *"Collecting information for the products"* (active and below 100), or *"Task not started"*.
- **Last execution:** `started_at` and **Last completion:** `completed_at` (blank when the sync has not finished).

This is the merchant's window into the ongoing batch upload to GMC.

### Upload history

Below the progress module, the **Upload history** card lists the most recent runs (the newest 50; the store keeps its last 200), newest first, or *No uploads yet*:

| Column | Shows |
|---|---|
| **Started** | Start date and time. |
| **Started by** | The admin (name and e-mail); *GraphQL* (with the admin's name and e-mail when known) for a run started through the API; *CLI* for a run started from the command line. |
| **Products** | The filter (*All products*, *Filter by category*, *Filter by manufacturer*, *Filter by products*, *Filter by collection*, or *Selected products* for **Re-send to Google**), the product count, and *Re-send* when already uploaded products were sent again. |
| **Sent** / **Failed** | Variants Google accepted and refused. |
| **Result** | *Completed* with the time, *Stopped* with the time and who stopped it, or *In progress*. |

The card re-reads when a run finishes or is stopped. The history stays when the app is uninstalled and reinstalled.

### What the merchant CANNOT do here
- Edit per-product data — drill into [[apps-google-shopping-products]] for per-product actions.
- Start a fresh batch upload — use the Products tab.

## Settings & fields

### Status data

The Status data is exactly five fields:

| Field | Notes |
|---|---|
| **is_active** | Whether a sync is currently running (true only when an export has started but not yet completed). |
| **progress** | Percent complete, 0–100. Reflects completed export jobs out of total jobs, not products. |
| **total_products** | Count of products targeted for this export. |
| **started_at** | Timestamp the current / last export began. |
| **completed_at** | Timestamp the export finished; cleared when a new export starts. |

### Active-state semantics
- `is_active = true`: sync currently running. Stop button visible.
- `is_active = false`: no active sync. Stop button hidden / disabled.

## Business rules

### Live progress — auto-polls every 10 seconds while active

While a batch upload is active (`is_active` true), the Status tab refreshes progress automatically every **10 seconds** — no manual reload needed. When the batch completes (`is_active` flips to false), polling stops automatically. There is no admin email or per-disapproval notification. Product statuses from Google refresh once a day and on **Refresh status** ([[apps-google-shopping-products-statuses]]).

### Stopping cancels the upload cooperatively

Clicking Stop cancels the in-flight batch and clears its tracking. Cancellation is cooperative — already-queued chunks may finish before they detect the stop — but the merchant can start a new export immediately without waiting for in-flight work to drain. If the stop request comes back rejected (the export already completed), the page shows a localized message such as *"Cannot stop the export — already completed"*.

### Export runs in 10-product chunks

The upload is split into batches of up to 10 products each. For a 5,000-product feed that is 500 queued chunks, so the **progress percentage reflects completed chunks out of total chunks, not products** — large feeds can sit at the same percentage for a while between steps.

### Robots.txt auto-updated on install

When Google Shopping is installed, Googlebot allow rules are appended to the saved `robots.txt` body, where they show in the editor card like any other text ([[seo-robots-served-file]]).

### Side effects of viewing
- The progress and history come from CloudCart's own records; the initial-review warning above the tabs reads Google's account status at most once an hour ([[apps-google-shopping-account-issues]]).

### Permission
Standard apps permission scope.

## Related

- [[apps-google-shopping]] — Google Shopping hub.
- [[apps-google-shopping-account-issues]] — account-wide counts and what to fix.
- [[apps-google-shopping-settings]] — OAuth + config.
- [[apps-google-shopping-attributes]] — attribute mapping (drives approval rate).
- [[apps-google-shopping-products]] — per-product detail (filter to disapproved).
- [[plan]] — plan-feature limits (Google Shopping is plan-gated).

## Open questions

(None currently outstanding for this page.)
