---
type: feature
nav_path: "Marketing → Discounts → Flat → Form & entry surfaces"
route_name: discounts-create
route_path: /admin/marketing/discounts/create/global, /admin/marketing/discounts/create/code
aliases: ["Flat discount form", "Create flat discount", "Flat discount type-picker", "Discount with promo code card", "Flat discount sub-flows", "Flat discount code generator", "Flat discount label color"]
tags: [marketing, discounts, flat, form, entry-surface]
plan_gates: ["discount_global", "discount_coupon"]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[marketing-discounts-flat]]. See the hub for the other aspects (targeting, value mechanics, eligibility, stacking, programmatic access).

# Flat discount — form & entry surfaces

## Purpose

This page documents **how the merchant reaches the Flat discount form and what blocks the form contains** — the two type-picker entry cards (Global discount vs Discount with promo code), the layout of the create / edit page, the sliding sub-forms that show / hide based on selections, the Generate-code helper, and the row-level activate / delete actions.

Tickets that land here: *"where do I create a flat-amount discount?"*, *"how do I generate a random code?"*, *"why does the customer-groups picker not appear?"*, *"how do I change the label color on storefront?"*.

## Where to find it

From the [[marketing-discounts]] list, click **+ Add discount**. The type-picker modal shows ten cards.

- For a **no-code Flat discount**: click the **Global discount** card → `discounts-create` with `type=global` → `/admin/marketing/discounts/create/global`. Set *Discount type* to **Fixed amount**.
- For a **code-driven Flat discount**: click the **Discount with promo code** card → `discounts-create` with `type=code` → `/admin/marketing/discounts/create/code`. The form gains the **Generate a discount code** and **Region** blocks and has no Color settings or amount-label blocks.

Both create a `flat` discount — the difference is whether `code` is set. The list-view label summarises the target (e.g., "10 EUR off orders over 50 EUR").

## Aspect pages

- [[flat-discount-form-entry-sub-forms]] — which block or sub-form each selection reveals or hides on the Flat edit page, and how the Generate-code helper and barcode formats work.

## What the merchant can do here

- Pick between **Global discount** (no-code) and **Discount with promo code** entry cards.
- Set the **General settings** block: name, status, discount type, value.
- Choose a **Discount target** and configure the matching sub-form.
- Set **Discount limits** (when applicable).
- Restrict to **Customer groups** or all groups.
- Restrict to **Registered users** (when applicable).
- Configure **Color settings** for the storefront label (no-code form).
- Choose how the discount's amount is displayed in the storefront label (no-code form).
- Set a **Date range** (with or without expiration).
- For code variants: run the **Generate-code helper** and pick a **Region**.
- Toggle **Active / Inactive** on the list row; it takes effect immediately.
- Delete a Flat discount via the row trash icon.

## Settings & fields

### Form blocks (Flat layout)

The "Global discount" card uses the layout below; the "Discount with promo code" card adds the code-generator and region blocks and leaves out Color settings and the amount label:

1. **General settings** — name, status (active/inactive), discount type (Fixed amount / Percentage / Free shipping), discount value (the amount).
2. **Discount target** — pick where the discount applies (every product in the cart, orders-over, specific products, category, vendor, smart collection, or category+vendor) — see [[flat-discount-targeting]].
3. **Discount limits** — total uses and per-customer uses (on this form only shown for `all` and `order_over`; on the code form for every target) — see [[flat-discount-eligibility]].
4. **Customer groups** — restrict to specific groups or "All groups" — see [[flat-discount-eligibility]].
5. **Registered users only** — restrict to logged-in customers (only shown for `order_over` target) — see [[flat-discount-eligibility]].
6. **Color settings** — background and text color for the discount label on storefront.
7. **Discount's amount in label** — a radio with two choices for what to display on the product label: "As percent" or "As fixed amount". For Flat, defaults to "As fixed amount".
8. **Date range** — start / end dates, or "No expiration" — see [[flat-discount-eligibility]]; on the Global form also the two countdown switches ([[discounts-badge-and-countdown]]).

For **code-based** variants, the form additionally shows:

- **Generate a discount code** — the code string, barcode mode (EAN-13 / EAN-8), `code_apply`, `apply_regular_price`. See [[flat-discount-stacking]].
- **Region (Geo zone)** — restrict to a specific shipping region or "Make it Global". See [[flat-discount-eligibility]].

### Color & label appearance

| Field | Backend key | What it does |
|-------|-------------|--------------|
| **Background color** | `color` | Hex color for the discount badge / label on storefront. |
| **Text color** | `text_color` | Hex color for the label text. |
| **Show discount amount in label as** | `discount_amount_type_in_label` | Radio with two choices: `in_percent` or `in_flat`. Defaults to `in_flat` for Flat-type discounts. |

The sliding sub-forms (what each target, toggle and code format shows or hides) are on [[flat-discount-form-entry-sub-forms]].

## Business rules

### Two entry surfaces — same `flat` discount

The **Global discount** card (`type=global`) has no `code` field and no Region block. The **Discount with promo code** card (`type=code`) adds the **Generate a discount code** block, the **Region** block (`geo_zone_id` + "Make it Global" toggle), and the `code_apply` + `apply_regular_price` toggles (rules on [[flat-discount-stacking]]), and leaves out Color settings and the amount label. Target sub-forms, customer groups and dates are the same on both; Discount limits show for every target on the code form.

The **Generate a discount code** helper writes a random code, or switches to barcode prefix matching for EAN formats; see [[flat-discount-form-entry-sub-forms]].

### Activate / deactivate row toggle

Inline switch on the list row. It takes effect immediately, any number of times.

### Delete

Row trash icon triggers a confirm dialog. Deleting also removes the discount's customer-group, target, and customer restrictions. A discount used by a smart collection or an XML import/sync task cannot be deleted from the list: *"This discount cannot be deleted because it is still used in: {usages}"*.

### General-settings fields

| Field | Backend key | What it does | Validation |
|-------|-------------|--------------|------------|
| **Discount status** | `active` | Active = fires at checkout. Inactive = configured but skipped. | `yes` / `no`. |
| **Discount name** | `name` | Merchant-facing label. | Required, max 191 chars. *"Name must be less than 191 characters"* / *"Name is required"*. |
| **Discount type** | `type` | Set to **Fixed amount** = `flat`. | In `flat,percent,shipping,fixed,quantity`. *"Type must be one of: flat, percent, shipping, quantity"*. |
| **Discount value** | `type_value` | The currency amount; what it comes off depends on the target ([[discount-stacking-amount-by-target]]). Entered in EUR; stored as cents. | Numeric. A blank value is sent as 0 and saves. See [[flat-discount-value-mechanics]]. |

## Related

- [[marketing-discounts-flat]] — hub.
- [[flat-discount-targeting]] — what each Discount target sub-form does.
- [[flat-discount-value-mechanics]] — `type_value` cents storage + no maximum amount.
- [[flat-discount-eligibility]] — date range, customer groups, region, limits.
- [[flat-discount-stacking]] — `code_apply` / `apply_regular_price` rules on the code-variant form.
- [[marketing-discounts]] — Discounts list view.
- [[flat-discount-form-entry-sub-forms]] — sliding sub-forms and the Generate-code helper.

## Open questions

None.
