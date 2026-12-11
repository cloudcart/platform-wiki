---
type: storefront-page
nav_path: "Storefront → Checkout → Shipping → To address"
route_name: checkout.shipping.address
route_path: /checkout/shipping-address
themes_using: [all]
aliases: ["Checkout to-address", "Checkout address form", "Saved shipping address list", "Add new shipping address inline", "Доставка до адрес", "Localize me!", "Локализирай ме!"]
tags: [storefront, checkout, shipping, address, customer-address]
plan_gates: []
created: 2026-06-12
updated: 2026-12-11
source_count: 3
---

> Part of [[checkout]]. See [[checkout-step-shipping]] for the channel picker and the sibling channels [[checkout-step-shipping-pickup]].

# Checkout — Shipping to address

## Purpose

The "to address" channel — the courier delivers the order to a typed customer address. This page documents the **address-selection UX** the customer sees: when they have saved addresses they pick one; when they don't they fill in a new address form inline.

## URL & route

See `route_name` and `route_path` in frontmatter. This is a sub-section of [[checkout]] — the parent `/checkout` page hosts these step containers; container reload routes are listed under "Where to find it".

## How it loads

Loaded as a sub-region of the `/checkout` page (see [[checkout-page-routing]] for the parent route + middleware stack). On step transitions, the container is GET-reloaded via its `data-ajax-box` URL — see [[checkout-flow-storefront-backend-bridge]] for the full reload-fragment map.

## Where to find it

Inside the shipping-type accordion (see [[checkout-step-shipping]]) when the customer picks the **address** radio. DOM container: `<div class="js-checkout-shipping-address-holder">`.

## What the customer sees — two states

The template (`shipping-address/address.tpl`) branches on `$addresses->count`:

### State A — Customer has saved addresses (`$addresses->count > 0`)

A nested accordion of address cards, each:

- **Radio button** with the formatted address text (`$a->format(false)` — the multi-line "Name, Phone, City, Street, Country" stamp).
- **Pencil edit icon** — opens the saved address in an ajax side panel (route `site.account.address.shipping.edit`) where the customer can change it without leaving checkout. See [[customers-details-shipping-addresses]] for the panel.
- The default address is auto-selected (`$cc_cart->customer->default_address_id`).

A final accordion row reads **"+ Add new address"** — opens the create form in the same ajax side panel (route `site.account.address.shipping.create`).

### State B — Customer has no saved addresses (guest OR registered with no address)

The full address form renders inline. The form template is the canonical `customer/address/_form.tpl` shared with [[customers-details-shipping-addresses]]; the input prefix is `checkout[shipping][address]` so all field names nest under that key on submit.

Field set + visibility per `checkout_hide_*` settings (from [[settings-cart]]):

| Field | Required by default | Settings key |
|---|---|---|
| First name | yes | `checkout_hide_first_name` |
| Last name | yes | `checkout_hide_last_name` |
| Email (guest only) | yes | (always shown when guest) |
| Phone | yes | `checkout_hide_phone` |
| Country | yes | (always shown) |
| State / region | depends | (driven by selected country) |
| City | yes | (always shown) |
| Post code | depends | `post_code_not_required` (switch **Require postal/zip code at checkout**, inverted) |
| Street name | yes | `checkout_hide_street_name` |
| Street number | yes | `checkout_hide_street_number` |
| Additional information: Apt, suite, etc. | optional | `checkout_hide_additional_information` |
| Custom fields (`type=shipping`) | per-field | [[customers-custom-fields]] |

Each `checkout_hide_*` setting takes one of three values: `hidden` (field removed), `optional` (rendered but not required), or `required` (rendered + required). Default for missing keys is `required`.

### Google Maps integration

The store uses Google Maps when it has a Google Maps key **and** the **Show Google Map** switch is on (the switch off works as if no key were set) — see [[settings-cart-google-maps]]. Then:

- The customer types into one address search field. Picking a suggestion, dragging the map pin, or the **Localize me!** / **Локализирай ме!** button beside the field sends the address parts to the platform (a POST to `/api/v1/geo-zones/format/{language}`), and the standardised answer fills country, region, city, street, street number, post code and coordinates. A point outside the store's delivery countries shows the country error and clears the fields.
- **Localize me!** asks the browser for the customer's location, so the browser's permission prompt appears; when the customer refuses, the button disappears.
- An interactive map appears below the search field, unless **Show Google map in addresses** is off (`checkout_hide_address_map`); that switch removes only the map, the search field and **Localize me!** stay.

