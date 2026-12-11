---
type: feature
nav_path: "Apps → Google Shopping → Feed formatter"
route_name: apps.google_shopping
route_path: /admin/apps/google_shopping
aliases: ["Google Shopping feed formatter", "GMC payload builder", "Google Shopping product payload", "Variant offer mapping", "item_group_id"]
tags: [apps, google, shopping, feed, payload, formatter]
plan_gates: ["google_shopping"]
created: 2026-06-10
updated: 2026-12-11
source_count: 2
---
# Google Shopping → Feed formatter (per-variant offer payload)

> Part of [[apps-google-shopping]]. See the hub for the other aspects (settings, attributes, products, status, auto-sync, batch upload).

Aspect pages:

- [[apps-google-shopping-feed-formatter-payload]] — the per-Variant offer fields: which CloudCart source feeds each Google field, with fallbacks and units.

## Purpose

The **feed formatter** turns each CloudCart Variant into the Google Merchant Center (GMC) offer payload sent to Google through the Merchant API (every write carries the full payload, [[apps-google-shopping-auto-sync]]) — encoding variant grouping, the sale price, unit pricing, condition + adult flags, dimensions in cm, weights in grams, custom labels, and expiration dates.

The merchant cannot edit the formatter, but knowing what it sends explains why specific GMC disapprovals appear on [[apps-google-shopping-products]] and which CloudCart fields feed which Google attributes.

## Where to find it

