---
type: feature
nav_path: "Marketing → Discounts → Percent → Editor"
route_name: discounts-create
route_path: /admin/marketing/discounts/create/global, /admin/marketing/discounts/create/code
aliases: ["Percent discount editor", "Percent discount form", "Discount with promo code form"]
tags: [marketing, discounts, percent, editor]
plan_gates: ["discount_global", "discount_coupon"]
created: 2026-06-10
updated: 2026-12-11
source_count: 2
---

> Part of [[marketing-discounts-percent]]. See the hub for the other aspects (fields, targeting, stacking, validity, plan gates, programmatic access).

# Percent discount — editor (form, sections, sub-flows)

## Purpose

The admin form for a no-code or code-based Percent discount. It is the same form as the Flat and Shipping discounts, with **Discount type** set to **Percentage**.

## Where to find it

From [[marketing-discounts]], click **+ Add discount** to open the type-picker modal. Two cards open the Percent editor:

- **Global discount** card → `/admin/marketing/discounts/create/global`. For a no-code Percent.
- **Discount with promo code** card → `/admin/marketing/discounts/create/code`. For a promo-code Percent.

Once on the form, the merchant sets **Discount type → Percentage** in the General settings block.

## What the merchant can do here

### Form sections (top-to-bottom)

Sections of the **Global discount** form (the **Discount with promo code** form adds the code-generator and region blocks and leaves out Color settings and the amount label):

1. **General settings** — name, status (active/inactive), discount type (Fixed amount / Percentage / Free shipping), discount value (for Percentage, the percent as a whole number 0-100 — e.g. `15` for 15%, not `0.15`).
2. **Discount target** — pick where the discount applies (every product in the cart, orders-over, specific products, category, vendor, smart collection, or category+vendor). See [[percent-discount-targeting]].
3. **Discount limits** — total uses and per-customer uses (visibility: see the table below).
4. **Customer groups** — restrict to specific groups or "All groups".
5. **Registered users only** — restrict to logged-in customers (visibility: see the table below).
6. **Color settings** — background and text color for the discount label on storefront.
7. **Discount's amount in label** — a radio with **two** choices for what to display on the product label: "As percent" or "As fixed amount". For Percent, defaults to "As percent".
8. **Date range** — start / end dates, or "No expiration"; on the Global form also the two countdown switches ([[discounts-badge-and-countdown]]).

For code-based variants, the form additionally shows:

- **Generate a discount code** — the code string, barcode mode (EAN-13 / EAN-8), `code_apply` ("The discount is applied even when the cart contains discounted products"), `apply_regular_price` ("Apply to the regular price of products, if this discount is greater").
- **Region (Geo zone)** — restrict to a specific shipping region or "Make it Global".

### Form sub-flows triggered by field choices

| Trigger | Sub-flow / visible block |
|---------|--------------------------|
| Picking **Discount target → Orders over** | Slides open: `order_over` currency input + *"Save the discount on your order"* switch (help: *"If the option is enabled and when editing an order that includes this discount and the conditions are not met, the discount will not be removed."*). |
| Picking **Discount target → Specific products** | Slides open: multi-pick product search (api `/admin/api/core/products`). |
| Picking **Discount target → Product category/categories** | Slides open: warning info-box (*"The discount will only be applied to the main product category"*) + multi-pick category search. |
| Picking **Discount target → Product vendor/s** | Slides open: multi-pick vendor search. |
| Picking **Discount target → Smart collection/s** | Slides open: multi-pick smart collection search. |
| Picking **Discount target → Category + vendor** | Slides open: same warning box + category multi-pick + vendor multi-pick. |
| Picking **Discount target ∈ {all, order_over}** | The **Discount limits** block becomes visible. Otherwise hidden on this form; on the code form it shows for every target. |
| Picking **Discount target = order_over** | The **Registered users only** block becomes visible, on both the Global discount and the promo-code form. Otherwise hidden. |
| Toggling **Customer groups → All groups OFF** | Slides open a multi-pick list of every customer group, the system groups Default and Guests included. A shopper who is not signed in is matched as Guests; a signed-in customer by their own group. |
| Toggling **Region → Make it Global OFF** (code variant only) | Slides open: single-pick geo-zone search (api `/admin/api/core/settings/geo-zones/search`). |
| Toggling **No expiration ON** | Wipes `date_end` and clears any date-end errors. |
| Toggling **Code format → Barcode EAN13** or **EAN8** | The free-text "Generate" button hides; the **"The value from the field should be used as the barcode prefix."** switch appears below. |
| Toggling **code_apply ON** (in code variant) | The *"Apply to the regular price of products, if this discount is greater"* switch appears — see [[percent-discount-stacking]]. |

### Generate-code helper

Inside the code-variant form, the **Generate a discount code** field-block has the code-generator helper: a code-format dropdown + literal-code text input + a *Generate* button (visible only when format = "Code"). Clicking *Generate* writes a random 10-character uppercase code of letters and digits into the code input.

### Activate / deactivate toggle

From the Discounts list, the merchant uses the row's **Active** switch to flip the discount on/off. It takes effect immediately, any number of times.

### Saving the form

Any change opens the save bar at the bottom: *"You have unsaved changes"* with **Save changes** and **Discard changes**. A successful save shows *"All settings are saved successfully"*. Saving a new discount opens its edit form (`/admin/marketing/discounts/edit/{id}`); the merchant stays on the form, and the new row is at the top of the Discounts list when the list is opened again (newest first, 25 per page). Leaving the page with unsaved changes asks *"Leave page with unsaved changes?"* (**Stay on page** / **Leave without saving**). Before sending, the form checks the dates: Start date is required (*"Field is required"*), the end date must be after the start (*"The end date must be after the start date"*), and without **No expiration** an end date is required (*"The end date is required"*).

### Delete confirmation

The row's trash icon triggers the generic delete-confirmation dialog (*"Are you sure?"*), then the discount is removed. A discount used by a smart collection or an XML import/sync task cannot be deleted from the list: *"This discount cannot be deleted because it is still used in: {usages}"*.

## Settings & fields

The full field catalogue (every key, default, validation string) lives on [[percent-discount-fields]].

## Business rules

- **Percentage** creates a Percent discount from either card; the two differ only in whether the discount carries a code.
- The "Save the discount on your order" (`force_save`) switch is offered only for the `order_over` target — see [[percent-discount-targeting]].

### Staff access and the Customer groups picker

The editor opens for a Moderator with **Marketing** (**Маркетинг**) or its **Discounts** (**Отстъпки**) row. The **Customer groups** picker loads the store's groups through the customer-groups list, which needs a second right: the whole **Customers** (**Клиенти**) row or its **Customer groups** (**Клиентски групи**) row. A Moderator with Discounts but neither of those sees an empty picker and cannot restrict a discount to a group; the Administrator always sees the groups. The fix is to tick **Customer groups** for that Moderator in Settings → Staff ([[settings-staff-permissions-tree]]).

## Related

- [[marketing-discounts-percent]] — hub.
- [[marketing-discounts]] — parent feature; the type-picker modal lives there.
- [[percent-discount-stacking]] — `code_apply` + `apply_regular_price` semantics.
- [[percent-discount-validity]] — date rules.
- [[customers-custom-groups]] — customer-group picker contents.
- [[geo-zone]] — geo-zone picker contents (code variant).

## Open questions

None.
