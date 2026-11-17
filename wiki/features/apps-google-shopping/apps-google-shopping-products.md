---
type: feature
nav_path: "Apps → Google Shopping → Products"
route_name: apps.google_shopping.products
route_path: /admin/apps/google_shopping/products
aliases: ["Google Shopping Products", "GMC products", "Google Shopping product list"]
tags: [apps, google, shopping, products, sync-status]
plan_gates: ["google_shopping"]
created: 2026-05-21
updated: 2026-11-17
source_count: 2
---
# Google Shopping → Products

> Part of [[apps-google-shopping]]. See the hub for the other aspects (settings, attributes, status, auto-sync, feed formatter, batch upload).

Aspect pages:

- [[apps-google-shopping-products-disapprovals]] — reading why Google rejected a product (**Show details**), the common reasons and fixes, and the approval cycle.

## Purpose

The **Products** tab shows the **per-product sync status with Google Merchant Center (GMC)**. For each product pushed to Google Shopping it shows the approval status (Approved / Pending / Disapproved / Item disapproved), the last sync timestamp, the disapproval reason, and a pre-push validity check (does the product have all required attributes for its category?). Merchants use it to audit which products are live, find rejected products and understand why, re-sync after fixes, and push fresh batches.

Rows are **per variant, not per parent product**: a product with several variants shows one row per variant (Google treats each as a distinct offer, linked to the parent via `item_group_id`), with the variant attributes (size / colour / etc.) next to the parent name.

## Where to find it

Sidebar → Apps → Google Shopping → **Products tab**. Route: `/admin/apps/google_shopping/products`.

## What the merchant can do here

### Information banner (top)

Always visible: *"It may take time for changes to be reflected in the Google Merchant Center."* — sets expectations about Google's processing lag.

### Active-task warning banner

When an upload task is running, an additional warning appears: *"You currently have an active task to import products into Google Merchant Center. To start a new task, you must stop the current one or wait for it to complete."* While a batch upload is in progress the **+ Add products** button is also disabled, enforcing one-at-a-time uploads.

### Products data table

| Column | Notes |
|---|---|
| **Product name** | The CloudCart product name + thumbnail, plus the variant sub-name. |
| **GMC status** | Approved / Pending / Disapproved / Item disapproved, and **Not in Google** when Google no longer holds the product (deleted, expired or never processed). |
| **Validity / error message** | Whether the product passes pre-push validation; Google's errors surfaced inline with a **Show details** drill-down link. |
| **Last sync** | Timestamp of the most recent push attempt. |
| **Actions** | **Update product** (re-sync one variant — icon spins while in flight), Edit (jumps to the [[products-products]] editor), Delete (with confirmation). |

The table sorts by **Uploaded at** and **Updated at** only (no sorting by Google status, name, or error).

### Search

The search box matches three columns: parent product name, variant **SKU**, and variant **barcode** (GTIN/EAN). There is currently no Google-status filter dropdown — that filter is disabled.

### Bulk actions

Multi-select, then choose from exactly three bulk actions:
- **Add destination** — append a Google destination to the selected products.
- **Remove destination** — remove a destination from the selected products.
- **Refresh status** — re-fetch the latest Google approval status + error.

Add/Remove destination open a **Select destination** popup: a single-select of the four destinations (Free listings / Shopping ads / Surfaces across Google / Dynamic remarketing) plus Cancel / Save. On Save the toast *"Updating destination in progress, please wait"* appears and the update runs asynchronously. Toggling destinations is the closest thing to a "pause" — products stay registered with Google but appear only on the chosen destinations.

### + Add products (upload modal)

The **+ Add products** button opens a right-side slide-over with two sections (see [[apps-google-shopping-batch-upload]] for the full batch flow):

- **Product filter** — a *Filter by product group* dropdown: `All products`, `Filter by category`, `Filter by manufacturer`, `Filter by products`, or `Filter by collection`. Depending on the choice, one conditional autocomplete multi-select appears (categories / manufacturers / products / collections).
- **Destinations + size system** — *Included destinations* (multi-select tags of the four Google destinations) and *Size system* (single-select; 11 options: EU, US, UK, FR, DE, IT, JP, AU, BR, CN, MEX).

On submit, a *"The task has been successfully started"* toast appears and the merchant is auto-routed to the **Status tab**; field-level errors surface on failure.

### What the merchant CANNOT do here
- Edit product data inline — jump to [[products-products]], fix the record, then re-sync.
- Bypass Google's policy rejections (banned categories, regulated products).
- Start a new bulk upload while one is in progress.

## Settings & fields

### Per-product Google state

Each row carries the GMC status, the last sync timestamp, the pre-push validity result, and the disapproval/error reasons. Only the **current** state is kept — there is no disapproval history; once a product passes re-sync, the previous error is cleared.

### Show details and disapproval reasons

A row with an error has a **Show details** link that opens Google's reasons, one card per error. The drill-down and the common reasons with their fixes are on [[apps-google-shopping-products-disapprovals]].

## Business rules

### One concurrent bulk upload

The platform enforces ONE concurrent bulk upload task — protecting against Google API rate-limit violations and inconsistent state when two uploads race on the same product. The merchant must stop or finish the current task first (the **+ Add products** button stays disabled until then).

### Async batch processing

Bulk uploads run as background tasks: the merchant queues the upload and can navigate away; progress is visible in [[apps-google-shopping-status]]. Bulk delete also runs asynchronously, in batches.

### Per-product approval cycle

Google checks each uploaded product and approves or disapproves it with its own verbatim reason; the merchant fixes the product and re-syncs. The cycle, and the lack of a disapproval export, are on [[apps-google-shopping-products-disapprovals]].

### Refresh status is merchant-triggered

Since 16.11.2026: a product Google answers "not found" for shows **Not in Google** instead of staying on the *Under review* written at upload; on stores using the **Merchant API** ([[apps-google-shopping-settings]]) **Refresh status** actually changes the row (it used to read nothing, so the status never moved) and the status is collapsed from Google's per-country lists: approved anywhere = **Approved**, else disapproved = **Disapproved**, else pending = **Pending**, none = **Not Showing**. **Remove destination** now really leaves that destination out (it used to stay included).

The screen does not auto-poll Google. The merchant requests fresh statuses via the **Refresh status** bulk action. On WebSocket-enabled plans the rows update in place as each result returns (status flips from "Under review" to "Approved" / "Disapproved" without a reload); otherwise refresh manually.

### Delete removes the Google listing only

Deleting a row (per-row Delete with confirmation, or bulk Delete) removes the listing from Google Merchant Center and the local row. The **CloudCart product itself is NOT touched.**

### Permission
Standard apps permission scope.

## Related

- [[apps-google-shopping]] — Google Shopping hub.
- [[apps-google-shopping-settings]] — OAuth + config.
- [[apps-google-shopping-attributes]] — attribute mapping (required for approval).
- [[apps-google-shopping-status]] — overall feed status.
- [[apps-google-shopping-products-disapprovals]] — disapproval drill-down and reasons.
- [[products-products]] — source product editor.

## Open questions

(None currently outstanding for this page.)