The formatter has no merchant-facing screen. The outputs are visible indirectly via [[apps-google-shopping-products]] (per-product approval status) and via the Google Merchant Center web UI (the merchant's view in their GMC account).

## What the merchant can do here

The merchant influences the formatter's output by:

- Editing product / variant fields in [[products-products]] (name, description, price, barcode → GTIN, weight, dimensions, images).
- Configuring the attribute mappings on [[apps-google-shopping-attributes]] (Color, Size, Material, Pattern source resolution).
- Setting the store-wide defaults on [[apps-google-shopping-settings]] (`google_default.condition`, `google_default.adult`, `default_weight`, `default_width`, `default_height`, `default_depth`).
- Picking included destinations and `size_system` per batch upload via [[apps-google-shopping-batch-upload]].

### What the merchant CANNOT change

- One Google offer per Variant; all Variants of a parent share its `item_group_id`.
- Unit conversions (mm → cm; weight always grams).
- The `custom_label_0 = "CloudCart"` tag on every item (`custom_label_1..4` are not exposed).
- The auto-generated `checkout_link_template` custom attribute.

## Settings & fields

### Per-Variant offer payload

Each Variant becomes one Google offer. The full field-by-field table (offer and group IDs, title, images, price and sale price, Google category, availability and its stock fallback, quantity, condition, adult, GTIN from the barcode, brand, weight in grams, dimensions in cm, expiration date, custom label, checkout link, bundle flag, size system, destinations, unit pricing) is on [[apps-google-shopping-feed-formatter-payload]].

### Attribute setters

Only eight Google attributes have dedicated handling:

- **Direct**: `age_group`, `gender`, `size_type`, `size_system`.
- **Smart-resolution** (`color`, `material`, `pattern`, `size`): pulled from either the matching variant parameter OR a category property, depending on the source chosen in the mapping on [[apps-google-shopping-attributes]].

Any other attribute the merchant maps — even though it appears in the dropdown — is NOT applied to the feed.

### Sale price auto-population

The sale price comes from the variant's per-variant discount rows, the ones Flat, Percent and Fixed discounts without a code write ([[discount-stacking-product-rows]]): the cheapest row that is active, of an active discount, inside its dates, and for all customers or the guests' group. Rows for another customer group are not used. Codes, Code PRO, Quantity, Countdown and Container discounts write no such rows and never reach the feed. No effective-date range is sent with it. The value is read when the product is written: switching a discount off, or its automatic deactivation after the end date, re-sends nothing, and the sale price last sent stays in Merchant Center until the product's next write ([[apps-google-shopping-auto-sync]]).

### No tax or shipping fields

The offer carries no tax and no shipping price; only the shipping weight and dimensions are sent. Tax and shipping are set in the Merchant Center account itself.

## Business rules

### Variant offer model

Each Variant is sent as its own Google offer (`offerId = variant_id`), all sharing the parent's `itemGroupId`, so Google's storefront shows them as variants of one product (size/color picker), not separate products. Single-variant products send one offer with the parent product's ID as both offer and group.

### `size_system` is per-batch, not per-product

The Size system attribute is set **per upload batch** via the modal on [[apps-google-shopping-batch-upload]] (`size_system` setting) and applies to every offer in that batch — no per-product override. Merchants selling US-sized and EU-sized apparel from one store must pick one, or split into separate sites.

### Image upload — no client-side validation

The formatter sends whatever image URL the variant has (sorted by `sort_order`) with **no validation of dimensions, background, or size** before upload. If Google rejects the image, it surfaces as a per-product disapproval on [[apps-google-shopping-products]]; the merchant fixes the image in [[products-products]] and re-syncs.

### Target country + language come from store settings

The feed uses the store's **operation country** and **currency** from store-level settings; CloudCart's data source in Merchant Center targets that country. The product text is the store's own, and its declared **content language** is the store's language when Google evaluates products in it for Shopping. Otherwise, as for Bulgarian, Macedonian, Albanian, Serbian, Bosnian and Croatian, the products are declared as English (`en`): Google never evaluates a product declared in a language it does not support, and Merchant Center deletes such products after about a week. It does NOT support one feed targeting multiple countries; merchants selling in several countries use separate CloudCart sites (one per country) with separate Merchant Center IDs.

### Custom label semantics

`custom_label_0` is always `"CloudCart"` — useful for Google Ads segmentation (target ads to CloudCart products vs other catalog sources). The other labels (`custom_label_1..4`) are NOT exposed; merchants wanting more segmentation use Google Ads campaign-level segmentation instead.

### Expiration date side-effect

Setting `active_to` on a product (typically a seasonal / campaign field) implicitly tells Google to auto-delete the listing after that date. Merchants who use `active_to` for storefront visibility purposes should be aware it also affects GMC.

### Unit pricing requires the Grocery Store app

`unitPricingBaseMeasure` + `unitPricingMeasure` are sent only when the [[apps-grocery-store-settings|Grocery Store]] app is installed AND the variant's unit has a Google-supported short name (`oz`, `lb`, `mg`, `g`, `kg`, `floz`, `pt`, `qt`, `gal`, `ml`, `cl`, `l`, `cbm`, `in`, `ft`, `yd`, `cm`, `m`, `sqft`, `sqm`, `ct`). Otherwise the unit defaults to `ct = 1` (each) with no unit-pricing attributes.

### Status values Google reports back

Google's per-country results are collapsed into **Approved**, **Disapproved**, **Pending** or **Under Review**, and CloudCart adds **Not in Google**, **Error** and **Product error**. The values and the daily refresh are on [[apps-google-shopping-products-statuses]].

## Related

- [[apps-google-shopping]] — hub.
- [[apps-google-shopping-feed-formatter-payload]] — the per-Variant offer field table.
- [[apps-google-shopping-settings]] — store-wide defaults + status mapping the formatter consumes.
- [[apps-google-shopping-attributes]] — attribute mappings the formatter resolves.
- [[apps-google-shopping-products]] — where disapprovals from the formatter's payload surface.
- [[apps-google-shopping-batch-upload]] — upload path that calls the formatter.
- [[apps-google-shopping-auto-sync]] — event path that calls the formatter for incremental updates.
- [[products-products]] — source of product / variant fields.
- [[products-variants-options]] — variant parameter sources for `color` / `size`.
- [[products-vendors]] — brand source.
- [[apps-grocery-store-settings]] — unlocks unit pricing in the formatter.

## Open questions

- Are `custom_label_1..4` reserved by CloudCart for future use, or simply not implemented? `(verify)`
- Does the formatter send `gender` / `age_group` for products without those mapped, or omit the field entirely? `(verify)`
