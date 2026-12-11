---
type: feature
nav_path: "Apps → Google Shopping → Products"
route_name: apps.google_shopping.products
route_path: /admin/apps/google_shopping/products
aliases: ["Google Shopping Products", "GMC products", "Google Shopping product list", "Uploaded products", "Re-send to Google", "Has error filter", "Google Shopping destination filter"]
tags: [apps, google, shopping, products, sync-status]
plan_gates: ["google_shopping"]
created: 2026-05-21
updated: 2026-12-11
source_count: 3
---
# Google Shopping → Products

> Part of [[apps-google-shopping]]. See the hub for the other aspects (settings, attributes, status, auto-sync, feed formatter, batch upload).

Aspect pages:

- [[apps-google-shopping-products-statuses]] — what each status means, the daily refresh, **Refresh status**, rows of deleted variants.
- [[apps-google-shopping-products-disapprovals]] — reading why Google rejected a product (**Show details**), the common reasons and fixes, and the approval cycle.
- [[apps-google-shopping-account-issues]] — the **Your products in Google** card above the table: account-wide counts and **What to fix**.

## Purpose

The **Products** tab shows the **per-product sync status with Google Merchant Center (GMC)**. For each product pushed to Google Shopping it shows the status ([[apps-google-shopping-products-statuses]]), the last sync timestamp, the disapproval reason, and a pre-push validity check (does the product have all required attributes for its category?). Merchants use it to audit which products are live, find rejected products and understand why, re-sync after fixes, and push fresh batches.

Rows are **per variant, not per parent product**: a product with several variants shows one row per variant (Google treats each as a distinct offer, linked to the parent via `item_group_id`), with the variant attributes (size / colour / etc.) next to the parent name.

## Where to find it

Sidebar → Apps → Google Shopping → **Products tab**. Route: `/admin/apps/google_shopping/products`.

## What the merchant can do here

### Information banner (top)

Above it, once Google reports anything for the account, the **Your products in Google** card ([[apps-google-shopping-account-issues]]). Always visible: *"It may take time for changes to be reflected in the Google Merchant Center."* — sets expectations about Google's processing lag.

### Active-task warning banner

When an upload task is running, an additional warning appears: *"You currently have an active task to import products into Google Merchant Center. To start a new task, you must stop the current one or wait for it to complete."* While a batch upload is in progress the **+ Add products** button is also disabled, enforcing one-at-a-time uploads.

### Products data table

| Column | Notes |
|---|---|
| **Product name** | The CloudCart product name + thumbnail, plus the variant sub-name. |
| **Status** | Under Review / Pending / Approved / Disapproved / Not in Google, or CloudCart's own **Error** / **Product error** after a failed upload — see [[apps-google-shopping-products-statuses]]. |
| **Validity / error message** | Whether the product passes pre-push validation; Google's errors surfaced inline with a **Show details** drill-down link. |
| **Last sync** | Timestamp of the most recent push attempt. |
| **Actions** | **Update product** (re-sends one variant — shown on rows that reached Google; icon spins while in flight), Edit (jumps to the [[products-products]] editor), Delete (with confirmation). |

The table sorts by **Uploaded at** and **Updated at** only (no sorting by Google status, name, or error).

### Search and filters

The search box matches three columns: parent product name, variant **SKU**, and variant **barcode** (GTIN/EAN). Filters:

- **Status** — Under Review, Pending, Approved, Disapproved, Not in Google, Error, Product error, Not Showing.
- **Has error** — Yes / No.
- **Destination** — Free listings, Shopping ads, Dynamic remarketing.

### Bulk actions

Multi-select, then choose:
- **Add destination** — append a Google destination to the selected products.
- **Remove destination** — remove a destination from the selected products.
- **Re-send to Google** — sends the selected rows' products again, in full, as a background task with each row's own destinations kept (toast *"The task has been successfully started"*). It shows on the Status tab and in its **Upload history** as *Selected products*.
- **Refresh status** — re-reads the latest Google status and errors ([[apps-google-shopping-products-statuses]]).
- **Delete** — removes the listings from Google, in batches.

Add/Remove destination open a **Select destination** popup: a single-select of the three destinations (Free listings / Shopping ads / Dynamic remarketing) plus Cancel / Save. On Save the toast *"Updating destination in progress, please wait"* appears and the update runs asynchronously. Toggling destinations is the closest thing to a "pause" — products stay registered with Google but appear only on the chosen destinations.

### + Add products (upload modal)

The **+ Add products** button opens a right-side slide-over with two sections (see [[apps-google-shopping-batch-upload]] for the full batch flow):

- **Product filter** — a *Filter by product group* dropdown: `All products`, `Filter by category`, `Filter by manufacturer`, `Filter by products`, or `Filter by collection`. Depending on the choice, one conditional autocomplete multi-select appears (categories / manufacturers / products / collections).
- **Destinations + size system** — *Included destinations* (multi-select tags of the three Google destinations) and *Size system* (single-select; 11 options: EU, US, UK, FR, DE, IT, JP, AU, BR, CN, MEX).
- **Re-send already uploaded products** — switch, off by default: also sends the products uploaded before, in full.

On submit, a *"The task has been successfully started"* toast appears and the merchant is auto-routed to the **Status tab**; field-level errors surface on failure.

### What the merchant CANNOT do here
- Edit product data inline — jump to [[products-products]], fix the record, then re-sync.
- Bypass Google's policy rejections (banned categories, regulated products).
- Start a new bulk upload while one is in progress.

## Settings & fields

### Per-product Google state

Each row carries the status, the last sync timestamp, the pre-push validity result, and the disapproval/error reasons. Only the **current** state is kept; once a product passes re-sync, the previous error is cleared. What sets and refreshes the status is on [[apps-google-shopping-products-statuses]].

### Show details and disapproval reasons

A row with an error has a **Show details** link that opens Google's reasons, one card per error. The drill-down and the common reasons with their fixes are on [[apps-google-shopping-products-disapprovals]].

## Business rules

### One concurrent bulk upload

Only one bulk upload runs at a time; **+ Add products** stays disabled until the current one is stopped or finished.

### Async batch processing

Bulk uploads run as background tasks: the merchant queues the upload and can navigate away; progress is visible in [[apps-google-shopping-status]]. Bulk delete also runs asynchronously, in batches.

### Statuses refresh daily and on request

Google's status for every uploaded row is re-read once a day in the background, and on demand with **Refresh status**. Rows of a failed upload keep their error. Details on [[apps-google-shopping-products-statuses]].

### Delete removes the Google listing only

Deleting a row (per-row Delete with confirmation, or bulk Delete) removes the listing from Google Merchant Center and the local row. The **CloudCart product itself is NOT touched.** A row that never reached Google (no Google id) is simply removed.

### Permission
Standard apps permission scope.

## Related

- [[apps-google-shopping]] — Google Shopping hub.
- [[apps-google-shopping-settings]] — OAuth + config.
- [[apps-google-shopping-attributes]] — attribute mapping (required for approval).
- [[apps-google-shopping-status]] — overall feed status.
- [[apps-google-shopping-products-disapprovals]] — disapproval drill-down and reasons.
- [[apps-google-shopping-products-statuses]] — status values and refresh.
- [[apps-google-shopping-account-issues]] — account-wide counts and blocking issues.
- [[products-products]] — source product editor.

## Open questions

(None currently outstanding for this page.)
