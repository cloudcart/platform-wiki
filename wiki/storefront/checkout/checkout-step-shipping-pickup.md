---
type: storefront-page
nav_path: "Storefront → Checkout → Shipping → To office / locker"
route_name: checkout.shipping.address
route_path: /checkout/shipping-address
themes_using: [all]
aliases: ["Checkout to-office", "Checkout to-locker", "Pickup point picker storefront", "Office picker no map", "Locker picker no map", "Доставка до офис", "Доставка до локер", "Без карта Google"]
tags: [storefront, checkout, shipping, office, locker, pickup-points, google-maps]
plan_gates: []
created: 2026-06-12
updated: 2026-12-11
source_count: 5
---

> Part of [[checkout]]. See [[checkout-step-shipping]] for the channel picker and the sibling [[checkout-step-shipping-address]] for the to-address channel.

# Checkout — Shipping to office / locker (with + without Google Maps)

## Purpose

The customer picks a specific **carrier-owned pickup point** — an Econt office, a Speedy office, a BoxNow locker, an Econtomat, a Speedy APT — to receive the order at. This page documents the storefront UI: the same template handles BOTH "to office" and "to locker" parameterised by `$officeType`; the same template is rendered with **or without** Google Maps; the same `<select>` typeahead is the universal search affordance.

For the carrier-side mechanics (which carriers expose which networks, the offices API, the waybill) see [[shipping-provider-mech-pickup-points]].

## URL & route

See `route_name` and `route_path` in frontmatter. This is a sub-section of [[checkout]] — the parent `/checkout` page hosts these step containers; container reload routes are listed under "Where to find it".

## How it loads

Loaded as a sub-region of the `/checkout` page (see [[checkout-page-routing]] for the parent route + middleware stack). On step transitions, the container is GET-reloaded via its `data-ajax-box` URL — see [[checkout-flow-storefront-backend-bridge]] for the full reload-fragment map.

## Where to find it

Inside the shipping-type accordion ([[checkout-step-shipping]]) when the customer picks the **Office** or **Locker** radio. DOM container: `<div class="js-checkout-{officeType}-holder">` where `{officeType}` is `office` or `locker`. The template path is the theme templates — one file, two modes.

## What the customer sees

The form has **two blocks** stacked top to bottom:

### Block 1 — Customer-info fields (always rendered)

First and last name follow the same hide / required switches as [[checkout-step-shipping-address]]; the phone does not:

- **First name** (gated by `checkout_hide_first_name`).
- **Last name** (gated by `checkout_hide_last_name`).
- **Email** — shown ONLY for guests (`hasGuestEmailInShippingForm`); registered customers don't repeat their email.
- **Phone** — always shown and always required on this form; the **Phone** switch of [[settings-cart-checkout-fields]] (`checkout_hide_phone`) does not hide it or make it optional here.
- **"Use a different billing address" checkbox** — same rendering rules as the parent shipping step.
- **Custom fields** (type=shipping) — chunked into 2-column rows.
- **GDPR / marketing consent** — shown for guests only.

### Block 2 — The pickup-point picker (the "Choose office" / "Choose locker" box)

This is the heart of the step. The block header reads *"Choose office"* / *"Choose locker"* (`sf.checkout.label.choose_office` / `sf.checkout.label.choose_locker`).

The box contains a **`<select>` typeahead** ALWAYS, plus (conditionally) a Google Map + nearby list:

```
┌─────────────────────────────────────────────────┐
│ Choose office │
│ ┌────────────────────────────────────────────┐ │
│ │ Type to search… ▾ │ ← <select> typeahead
│ └────────────────────────────────────────────┘ │
│ ┌────────────────────────────────────────────┐ │
│ │ [ Google Map with markers ] │ ← only if hasGoogleMapKey AND showMap
│ └────────────────────────────────────────────┘ │
│ Nearest offices: │ ← only if Maps available
│ • Sofia Mladost ……………………… 1.2 km │
│ • Sofia Studentski grad ……… 2.4 km │
└─────────────────────────────────────────────────┘
```

## With Google Maps configured

When the store has a Google Maps key with **Show Google Map** on ([[settings-cart-google-maps]]) AND `checkout_hide_office_map` / `checkout_hide_locker_map` is NOT set:

- The map renders below the `<select>` (class `js-{officeType}s-map`).
- A "localize me" affordance lets the customer use their browser geolocation to recentre the map (`cc-form-field-geolocate`).
- A **nearby list** below the map (`js-nearby-{officeType}s-list`) shows the closest offices/lockers with addresses and distance. Clicking a list row selects that point in the `<select>`.
- Markers on the map are clickable — clicking sets the `<select>` value.

