---
type: feature
nav_path: "Marketing → Discounts → Flat → Form & entry surfaces"
route_name: discounts-create
route_path: /admin/marketing/discounts/create/global, /admin/marketing/discounts/create/code
aliases: ["Flat discount sub-forms", "Flat discount sliding sub-form", "Flat discount code generator", "Generate a discount code", "Barcode EAN13 discount code"]
tags: [marketing, discounts, flat, form, sub-forms]
plan_gates: ["discount_global", "discount_coupon"]
created: 2026-11-17
updated: 2026-11-17
source_count: 4
---

> Part of [[flat-discount-form-entry]] (itself part of [[marketing-discounts-flat]]).

# Flat discount — sliding sub-forms and code generator

## Purpose

What appears and disappears on the Flat edit page as the merchant picks a target or flips a toggle, and how the **Generate a discount code** helper behaves for plain codes and barcodes. The form's blocks and entry cards are on [[flat-discount-form-entry]].

## Where to find it

From the [[marketing-discounts]] list, click **+ Add discount**. The type-picker modal shows ten cards.

- For a **no-code Flat discount**: click the **Global discount** card → `discounts-create` with `type=global` → `/admin/marketing/discounts/create/global`. Set *Discount type* to **Fixed amount**.
- For a **code-driven Flat discount**: click the **Discount with promo code** card → `discounts-create` with `type=code` → `/admin/marketing/discounts/create/code`. The form gains the **Generate a discount code** and **Region** blocks and has no Color settings or amount-label blocks.

Both create a `flat` discount — the difference is whether `code` is set. The list-view label summarises the target (e.g., "10 EUR off orders over 50 EUR").

## What the merchant can do here

- Pick a Discount target and fill the sub-form it opens.
- Switch All groups, Make it Global, No expiration or `code_apply` to reveal or hide the matching inputs.
- Generate a random code, or choose a barcode format.

## Settings & fields

### Sliding sub-forms on the Flat edit page

| Trigger | Sliding sub-form / visible block |
|---------|-----------------------------------|
| **Discount target → Orders over** | Currency amount input + *"Save the discount on your order"* switch. |
| **Discount target → Specific products** | Multi-pick product search. |
| **Discount target → Product category/categories** | Warning info-box + multi-pick category search. |
| **Discount target → Product vendor/s** | Multi-pick vendor search. |
| **Discount target → Smart collection/s** | Multi-pick smart collection search. |
| **Discount target → Category + vendor** | Warning box + category + vendor multi-picks. |
| **Discount target ∈ {all, order_over}** | Discount-limits block visible. On the code form it shows for every target. |
| **Discount target = order_over** | Registered users only block visible. |
| **Customer groups → All groups OFF** | Customer-groups multi-pick visible. |
| **Region → Make it Global OFF** (code variant) | Geo-zone single-pick visible. |
| **No expiration ON** | `date_end` wiped. |
| **Code format → Barcode EAN13/EAN8** | "The value from the field should be used as the barcode prefix." switch appears; Generate button hidden. |
| **code_apply ON** (code variant) | `apply_regular_price` switch appears. |

## Business rules

### Generate-code helper

The **Generate a discount code** block has a code-format dropdown (Code / Barcode EAN13 / Barcode EAN8) + code input + *Generate* button (visible only for "Code"). Generate writes a **random 10-char uppercase alphanumeric string** into the code input.

When the format switches to Barcode EAN13 / EAN8, the Generate button hides (codes are scanned, not generated) and a **"The value from the field should be used as the barcode prefix."** switch appears — when ON, the scanned value is matched as `code` + scanned-suffix.

## Related

- [[flat-discount-form-entry]] — form blocks and entry surfaces.
- [[marketing-discounts-flat]] — hub.
- [[flat-discount-targeting]] — what each Discount target sub-form does.
- [[flat-discount-eligibility]] — customer groups, region, limits, dates.
- [[flat-discount-stacking]] — `code_apply` / `apply_regular_price` rules.

## Open questions

None.
