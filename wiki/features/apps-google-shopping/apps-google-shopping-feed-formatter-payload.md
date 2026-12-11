---
type: feature
nav_path: "Apps → Google Shopping → Feed formatter"
route_name: apps.google_shopping
route_path: /admin/apps/google_shopping
aliases: ["Google Shopping offer fields", "GMC payload fields", "Google Shopping field mapping", "which CloudCart field feeds which Google attribute", "Google Shopping GTIN from barcode", "Google Shopping availability fallback", "checkout_link_template", "полета към Google Shopping"]
tags: [apps, google, shopping, feed, payload, formatter]
plan_gates: ["google_shopping"]
created: 2026-11-17
updated: 2026-12-11
source_count: 2
---
# Google Shopping → Feed formatter: the per-Variant offer fields

> Part of [[apps-google-shopping]], an aspect of [[apps-google-shopping-feed-formatter]].

## Purpose

The field-by-field reference for the offer the feed formatter builds from each CloudCart Variant: which Google field is filled from which CloudCart source, with its fallbacks and units. It answers *"which CloudCart field feeds this Google attribute?"* and explains disapprovals such as "Missing GTIN". The rules around the formatter (variant grouping, size system, images, country, labels, expiry, unit pricing, statuses) are on [[apps-google-shopping-feed-formatter]].

## Where to find it

No merchant-facing screen. The result is visible indirectly via [[apps-google-shopping-products]] (per-product approval status) and the merchant's Google Merchant Center account.

## What the merchant can do here

Change the CloudCart source of a field: product / variant data in [[products-products]], attribute mappings on [[apps-google-shopping-attributes]], store-wide defaults on [[apps-google-shopping-settings]], and per-batch choices on [[apps-google-shopping-batch-upload]]. The fields themselves are not editable.

## Settings & fields

### Per-Variant offer payload

Each Variant becomes one Google offer with these fields:

| Google field | CloudCart source |
|---|---|
| `offerId` | The Variant's ID (one offer per Variant). |
| `itemGroupId` | Parent Product ID — all Variants of the same parent share this group. |
| `title` | Product name. |
| `contentLanguage` | The store's language when Google supports it for Shopping, otherwise `en` (Bulgarian stores send `en`) — see [[apps-google-shopping-feed-formatter]]. |
| `description` | Product description. |
| `imageLink` | First image (sorted by `sort_order`). |
| `additionalImageLinks` | Remaining images. |
| `price` | Variant price (store currency). |
| `salePrice` | The variant's cheapest discount row that the storefront would show a guest: an active row of an active discount, inside its dates, for all customers or for the guests' group (the per-variant rows of [[discount-stacking-product-rows]]). No such row, no sale price. |
| `salePriceEffectiveDate` | Not filled: the sale price goes without a date range, whatever dates the discount has. |
| `availability` | Mapped from CloudCart status via the `google_status` mapping in [[apps-google-shopping-settings]]. If a variant's status matches none of the configured mappings, it falls back to a stock check: `in_stock` when the variant meets its minimum-orderable quantity OR the product has `continue_selling = yes` (see [[inventory-oversell]]), otherwise `out_of_stock`. |
| `quantity` | Variant `quantity`. |
| `condition` | `google_default.condition` (default `"new"`). |
| `adult` | `google_default.adult` (default `"no"`). |
| `gtin` | Variant `barcode` when present. Variants without a barcode get no GTIN — which can trigger Google's "Missing GTIN" disapproval for products that need it. |
| `brand` | Product vendor name. |
| `googleProductCategory` | The **Google category** (taxonomy) set on the product's main category ([[products-categories-taxonomy]]); left out when that category has none. A `google_product_category` mapping made on [[apps-google-shopping-attributes]] is not sent. |
| `productTypes` | The main category's path, e.g. `Apparel > Shirts`. |
| `shippingWeight` | Variant weight OR app-level `default_weight` fallback, in **grams**. Google prices weight-based shipping (carrier rates, weight tables) from this field, so without it such accounts disapprove the product as missing a shipping weight. Left out when the weight is empty or 0. |
| `productWeight` | The same weight, in grams, left out when empty or 0. Not sent on stores with the Grocery Store app, which send unit pricing instead. |
| `productLength` / `productWidth` / `productHeight` | Variant dimensions OR app-level fallbacks. Stored in mm, auto-converted to **cm** (`/10`). |
| `expirationDate` | Product `active_to` when set (campaign / seasonal expiry). Google auto-deletes the listing after this date. |
| `customLabel0` | Hard-coded `"CloudCart"` — used for Google Ads segmentation. |
| `customAttribute checkout_link_template` | Auto-generated `{site_url}/checkout-link/{variant_id}` — used by Buy on Google / direct checkout flows. |
| `is_bundle` | `"yes"` when the CloudCart product type is `bundle`, else default. |
| `sizeSystem` | The per-batch `size_system` setting (one of 11: EU, US, UK, FR, DE, IT, JP, AU, BR, CN, MEX). |
| `includedDestinations` | The `include_destination` array from Settings (Free listings, Shopping ads, Dynamic remarketing). Rows that still hold the older *Surfaces across Google* are sent as Free listings. |
| `unitPricingBaseMeasure` + `unitPricingMeasure` | Only when the Grocery Store app is installed AND the variant has a unit with a Google-supported short name. |

## Business rules

The rules behind these fields are on [[apps-google-shopping-feed-formatter]]. Every write carries this full payload ([[apps-google-shopping-auto-sync-fields]]).

## Related

- [[apps-google-shopping]] — hub.
- [[apps-google-shopping-feed-formatter]] — the formatter's rules and limits.
- [[apps-google-shopping-settings]] — status mapping, condition, adult, default dimensions and weight, destinations.
- [[apps-google-shopping-attributes]] — the attribute mappings.
- [[apps-google-shopping-batch-upload]] — the per-batch size system.
- [[inventory-oversell]] — "continue selling", used by the availability fallback.
- [[apps-grocery-store-settings]] — unlocks unit pricing.
- [[products-products]] — source of product / variant fields.

## Open questions

See [[apps-google-shopping-feed-formatter]].
