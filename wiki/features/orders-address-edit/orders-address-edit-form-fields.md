---
type: feature
nav_path: "Orders → Order details → Address → Form fields"
route_name: admin.orders.address.shipping.edit
route_path: /admin/orders/address/{shipping|billing}/{order_id}/edit
aliases: ["Order address form fields", "Област", "ИН по ЗДДС", "Булстат/ЕИК или ЕГН", "Address form panels", "Address edit field list", "Billing company fields", "Shipping address fields"]
tags: [orders, address, fields, forms]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[orders-address-edit]]. See the hub for related aspects (flows, office/locker, propagation, side effects).

# Order address — form fields (Panels A / B / C)

## Purpose

The address-edit feature opens THREE distinct panel templates depending on the action — full Edit form, Change saved-address picker, and the Office menu entry. This page is the field-by-field inventory across all three, separated by shipping vs billing where they differ.

## Where to find it

All three panels open as slide-from-right side-panels (`side-panel` chrome — Cancel + Save buttons in the header). The merchant reaches them from the address blocks in the [[orders-details]] sidebar. See [[orders-address-edit-flows]] for the exact entry-point matrix.

## What the merchant can do here

The merchant fills in the panel's fields and clicks **Save** to commit. Cancel discards. Each panel has a different field shape.

### Panel A — Edit / Add (`address/form.tpl`)

This is the full address form. It has up to four sections:

1. **Shipping-method radio row** (shipping only, courier-dependent) — see [[orders-address-edit-office-locker]].
2. **Standard address fields** (everyone).
3. **Billing-specific company fields** (billing only).
4. **Update-in-profile toggle** at the bottom — see [[orders-address-edit-propagation]].

### Panel B — Change (`address/change.tpl`)

ONE field only — a dropdown of the customer's saved addresses. No typing. See below for the field table.

### Panel C — Office (`address/office.tpl`)

Route `admin.orders.address.office.edit`; the order page shows no link to it. It re-uses the standard address form, not an office picker; office picking goes through Panel A's Office radio ([[orders-address-edit-office-locker]]).

## Settings & fields

### Standard address fields (shipping + billing — Panel A)

| Field | Required | Notes |
|-------|----------|-------|
| First name | Yes | Recipient name. |
| Last name | Yes | Recipient name. |
| Country (*Държава*) | Yes | Autocomplete + flag. |
| State (*Област*) | Yes | Region; filled by the address lookup and saved with the address. |
| City (*Град*) | Yes | Autocomplete via Google Places when configured per [[settings-cart]]. |
| Postal code | Yes | |
| Street | Yes | |
| Street number | Yes | |
| Additional info | No | Apartment, suite, building — free-text. |
| Phone | Yes | International phone input (`js-phone-intl`); country-iso2 + IP auto-detect; error label *"Invalid phone number"*. |

The address-fields block is included from the SAME partial template that drives [[customers-details-shipping-addresses]] (`customers/details/addresses/_form.tpl`), so the merchant gets exactly the same form layout used on the customer profile.

### Billing-specific extra fields (Panel A — billing only)

| Field | Required | Notes |
|-------|----------|-------|
| Company name (*Име на фирма*) | Per checkout setting | |
| Company VAT identification number (*ИН по ЗДДС*) | Per checkout setting | VAT ID for invoicing. |
| Company registration number (*Булстат/ЕИК или ЕГН*) | Per checkout setting | |
| Company owner (*МОЛ на фирма*) | Per checkout setting | |

Billing addresses do NOT have a shipping-method radio row and do NOT support office / locker. Billing is always "to address".

### Office / Locker picker fields (Panel A — shipping, when Office or Locker radio is selected)

| Field | Element | Notes |
|-------|---------|-------|
| Office / Locker picker | Select2 AJAX-loaded | Searches through `apps.<courier>.offices` or `.lockers` — see [[orders-address-edit-office-locker]]. |
| Office name | Hidden input | Auto-set when picker selection changes. |
| First name | Required text input | Recipient name. |
| Last name | Required text input | Recipient name. |
| Phone | International phone input | Same `js-phone-intl` widget as the address form. |

### Panel B field (Change — both shipping and billing)

| Field | Element | Notes |
|-------|---------|-------|
| Customer address | Select2 dropdown | Lists all of the customer's saved addresses (`{$addresses}` from the controller). Each option's label is the formatted address minus the name. When the order's current address has a link to a saved address, the matching option is pre-selected. |

POSTs to `admin.orders.address.{shipping|billing}.change` with `customer_address_id`. See [[orders-address-edit-side-effects]] for what happens on save.

### Update-in-profile toggle (Panel A)

A checkbox at the bottom of the Panel A form:

- **Field name**: `update_address_in_profile`, value `1`.
- **Default**: unchecked.
- **Effect** (shipping): when checked, the address is also written to the customer's saved shipping addresses; when unchecked, only the order changes. The billing form shows the same checkbox, but a billing save ignores it.

See [[orders-address-edit-propagation]] for the full propagation rules (including the asymmetric automatic billing propagation).

## Business rules

### Shipping vs billing field shape

The two shapes diverge in three places:

- Shipping has the shipping-method radio row (when the courier supports offices / lockers); billing never does.
- Billing has four extra company fields (name, VAT, registration number, owner); shipping does not.
- Both show the update-in-profile checkbox; only a shipping save reads it (billing propagates automatically).

### Phone field is the same widget as the customer profile

The `js-phone-intl` widget normalises the phone to international format, validates against the selected country's pattern, and surfaces a per-field error message when invalid. The same widget runs on [[customers-details]] and the checkout flow, so the field UX is consistent across the platform.

### Google Places integration

The City field has Google Places autocomplete when the merchant has configured a Google Maps API key on [[settings-cart]]. Without the key, the field falls back to a plain text input. The autocomplete is driven by `data-google-place-country_id` and `data-google-place-locality_id` attributes on the address-fields partial.

### Required vs optional

First name, Last name, Country, State, City, Postal code, Street, Street number and Phone are required. **Additional info** and the four company fields follow the store's checkout field settings ([[settings-cart-checkout-fields]]): Company name and Company VAT identification number are required unless set to optional or hidden; Company registration number and Company owner only when set to required.

### Smarty + jQuery + AJAX panels

- Forms open as slide-from-right panels (`data-ajax-panel`).
- Submission uses `ajaxForm`.
- After save, the platform auto-cascades reload of the address card, summary, and history — see [[orders-address-edit-side-effects]].

## Related

- [[orders-address-edit]] — hub.
- [[orders-address-edit-flows]] — which panel for which operation.
- [[orders-address-edit-office-locker]] — the shipping-method radio row + picker.
- [[orders-address-edit-propagation]] — what the Update-in-profile checkbox does.
- [[orders-address-edit-side-effects]] — what happens after Save.
- [[customers-details-shipping-addresses]] — same `_form.tpl` partial, customer-profile context.
- [[customers-details-billing-addresses]] — billing equivalent.
- [[settings-cart]] — Google Maps API key for City autocomplete.

## Open questions

- None.
