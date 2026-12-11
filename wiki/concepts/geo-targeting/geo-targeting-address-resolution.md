---
type: concept
nav_path: "Concept → Geo targeting → Address resolution"
aliases: ["Address-to-zone resolution", "Shipping vs invoicing address for geo", "invoicing_address setting", "Google Maps Places autocomplete", "City dataset", "GeoNames", "Village in a geo zone", "Auto-heal saved addresses", "Zone name translation", "Geo performance", "Адреси и зони"]
tags: [shipping, tax, geo, addresses, google-maps, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 1
---

> Part of [[geo-targeting]]. See the hub for the other aspects (zones, polygons, distances, post-codes, IP detection, feature resolution).

# Geo targeting — Address resolution

## Definition

Once a customer enters an explicit address (at checkout or in their profile), the platform must decide **which address** feeds zone matching for which feature, **how** that address is converted into the inputs zone rules need (country / region / city / coordinates / post code), and **what** assists or backfills the resolution.

This page covers the input side of geo-targeting: address selection, the Google Maps integration that enriches input, where city and region codes come from, zone-name behaviour, and the resulting performance characteristics.

## Scope

Covered:

- Which customer address each feature reads (shipping address vs invoicing address; the `invoicing_address` setting on [[settings-cart]]).
- Google Maps integration (Places autocomplete on zone forms; draw-on-map for polygons; center-pin for distances; auto-heal of saved addresses).
- Where city and region rules get their codes (Google Places + GeoNames).
- Zone names are not per-language translatable.
- Performance / caching properties of the zone-matching engine.

Not covered:

- The pre-login IP fallback — see [[geo-targeting-ip-detection]].
- The actual zone rule types — see [[geo-targeting-zones]].
- Polygon / distance shape mechanics — see [[geo-targeting-polygons]] / [[geo-targeting-distances]].

## Contrasts

- **Shipping address vs invoicing address** — shipping always uses the shipping address; tax uses the invoicing address (controlled by `invoicing_address` on [[settings-cart-checkout-fields]] — shown as Shipping address until the merchant saves Billing address).
- **Google Places autocomplete vs static dropdown** — with the Google Maps API key set, the zone-add form uses Places autocomplete for every rule type. Without the key the rule form offers only a **country** picker and three operations (*Includes*, *Includes all locations except country*, *Includes only post codes in country*): no region, city or neighbourhood rule ([[settings-geo-zones-google-maps]]).
- **Google Places vs GeoNames codes** — the place itself is picked from Google Places autocomplete; the region and area codes saved with the rule come from the GeoNames geographic service (see below).
- **Per-locale zone name (NO) vs per-locale storefront strings (YES)** — zone names are single store-wide strings, no per-language overrides through [[settings-translations]].

## Which address each feature reads

Once a customer has an explicit address on file:

- **Shipping zone** uses the **shipping address**.
- **Tax zone** uses the **invoicing address** controlled by [[settings-cart]] → `invoicing_address` (see [[settings-cart-checkout-fields]] for the default).
- **Discount region** uses the same address as tax by default (but discount-specific rules can override).
- **Customer-group region** uses the customer's primary address.

Switching `invoicing_address` from Billing to Shipping shifts which address feeds tax matching — useful when the merchant's accounting policy treats the delivery location as the tax-relevant one.

## Google Maps integration

When the merchant has a Google Maps API key set in [[settings-cart]] → Google Maps section:

- The Add Zone form's location inputs are replaced with a **Google Places autocomplete** ("Start typing the name of the state, county or country..."). The user picks from suggestions and the platform parses the picked Place into the appropriate country / region / city fields.
- For polygons, [[geo-polygons-settings-main-new]] shows a **draw-on-map UI** where the merchant clicks to define polygon vertices.
- For distances, [[settings-geo-distances]] shows a **center-pin + radius UI**.
- The **auto-heal step** that backfills missing `state` and `city_id` on saved addresses is also gated by the Google Maps key.

Without a Google Maps API key, zone rules are limited to whole countries and post codes. Polygon and distance rules match on the address's **map coordinates**, which come from the storefront's map pin or address search (both need the store's Google Maps key, [[settings-cart-google-maps]]), from a chosen courier office or locker, or, before the shopper has given an address, from the visitor's location by IP. With the key, a saved address with post code, city and country but no coordinates is looked up by those values ([[customer-shipping-address-save-hooks]]); without it nothing is looked up, and there is no coordinate dataset of its own; an address without coordinates matches no polygon or distance rule.

## Where city and region rules get their data

There is no CloudCart list of settlements. A region, city or neighbourhood rule is picked through Google Places autocomplete (a city rule offers the places Google classes as cities, which includes villages). On save, the platform looks the picked place up in the **GeoNames** geographic service, by its map coordinates first and by its name second, and stores the place's first-level region code and its second-level area code (in Bulgaria, the municipality) with the rule. A city rule then matches an address in the same country and region, with the same locality name and the same area code. When the lookup finds no region for the place, the rule is saved but matches no address.

A shopper's address gets the same codes when it is entered with the map or address search. For an area that is not a single settlement, the merchant can instead:

1. Use the **post-code operation (11)** with the matching postal pattern — see [[geo-targeting-post-codes]].
2. Use the **polygon operation (9)** to draw the area on a map — see [[geo-targeting-polygons]].

## Zone names are NOT per-language translatable

The zone's `name` is a single store-wide string. There is no `locale` field. The same name appears in every storefront language and every admin language. Multi-language merchants should pick a name that works across all storefront languages (a country code, a brand-style label) since it shows verbatim everywhere — there is no path through [[settings-translations]] to override zone names per locale.

## Performance

The geo-zone matching engine iterates each defined zone's rules at checkout / cart-display time. Each rule type has a dedicated lookup strategy (verify):

- Country / region / city — lookup tables.
- Polygons — spatial geometry index.
- Distances — haversine (spherical law of cosines) on lat/lng.
- Post-code — patterns table.

For a merchant with hundreds of zones, iteration cost stays in the order of milliseconds. The full lookup cache invalidates on save so changes take effect immediately (verify).

## Where it applies

- [[checkout-flow]] — where the customer enters an address; zone matching fires here.
- [[settings-cart]] — `invoicing_address` chooses which address feeds tax; Google Maps API key enables autocomplete and auto-heal.
- [[customers-custom-groups]] — group region restrictions read the customer's primary address.
- [[orders-details]] — the order snapshots the matched address and zone state.
- [[analytics-orders-by-country]] — country-level analytics rolls up from snapshotted addresses.

## Related

- [[geo-targeting]] — hub.
- [[settings-cart]] — `invoicing_address`, Google Maps API key.
- [[settings-translations]] — does NOT override zone names.
- [[geo-targeting-ip-detection]] — the pre-address fallback layer.
- [[geo-targeting-zones]] — what the address resolves AGAINST.
- [[geo-targeting-feature-resolution]] — how the matched zones are consumed.
- [[checkout-flow]] — where matching fires.
- [[customers-custom-groups]] — customer-group region restrictions.
- [[orders-details]] — order address snapshot.
- [[analytics-orders-by-country]] — country-level analytics.

## Open Questions

- ⏸️ **Auto-heal scope.** The auto-heal step backfills missing `state` and `city_id` on saved addresses when the Google Maps key is present. (verify whether this also touches `country_iso2`, `latitude`, `longitude`)
- ⏸️ **Cache invalidation granularity.** "Full lookup cache invalidates on save" — (verify whether this is per-zone or store-wide, and whether it propagates instantly or via a queue).
