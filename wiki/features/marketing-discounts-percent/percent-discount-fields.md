---
type: feature
nav_path: "Marketing → Discounts → Percent → Fields"
route_name: discounts-create
route_path: /admin/marketing/discounts/create/global
aliases: ["Percent discount fields", "Percent discount validation", "Percent backend keys"]
tags: [marketing, discounts, percent, fields, validation]
plan_gates: ["discount_global", "discount_coupon"]
created: 2026-06-10
updated: 2026-12-11
source_count: 2
---

> Part of [[marketing-discounts-percent]]. See the hub for the other aspects (editor, targeting, stacking, validity, plan gates, programmatic access).

# Percent discount — settings & fields

## Purpose

Every visible field, key, default and validation string on the Percent create / edit form.

## Where to find it

The form of [[percent-discount-editor]]: [[marketing-discounts]] → **+ Add discount** → **Global discount** (`/admin/marketing/discounts/create/global`) or **Discount with promo code** (`/admin/marketing/discounts/create/code`). The code block appears only on the promo-code form.

## What the merchant can do here

Fill in the blocks below; the code variant adds the code, barcode, stacking and region fields.

## Settings & fields

### General settings

| Field | Backend key | What it does | Validation |
|-------|-------------|--------------|------------|
| **Discount status** | `active` | Active = fires at checkout. Inactive = configured but skipped. | `yes` / `no`. On (`yes`) when a new form opens. |
| **Discount name** | `name` | Merchant-facing label. | Required, max 191 chars. *"Name must be less than 191 characters"* / *"Name is required"*. |
| **Discount type** | `type` | Set to **Percentage** = `percent`. | In `flat,percent,shipping,fixed,quantity`. *"Type must be one of: flat, percent, shipping, quantity"*. |
| **Discount value** | `type_value` | The percentage as a **whole number, 0-100** — type `15` for 15% (**not** `0.15`). Stored as `percent × 100` (15% → 1500). | Required when type=percent. Max **100%** (10000 stored) in the admin form. Min must be > 0: *"The rate must be at least {min}"* fires when value ≤ 0. |

### Discount target

| Field | Backend key | What it does | Validation |
|-------|-------------|--------------|------------|
| **Discount target** | `settings` | One of `all`, `order_over`, `product`, `product_category`, `product_vendor`, `selection`, `category_vendor`. | *"Settings must be one of: all, order_over, product, product_category, product_vendor, selection, category_vendor"*. See [[percent-discount-targeting]]. |
| **Order amount threshold** | `order_over` | Cart-subtotal threshold for `order_over` target. | Required if settings=order_over; no maximum. *"Order over is required if settings is order over"*. |
| **Save the discount on your order** | `force_save` | When ON, the discount stays on a saved order even when an admin edit drops it below the threshold. | 1 / 0. Only shown for `order_over`. |
| **Products** | `products[]` | Product IDs to attach. | Required if settings=product. *"Products is required if settings is product"*. |
| **Product categories** | `product_categories[]` | Category IDs (see [[products-categories]]). | Required if settings=product_category; used with vendors for category_vendor. *"Product categories is required if settings is product category"*. |
| **Product vendors** | `vendors[]` | Vendor IDs (see [[products-vendors]]). | Required if settings=product_vendor; used with categories for category_vendor. *"Vendors is required if settings is product vendor"*. |
| **Smart collections** | `selections[]` | Smart-collection IDs (see [[products-smart-collections]]). | Required if settings=selection. *"Selections is required if settings is selection"*. |

### Discount limits

| Field | Backend key | What it does | Validation |
|-------|-------------|--------------|------------|
| **Global discount limit** | `max_uses` | Total uses across all customers. NULL = unlimited. | Integer up to 100,000. *"Max uses must be less than 100000"*. No-code form: shown only for `all` and `order_over`; code form: every target. |
| **Discount limit for customer** | `maxused_user` | Per-customer cap for logged-in customers, on codes at entry and on no-code `order_over`. NULL = unlimited. | Integer up to 100,000. *"Max used user must be less than 100000"*. |
| **Unlimited** | (checkbox, one per limit) | Sets the corresponding limit to NULL. Ticked on a new discount; while ticked, the number field is disabled. | A blank or `0` limit also saves as unlimited. |

