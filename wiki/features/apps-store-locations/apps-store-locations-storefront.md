---
type: feature
nav_path: "Apps → Store Locations"
route_name: apps.store_locations.overview
route_path: /admin/apps/store_locations, /admin/apps/store_locations/zones
aliases: ["Store Locations storefront", "Store Locations address picker", "store_location cookie", "Choose delivery location", "Product not visible in my zone", "Access to site without an address", "You have not entered an address!", "Избор на адрес за доставка", "Локации витрина"]
tags: [apps, administration, inventory, multi-warehouse, geo, storefront]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 1
---

> Part of [[apps-store-locations]]. See the hub for the settings and the other rules.

# Store Locations — on the storefront

## Purpose

What a customer experiences on the storefront once Store Locations is installed: the cookie that remembers their delivery location, the address picker (and the two modes of **Access to site without an address**), and the catalog filtered strictly by the customer's zone.

## Where to find it

The behaviour is on the storefront. It is configured in Sidebar → Apps → **Store Locations** → Settings ([[apps-store-locations-settings]]).

## What the merchant can do here

- Choose whether customers must pick an address before browsing (toggle OFF) or may browse with replaced *Buy* buttons (toggle ON).
- Make a product visible in another zone by adding it to a shop in that zone.

## Settings & fields

The fields (**Cookie validity**, **Access to site without an address**, **Select a page**, **Main store**, the buy-button texts) are on [[apps-store-locations]] and [[apps-store-locations-settings]].

## Business rules

### Cookie-driven storefront stock

On first visit the customer picks a delivery address; the platform writes a `store_location` cookie holding their geo zone, and later visits show stock only for that location. The cookie is read **only on the storefront** — admin and theme-builder browsing never trigger zone-based filtering. With no cookie, the customer must select a location (toggle OFF) or sees the **Main store** catalog (toggle ON).

The `store_location` cookie stores the full structured address, not just a zone ID: `country_name`, `city_name`, `quarter_name`, `street_name`, `street_number`, `geo_zone_id`, and a `no_address_exist` boolean. A storefront navigation module renders these under a map-marker icon (e.g. "Bulgaria, Sofia, Lozenets, Vitosha 100"), exposing the zone as a `zone_id` HTML attribute for theme styling. Clicking the marker re-opens the picker; a different address overwrites the cookie and refreshes the catalog filter on the next page load.

### Address-picker UX (the "Access to site without address" toggle)

Two storefront modes:

- **OFF (default)** — until the customer picks an address, the platform redirects them to the address-picker page (the **Select a page** setting). They cannot browse the catalog first.
- **ON** — the customer can browse, but the *Buy* button on every card and detail page is replaced with the configured text (`text_buy_listing` / `text_buy_details`) linking to the picker pop-up (route `apps.store_locations.location_popup`). This is the "tell us your location first" upsell. The merchant must also pick a **Main store** ([[apps-store-locations]]). Once the customer selects an address the cookie populates and normal *Buy* buttons return.

The picker is **manual** — there is no automatic IP-geo zone detection. If the entered address matches no defined zone, the cookie stores `no_address_exist = true` and the buy buttons show the alt text (`no_exist_address`). When no address can be resolved, storefront templates fall back to the same localised string, typically *"You have not entered an address!"*.

### Catalog filters strictly by zone — no cross-zone shipping

With a `store_location` cookie set, the catalog is limited to products stocked in shops linked to the customer's zone. Admin warns: *"Attention! Only products that have been added to the selected stores will be visible in the selected area"*. Products stocked only in another zone do not appear — there is no built-in cross-zone "longer delivery time" mode. To sell cross-zone, the merchant must add the product to a shop in that zone too.

## Related

- [[apps-store-locations]] — hub.
- [[apps-store-locations-settings]] — the settings that drive the picker.
- [[settings-geo-zones]] — zone definitions the address is matched against.
- [[apps-stores]] — the shops whose stock the catalog shows.
- [[settings-cart-google-maps]] — the Google Maps API key the picker needs.

## Open questions
