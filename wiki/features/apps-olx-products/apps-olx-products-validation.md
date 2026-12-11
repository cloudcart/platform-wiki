---
type: feature
nav_path: "Apps → OLX → Products → Validation"
route_name: apps.olx.products
route_path: /admin/apps/olx/products
aliases: ["OLX product validation", "OLX publish requirements", "OLX Add-advert autocomplete filter"]
tags: [apps, olx, marketplace, products, validation]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 2
---
# OLX → Products — validation & eligibility

> Part of [[apps-olx-products]]. See the hub for the other aspects (pipeline UI, sync, payload formatting).

## Purpose

This aspect covers **what makes a product eligible to publish to OLX**: the pre-publish validation rules, the per-product OLX state fields, the autocomplete pre-filter that hides ineligible products from the picker, the missing-price error that aborts a publish mid-flight, and how all failures surface in [[apps-olx-history]].

## Where to find it

The Products tab (`/admin/apps/olx/products`) lists only the adverts OLX has created; a product OLX refused does not get a row, and its reason is in [[apps-olx-history]]. The **+ Add advert** picker (see [[apps-olx-products-pipeline]]) only lists products that already clear the autocomplete pre-filter below.

## What the merchant can do here

- See which products the **+ Add advert** picker offers (the pre-filter below).
- Drill into [[apps-olx-history]] to read the exact field-level OLX error after a failed publish.

## Settings & fields

### Per-product OLX state

Each row of the Products tab is an advert OLX created: **Product**, **OLX category**, **Created**, **Valid until** (the advert's expiry date on OLX) and **Status** — the advert's OLX status (**New**, **Active**, **Limited**, **Outdated**, **Unconfirmed**, **Unpaid**, **Moderation**, **Blocked**, **Disabled**, **Removed by user**, **Removed by moderator**; their meaning is on [[apps-olx-adverts]]). Refusal reasons are in History, not on the row.

### Who checks what

CloudCart itself checks only what the picker pre-filter below covers (price, main image, mapped category, not already published) and the price at publish time. Everything else — the required OLX parameters ([[apps-olx-parameters]]) and their values ([[apps-olx-parameters-values]]), image size and format, title and description length — is checked by OLX when it receives the advert. A refusal is written to [[apps-olx-history]] with OLX's field-level reason, and the product gets no row.

## Business rules

### Add-advert autocomplete excludes ineligible products

The picker autocomplete query only surfaces products with `price_to > 0`, `image_id > 0`, AND a matching category mapping (`@app_olx_category_map.site_category = products.category_id`) AND no existing OLX advert (`whereDoesntHave('olxProduct')`). So a product without a price or main image is **impossible to select** — it is pre-filtered out of the dropdown rather than failing later. Already-published products are also hidden, so the same product can't be queued twice.

### Missing price throws an error mid-publish

If a product somehow reaches publish with no price (regular or discounted), the payload formatter throws an `Error` with `__('olx.err.missing_price')`. The exception is caught by the outer upload loop and saved to [[apps-olx-history]]. The merchant has to set a price before retrying. (Price source + promo precedence is on [[apps-olx-products-formatting]].)

### Validation errors are saved to History on failure

When publishing an advert throws, a History row is created with `type=0`, the `product_id`, and the parsed `error_message`. The merchant sees the exact field-level OLX error (e.g., *"title - too short"*, *"category_id - required"*) in the History tab. When OLX returns a 400/401/403/404/406/429/500, the parsed per-field validation message is stored with the product ID and image.

### The merchant cannot override an OLX rejection

If OLX rejects an advert, there is no force-publish — the underlying CloudCart data (category mapping, parameter, image, title) must be corrected and the product re-published. See [[apps-olx-products-sync]] for the re-publish / re-sync actions.

### Permission

Standard apps permission scope.

## Related

- [[apps-olx-products]] — hub.
- [[apps-olx]] — OLX feature hub.
- [[apps-olx-configuration]] — category mapping (validation prerequisite).
- [[apps-olx-parameters]] — parameter mapping (validation prerequisite).
- [[apps-olx-parameters-values]] — value mapping (validation prerequisite).
- [[apps-olx-history]] — where validation / rejection errors surface.
- [[products-products]] — source CloudCart products (price + image live here).

## Open questions

- Exact OLX title / description length limits per category (title is capped at 70 — see [[apps-olx-products-formatting]]; description limit not yet verified).