Without a key, or with **Show Google Map** off:

- Only the input fields are rendered — no map, no place autocomplete, no **Localize me!**.
- Country is a dropdown; region (State) and city are free-text fields. The address is saved as typed: there is no list to pick a city from, so any city name is accepted. Without a key the store's geo zones hold only country and post-code rules ([[geo-targeting-address-resolution]]), so the typed city does not decide a zone.

## Settings & fields

| Setting key | Where set | Effect on this step |
|---|---|---|
| `checkout_hide_first_name` / `_last_name` / `_phone` / `_street_name` / `_street_number` / `_additional_information` | [[settings-cart-checkout-fields]] | `hidden` / `optional` / `required` per field. |
| `post_code_not_required` | [[settings-cart-checkout-fields]] | Whether the post code is required. |
| `show_google_map`, `checkout_hide_address_map` | [[settings-cart-google-maps]] | Master switch for map and autocomplete; the map alone on this step. |
| `checkout_hide_billing_address` / `checkout_require_billing_address` | [[settings-cart]] | Controls the billing-address checkbox below the address (see [[checkout-step-shipping]]). |
| `default_country` | [[settings-general]] | Default country in the country picker. |
| Custom fields (type `shipping`) | [[customers-custom-fields]] | Adds extra fields to the form. |

## Business rules

- **Address selection writes to the cart immediately on submit.** The form POSTs to `checkout.shipping.address.save`; the controller binds the chosen address (or saves the new one) to `cart.customer_shipping_address_id` and advances the step machine.
- **Coordinates filled on save.** With a Google Maps key (and **Show Google Map** on), a manually-typed address without map interaction gets its lat / lng looked up from its post code, city and country when it is saved; without a key it is saved without coordinates — see [[customer-shipping-address-save-hooks]].
- **Editing a saved address opens a side panel, NOT inline edit.** The customer's edit interactions don't disrupt the checkout DOM; on save the address card refreshes via ajax and the customer continues.
- **Guest customers without a saved address see ONLY the form** — no "saved addresses" list. The form fields render directly inside `js-checkout-shipping-address-holder`.
- **Checks on save.** The address passes the storefront's address checks: the fields required by the settings above, a post code valid for the country, a phone number valid for the country. Each error shows under its field and the step stays open. With Google Maps, a filled place fires `cc.place.change` ([[checkout-page-javascript]]).

## Storefront behaviour

See [[checkout-flow-storefront-backend-bridge]] for the DOM → endpoint → cart-attribute → reload-fragment map.

## JavaScript behaviour

The container uses the universal checkout JS hooks — `.js-form-submit-ajax-new` (intercepts form submit, processes JSON response), `.js-checkout-hash-reload` (URL hash → auto-reload on page entry), `cc.checkout.step` event. Full catalogue: [[checkout-page-javascript]].

## Customisations available to the merchant

Merchant-controlled settings affecting this section are listed under "Settings & fields" above. Full theme-wide customisation catalogue: [[checkout-page-customisation]].

## Theme variations

The template is shared from the theme templates — every theme inherits the same DOM unless it overrides a sub-template.

## Known issues / by-design vs bug

None recorded.

## Related

- [[checkout-step-shipping]] — the parent (channel picker).
- [[checkout-step-shipping-pickup]] — sibling: office + locker channels.
- [[customers-details-shipping-addresses]] — the saved-addresses entity + the ajax side panel for edit/create.
- [[customer-shipping-address-save-hooks]] — geo auto-heal on save.
- [[customer-shipping-address-validation]] — server-side validation rules the form must pass.
- [[customer-shipping-address-google-maps]] — Google Maps autocomplete configuration.
- [[settings-cart]] — `checkout_hide_*` settings catalogue.
- [[settings-general]] — `default_country`.
- [[customers-custom-fields]] — custom fields on the shipping form.
- [[geo-targeting-address-resolution]] — how a saved address is matched to countries, regions and cities.

## Open questions

None. (`cc.place.change` fires once per filled place, after the platform's answer.)