## Without Google Maps — fallback

When NO Maps key OR the merchant has set `checkout_hide_office_map = yes` (or `_locker_map = yes`):

- **NO map** rendered — the `cc-{officeType}s-map-container` div is omitted entirely.
- **NO "localize me"** affordance.
- **NO nearby list** — there is no geo to compute distances against.
- **Only the `<select>` typeahead remains** — the merchant relies on the customer typing to find their pickup point.

This is the **most important fallback** for support tickets — when a customer says *"I don't see a list of offices"*, the answer is usually that the store has no Google Maps API key on [[settings-cart]] OR the merchant disabled the map. The typeahead still works; the customer just needs to start typing.

### One list for every carrier — what each row shows

The office tab and the locker tab each hold the points of **every** active carrier in one list: a carrier logo per row, filter chips per carrier when the map is on, search by name, address or carrier short name. Points the cart does not fit are filtered out. Details, which carriers are included and the submitted value: [[checkout-step-shipping-pickup-list]].

## Settings & fields

| Setting | Where set | Effect |
|---|---|---|
| `google_map_api_key` + `show_google_map` | [[settings-cart-google-maps]] | Map and localize-me need a key with **Show Google Map** on; that switch off works as if no key were set. |
| `checkout_hide_office_map` | [[settings-cart]] | Hides the map for office mode even when Maps is configured. |
| `checkout_hide_locker_map` | [[settings-cart]] | Same for locker mode. |
| `checkout_hide_first_name` / `_last_name` | [[settings-cart]] | Per-field hide / optional / required (the phone stays required here). |

## Business rules

- **The `<select>` typeahead works without a Maps key.** A missing map or nearby list usually means no Google Maps key on [[settings-cart]], not a broken integration.
- **Office and locker share the SAME template** parameterised by `$officeType`. Anything documented above applies to BOTH; the per-channel difference is only the list loaded (`/checkout/offices/0` vs `/checkout/offices/1`) and the displayed label.
- **No "marketplace" mode here.** Marketplace = merchant's own stores (see [[checkout-step-shipping]] §marketplace + [[apps-stores]]). This template is for carrier-owned pickup points only.
- **When the chosen point cannot be used** — the customer gets a *"not found"* or *"invalid"* message under the field and picks another point; messages and cases: [[checkout-step-shipping-pickup-list]].
- **Pickup point persists on the cart and travels through to the waybill.** The `office[id]` value is stored on the cart's shipping address and surfaces at order generation — see [[orders-shipping-waybill]].

## Storefront behaviour

Full DOM → endpoint → reload map: [[checkout-flow-storefront-backend-bridge]].

## JavaScript behaviour

Universal checkout JS hooks (`.js-form-submit-ajax-new`, `.js-checkout-hash-reload`, `cc.checkout.step`): [[checkout-page-javascript]].

## Customisations available to the merchant

See "Settings & fields" above and [[checkout-page-customisation]].

## Theme variations

Shared by every theme from the theme templates; a theme may override a sub-template.

## Known issues / by-design vs bug

- The BoxNow locker-list refresh issue (fixed 16.11.2026) is recorded on [[checkout-step-shipping-pickup-list]].

## Aspect pages

- [[checkout-step-shipping-pickup-list]] — the one-list-for-every-carrier office / locker list (rows, chips, search, which carriers), the fit filter, and the "not found" / "invalid" messages.

## Related

- [[checkout-step-shipping]] — parent (channel picker).
- [[checkout-step-shipping-address]] — sibling (to-address channel).
- [[shipping-provider-mech-pickup-points]] — carrier-side mechanics (offices API, network coverage).
- [[settings-cart]] — Maps key + `checkout_hide_*_map` settings.
- [[apps-econt]] / [[apps-dpdbulgaria-speedy|Speedy]] / [[apps-boxnow]] — carrier integrations that expose offices/lockers.
- [[orders-shipping-waybill]] — the chosen pickup point flows here at order generation.
- [[shipping-provider-mechanism]] — manager catalogue + SUPPORT_OFFICE / SUPPORT_LOCKER capability flags.
- [[settings-geo-zones]] — Maps-key dependency parallels (8 of 11 zone operations also need a Maps key).

## Open questions

None. The list, rows, chips and search were re-checked against the code on 2026-11-09; the not-found messages on 2026-11-17.