### Customer groups & registered users

| Field | Backend key | What it does | Validation |
|-------|-------------|--------------|------------|
| **All groups** | `customer_groups_target` | When ON, applies to every [[customers-custom-groups]]. | `yes` / `no`. |
| **Customer groups** | `customer_groups[]` | When `customer_groups_target=no`, list of group IDs. | Array. |
| **Discount available only to registered users** | `only_customer` | Guests cannot apply. | 1 / 0. Shown only for the `order_over` target, on both the Global discount and the promo-code form. |
| **Customers** | `customers[]` | Specific customers who may get a no-code `order_over` discount. | Array of customer IDs. Shown when `only_customer` is on. |

### Color & label appearance

| Field | Backend key | What it does |
|-------|-------------|--------------|
| **Background color** | `color` | Hex color of the storefront discount label. |
| **Text color** | `text_color` | Hex color for the label text. |
| **Show discount amount in label as** | `discount_amount_type_in_label` | Radio with two choices: `in_percent` or `in_flat`. Defaults to `in_percent` for Percent-type discounts. |

### Date range

| Field | Backend key | What it does | Validation |
|-------|-------------|--------------|------------|
| **Start date** | `date_start` | First day the discount applies. | Required. |
| **End date** | `date_end` | Last day. Skipped after this date. | Asked for unless **No expiration** is on (*"The end date is required"*). The form refuses only an end date before the start (*"The end date must be after the start date"*). Today and past dates save. See [[percent-discount-validity]]. |
| **No expiration** | `no_expire` | When ON, sets `date_end` to null. | — |
| **Show timer in product listing** / **Show timer in product details page** | `timer_list` / `timer_details` | Global form only (not the code form): end-date countdown on product cards / the product page ([[discounts-badge-and-countdown]]). | Disabled until an end date is set. |

### Code-specific fields (when `code` is set)

| Field | Backend key | What it does | Validation |
|-------|-------------|--------------|------------|
| **Promo code** | `code` | The literal code typed at checkout. Case-insensitive. | Required for code-based; max 20 chars; alphanumeric / `.` / `#`; unique across all discounts, checked on create. *"Code must be unique"*. |
| **Code format (barcode)** | `code_format` | `ean13` or `ean8` if the code is a barcode. | In `ean13`, `ean8`. |
| **Barcode prefix mode** | `barcode_prefix` | When ON, scanned value is matched as `code + scanned-suffix`. | 1 / 0. |
| **The discount is applied even when the cart contains discounted products** | `code_apply` | Allows stacking on already-discounted items. | 1 / 0. Defaults OFF. See [[percent-discount-stacking]]. |
| **Apply to the regular price of products, if this discount is greater** | `apply_regular_price` | Regular-price comparison — see [[percent-discount-stacking]]. | 1 / 0. Only shown when `code_apply=1`. |
| **Region (Geo zone)** | `geo_zone_id` | Restrict to a specific [[geo-zone]]. | Nullable. |
| **Make it Global** | `all_regions` | When ON, no region restriction. | `yes` / `no`. |

## Business rules

- **`type_value` by path:** the Admin GraphQL API takes the whole percent like the form (above 0, at most 100). JSON-API v2 stores it as sent (15 % is `1500`) with no 100 cap — see [[percent-discount-programmatic-access]].

## Related

- [[marketing-discounts-percent]] — hub.
- [[percent-discount-editor]] — form layout + sub-flows.
- [[percent-discount-validity]] — date-range / activity gates.
- [[customers-custom-groups]] — `customer_groups[]`.
- [[geo-zone]] — `geo_zone_id`.
- [[products-categories]] / [[products-vendors]] / [[products-smart-collections]] — target arrays.

## Open questions

None.
