---
type: concept
nav_path: "Concept → Shipping calculation → Geographic gating → Checkout country restriction"
aliases: ["Checkout country restriction", "Served countries at checkout", "Към момента не извършваме доставки до тази държава", "we don't deliver to this country", "At the moment we do not make deliveries to this country", "checkout.err.shipping.country", "country not served at checkout", "delivery country restriction", "country missing from checkout dropdown"]
tags: [shipping, geo, zones, checkout, google-maps, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 1
---

> Part of [[shipping-calculation]]; aspect of [[shipping-calc-geo-gating]].

# Shipping — checkout country restriction ("we don't deliver to this country")

## Definition

Geo gating ([[shipping-calc-geo-gating]]) also drives a storefront-facing restriction: the customer can only choose a shipping-address country that the active shipping methods' geo-zones serve. This page covers how that served-country set is built and the two ways the checkout enforces it.

## Scope

Covered:

- How the served-country set is built from the active methods' geo-zones, and when it collapses to "no restriction".
- The two enforcement paths — Google autocomplete with the error message vs. a pre-filtered country dropdown.
- The parallel billing-address restriction and what the merchant changes to serve a country.

Not covered here: the per-method geo gate itself (zone rule types, polygons, distances, geocoding) — see [[shipping-calc-geo-gating]].

## Contrasts

- **With vs. without a Google Maps API key** — the same served-country set surfaces as an autocomplete error that clears the address, or as a dropdown that simply lacks the country (no error).
- **Shipping vs. billing address** — the shipping restriction comes from the active methods' geo-zones; the billing restriction comes from the store's VAT country settings.

## Where it applies

### Storefront country restriction at checkout (the "we don't deliver to this country" message)

Geo gating also drives a **storefront-facing restriction**: at checkout the customer can only choose a shipping-address country the store actually serves. The **served-country set** is the union of the countries covered by the **active shipping methods' geo-zones**:

- If **any** active method is `restofworld` (no geo-zone), the set is **empty = no restriction** — every country is allowed.
- Otherwise it is the included countries across the active methods' zones (an exclusion zone means "all countries except …").
- The restriction also collapses to "no restriction" when active methods carry **conflicting include/exclude rules**, or when **more than 5 countries** are served **and** a Google Maps API key is set (above that count the shipping cascade enforces availability instead of a hard up-front list).

How the restriction is enforced depends on whether a **Google Maps API key** is set on [[settings-cart]]:

- **With a Google Maps key** — the checkout shipping-address field is a **Google Places autocomplete**. Suggestions are limited to the served countries, and the chosen address is re-checked on selection; picking an address in an unserved country shows the error **"Към момента не извършваме доставки до тази държава"** (EN: *"At the moment we do not make deliveries to this country"*; key `checkout.err.shipping.country`) under the field and **clears the entered address**. (If the autocomplete stops suggesting / selecting **entirely**, that is a different problem — the key is likely on the deprecated **legacy Places API**; see [[settings-cart-google-maps-troubleshooting]].)
- **Without a Google Maps key** — there is no autocomplete; the checkout shows a manual address form whose **country dropdown is pre-filtered to only the served countries**. The customer simply cannot pick an unserved country, so the message never appears — the restriction is the **limited list of options**, not an error.

So the **same source** (the active methods' geo-zones) drives both paths; only the surface differs — an autocomplete error vs. a pre-filtered dropdown. The **billing** address has a parallel restriction driven by the store's **VAT country settings** (not shipping), surfacing the same way via the key `checkout.err.billing.country`.

For the merchant the takeaway: this message (or a missing country in the dropdown) means **the customer's country is not in any active shipping method's geo-zone**. To serve it, widen a method's [[settings-geo-zones|geo zone]] (or add a `restofworld` method).

## Related

- [[shipping-calc-geo-gating]] — the per-method geographic gate this restriction is derived from.
- [[shipping-calculation]] — hub.
- [[settings-geo-zones]] — widening a method's zone to serve a country.
- [[settings-shipping]] — active methods and their `target`.
- [[settings-cart]] — Google Maps API key.
- [[settings-cart-google-maps-troubleshooting]] — autocomplete that stops working entirely (legacy Places API).
- [[checkout-flow]] — customer-facing screen.

## Open Questions

None.
