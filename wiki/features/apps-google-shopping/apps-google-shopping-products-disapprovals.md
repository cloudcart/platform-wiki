---
type: feature
nav_path: "Apps → Google Shopping → Products"
route_name: apps.google_shopping.products
route_path: /admin/apps/google_shopping/products
aliases: ["Google Shopping disapprovals", "GMC disapproved products", "Show details disapproval", "why was my product rejected by Google", "Missing required attribute gtin", "Google Shopping approval cycle", "отхвърлени продукти Google Shopping"]
tags: [apps, google, shopping, products, sync-status, disapprovals]
plan_gates: ["google_shopping"]
created: 2026-11-17
updated: 2026-12-11
source_count: 2
---
# Google Shopping → Products: disapprovals

> Part of [[apps-google-shopping]], an aspect of [[apps-google-shopping-products]].

## Purpose

How the merchant reads **why Google rejected a product** on the Products tab, the reasons that come up most often with their fixes, and how the approval cycle runs after an upload. The table, search, bulk actions and upload modal are on [[apps-google-shopping-products]].

## Where to find it

Sidebar → Apps → Google Shopping → **Products tab** (`/admin/apps/google_shopping/products`) → a row's **Show details** link.

## What the merchant can do here

- Open **Show details** on a row with an error and read Google's reasons, grouped by severity.
- Fix the product (or its attribute mapping) and re-sync it with **Update product**.

## Settings & fields

### Show details — disapproval drill-down

When a row has an error, the error column shows a clickable **Show details** link opening a modal titled with the product name. Google repeats an issue once per program; the modal shows each issue once, grouped by how much it matters:

| Group | Hint |
|---|---|
| **Blocks the product** | *Google does not show the product until this is fixed.* |
| **Limits the product** | *Google shows the product less often until this is fixed.* |
| **Recommendation** | *The product is shown. Google suggests this improvement.* |
| **Issue** | *Reported by Google or by the upload.* (upload errors and rows written before this grouping) |

Each issue shows its title, what to do, the programs it affects, and **Learn more** (Google's help page). The most frequent issues have plain-language titles and instructions, the same as in **What to fix** on [[apps-google-shopping-account-issues]]; the others show Google's own English text. This is the primary way the merchant reads WHY a product was rejected.

### Common disapproval reasons

| Reason | Fix |
|---|---|
| **Missing required attribute** | Add it in [[apps-google-shopping-attributes]] or fill in the product field. |
| **Restricted product category** | Google policy — may be permanent. |
| **Image quality issues** | Use larger / cleaner product images. |
| **Price mismatch (Merchant Center vs landing page)** | Make the storefront price match GMC. |
| **Landing page errors (404, broken redirect)** | Fix the storefront URL / product visibility. |
| **GTIN / MPN missing where required** | Add the GTIN / MPN. |

## Business rules

### Per-product approval cycle

After upload, Google checks each product against its policies and approves or disapproves it with a specific reason; the status updates on the next sync (which can take hours). The reasons come from Google; CloudCart rewords the frequent ones and applies no fix itself. The merchant fixes the product (or the Merchant Center setting the issue names) and re-syncs. There is **no CSV/Excel export** of the disapproval report; errors are reviewed row by row via **Show details**.

## Related

- [[apps-google-shopping]] — hub.
- [[apps-google-shopping-products]] — the Products tab: table, search, bulk actions, Refresh status.
- [[apps-google-shopping-account-issues]] — the same issues counted for the whole account.
- [[apps-google-shopping-attributes]] — attribute mapping (required for approval).
- [[apps-google-shopping-feed-formatter-payload]] — which CloudCart field feeds each Google field.
- [[apps-multilang]] — translations for the target country's language.
- [[products-products]] — where the product data is fixed.

## Open questions

(None currently outstanding for this page.)
