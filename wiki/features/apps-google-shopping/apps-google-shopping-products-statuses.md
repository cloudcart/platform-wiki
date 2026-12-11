---
type: feature
nav_path: "Apps → Google Shopping → Products → Status column"
route_name: apps.google_shopping.products
route_path: /admin/apps/google_shopping/products
aliases: ["Google Shopping product status", "Under Review", "Not in Google", "Google Shopping Error status", "Product error", "Refresh status", "Google Shopping statuses refresh daily", "status stuck Under Review", "products missing from Merchant Center", "Update product"]
tags: [apps, google, shopping, products, sync-status]
plan_gates: ["google_shopping"]
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---
# Google Shopping → Products: row statuses and refresh

> Part of [[apps-google-shopping]], an aspect of [[apps-google-shopping-products]].

## Purpose

What each value in the **Status** column of the uploaded-products table means, where it comes from, and when it changes: at upload, once a day by itself, on **Refresh status**, and on a row's **Update product**. The table, its filters and bulk actions are on [[apps-google-shopping-products]]; why Google rejected a product is on [[apps-google-shopping-products-disapprovals]].

## Where to find it

Sidebar → Apps → Google Shopping → **Products tab** (`/admin/apps/google_shopping/products`) → the **Status** column. The same values are the options of the table's **Status** filter.

## What the merchant can do here

- Read each variant's status and filter the table by it.
- Ask Google for the current status of selected rows with the **Refresh status** bulk action (toast *"A status update task has been started"*).
- Re-send one variant with the row's **Update product** icon (shown on rows that reached Google). It confirms *"The product was sent to Google"* and the row takes the status and errors Google returned, or it reports the upload error.

## Settings & fields

### Status values

| Status | Written by | Meaning |
|---|---|---|
| **Under Review** | Upload, refresh | Google holds the product but has not evaluated it for any destination yet. |
| **Pending** | Refresh | Google is still checking it for a destination. |
| **Approved** | Refresh | Approved for at least one country. |
| **Disapproved** | Refresh | Disapproved, with Google's reasons in **Show details**. |
| **Not in Google** | Refresh | Google answered that it does not hold the product: deleted, expired, or never processed. |
| **Error** | Upload | Google refused this product on upload; the reason is in **Show details**. |
| **Product error** | Upload | The whole upload request failed; every product in it gets the message. |
| **Not Showing** | — | Kept only on rows written before *Under Review* replaced it. |

Upload and refresh write the same spelling, **Under Review**.

### How a status is decided

Google reports approved, pending and disapproved countries per program. The row's status takes **Shopping ads** and **free listings** first when Google reports either, then: approved anywhere → **Approved**; else disapproved → **Disapproved**; else pending → **Pending**; nothing reported → **Under Review**. A product approved only for dynamic remarketing (display ads) is therefore not **Approved** while Shopping ads or free listings disapprove it.

## Business rules

### Statuses refresh by themselves once a day

Every store with the app installed and a Google account connected re-reads the status of all its uploaded rows once a day in the background. A product removed from Merchant Center outside CloudCart (deleted there, expired, or dropped by Google) turns **Not in Google** within a day. A store whose app is installed but not connected skips the read; uninstalling the app ends the daily task.

### Refresh status keeps upload errors

A row whose last upload failed (**Error** or **Product error**) keeps its status and message when Google answers that it does not hold the product; that is the expected result of the failed upload, and the message says why it failed. Any other row Google does not hold turns **Not in Google**.

### Live update on WebSocket-enabled plans

While the Products tab is open, rows change in place as each refreshed status arrives; otherwise reload the page.

### A row's history is not kept

Each row holds the current status and the last errors only. What each upload run sent and how many failed is on the **Upload history** card ([[apps-google-shopping-status]]).

### Rows of deleted variants

A variant deleted on its own (an option removed from the product, a GraphQL delete, a cleanup) is taken out of Google and its row removed, with or without automatic updates. If Google refuses the delete, the row stays with the error and the delete can be retried from the table. A row whose variant is already gone is listed under the product's name (or Google's id), and **Delete** and **Re-send to Google** still work on it. A deleted product's offers leave Google with the product ([[apps-google-shopping-auto-sync]]).

### Why a product stays Under Review

Google evaluates nothing until the Merchant Center account has passed its initial review, and it evaluates products only in the languages it supports for Shopping, which is why Bulgarian stores send their products as English ([[apps-google-shopping-feed-formatter]]). The account's state is on [[apps-google-shopping-account-issues]].

## Related

- [[apps-google-shopping]] — hub.
- [[apps-google-shopping-products]] — the table, filters and bulk actions.
- [[apps-google-shopping-products-disapprovals]] — **Show details**.
- [[apps-google-shopping-account-issues]] — account-wide counts and blocking issues.
- [[apps-google-shopping-status]] — upload progress and history.

## Open questions

None.
