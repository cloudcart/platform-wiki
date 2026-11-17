---
type: feature
nav_path: "Apps → Google Shopping → Products"
route_name: apps.google_shopping.products
route_path: /admin/apps/google_shopping/products
aliases: ["Google Shopping disapprovals", "GMC disapproved products", "Show details disapproval", "why was my product rejected by Google", "Missing required attribute gtin", "Google Shopping approval cycle", "отхвърлени продукти Google Shopping"]
tags: [apps, google, shopping, products, sync-status, disapprovals]
plan_gates: ["google_shopping"]
created: 2026-11-17
updated: 2026-11-17
source_count: 2
---
# Google Shopping → Products: disapprovals

> Part of [[apps-google-shopping]], an aspect of [[apps-google-shopping-products]].

## Purpose

How the merchant reads **why Google rejected a product** on the Products tab, the reasons that come up most often with their fixes, and how the approval cycle runs after an upload. The table, search, bulk actions and upload modal are on [[apps-google-shopping-products]].

## Where to find it

Sidebar → Apps → Google Shopping → **Products tab** (`/admin/apps/google_shopping/products`) → a row's **Show details** link.

## What the merchant can do here

- Open **Show details** on a row with an error and read Google's reason per destination.
- Fix the product (or its attribute mapping) and re-sync it with **Update product**.

## Settings & fields

### Show details — disapproval drill-down

When a row has an error, the error column shows a clickable **Show details** link opening a modal (header = product name) with one card per error. Each card shows **Destination** (which Google surface rejected the item), **Description** (short reason), **Detail** (extended text), and a **Show documentation** link to Google's policy page. This is the primary way the merchant reads WHY a product was rejected.

### Common disapproval reasons

| Reason | Fix |
|---|---|
| **Missing required attribute** | Add it in [[apps-google-shopping-attributes]] or fill in the product field. |
| **Restricted product category** | Google policy — may be permanent. |
| **Image quality issues** | Use larger / cleaner product images. |
| **Price mismatch (Merchant Center vs landing page)** | Make the storefront price match GMC. |
| **Landing page errors (404, broken redirect)** | Fix the storefront URL / product visibility. |
| **GTIN / MPN missing where required** | Add the GTIN / MPN. |
| **Wrong language for target country** | Translate via [[apps-multilang]]. |

## Business rules

### Per-product approval cycle

After upload, Google checks each product against its policies and approves or disapproves it with a specific reason; the status updates on the next sync (which can take hours). Disapproval reasons come **straight from Google, verbatim** — CloudCart does not suggest or apply fixes. The merchant sees Google's exact text (e.g., "Missing required attribute [gtin]"), fixes the product, and re-syncs. There is **no CSV/Excel export** of the disapproval report; errors are reviewed row by row via **Show details**.

## Related

- [[apps-google-shopping]] — hub.
- [[apps-google-shopping-products]] — the Products tab: table, search, bulk actions, Refresh status.
- [[apps-google-shopping-attributes]] — attribute mapping (required for approval).
- [[apps-google-shopping-feed-formatter-payload]] — which CloudCart field feeds each Google field.
- [[apps-multilang]] — translations for the target country's language.
- [[products-products]] — where the product data is fixed.

## Open questions

(None currently outstanding for this page.)
