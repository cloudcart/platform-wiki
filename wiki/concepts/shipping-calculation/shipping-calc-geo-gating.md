---
type: concept
nav_path: "Concept → Shipping calculation → Geographic gating"
aliases: ["Shipping geographic gating", "Shipping geo zones", "Shipping polygon", "Shipping distance zone", "restofworld vs geo_zone", "Geographic scope of shipping method", "Географски обхват на доставка", "Полигон за доставка", "Радиус за доставка", "Към момента не извършваме доставки до тази държава", "we don't deliver to this country", "At the moment we do not make deliveries to this country", "checkout.err.shipping.country", "country not served at checkout", "delivery country restriction", "country missing from checkout dropdown"]
tags: [shipping, geo, zones, polygons, distances, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 1
---

> Part of [[shipping-calculation]]. See the hub for the other aspects (rate models, carrier integrations, the checkout cascade, COD surcharge, discounts + Cart Rules, persistence).

# Shipping — geographic gating

## Definition

**Geographic gating** is Step 2 of the [[shipping-calc-cascade|shipping cascade]]: deciding, for the customer's shipping address, whether a given shipping method is available. Every method on [[settings-shipping]] has exactly ONE `target` value:

| `target` | Meaning |
|----------|---------|
| `restofworld` | Whole-world scope. The method always passes geographic filtering, regardless of the customer's address. |
| `geo_zone` | Single-zone scope. The method passes only if the customer's address matches at least one rule in the linked `geo_zone_id` (the zone from [[settings-geo-zones]]). |

A method that fails the geographic gate is **silently dropped** from the candidate list. No log entry is written; see [[shipping-calc-cascade-zero-match-debug]] for the debug procedure.

**Which address is matched.** The zone is matched against the cart's **shipping address**; when the cart has none yet, its billing address; when it has neither, the visitor's country found from their IP address. The **Application of fees and taxes according to** setting (`invoicing_address`) does not change this: it decides which address the taxes and fees use ([[settings-cart-checkout-fields]]), not which shipping methods pass.

There is no per-zone rate split inside a single method. To charge different prices in different regions with Custom methods, the merchant creates **multiple methods**, each scoped to its own zone (a courier integration gives only one method) — see [[shipping-calc-rate-models]] for the price differentiation.

## Scope

Covered: the `target` field, which address is matched, how zone rules combine, the rule types, polygon and distance matching, the geocoding source, and why a method has one scope.
- The storefront country restriction at checkout (the "we don't deliver to this country" message) and its two enforcement paths — Google autocomplete vs. a pre-filtered country dropdown — detailed on [[shipping-calc-geo-gating-country-restriction]].

Not covered here:

- The rate-row arithmetic that follows successful geo gating — see [[shipping-calc-rate-models]].
- The category, COD-only and pickup-point gates later in the cascade — see [[shipping-calc-cascade]].
- Address geocoding at the customer's checkout step (the form-level resolution) — see [[checkout-flow]].
- Geo concepts used outside shipping (tax, discount targeting) — see [[geo-targeting]].

## Contrasts

- **`restofworld` vs. `geo_zone`** — whole-world catch-all vs. single-zone scope. There is no "two zones" option; if the merchant needs two zones, they create two methods.
- **Country / region / city rules vs. polygon vs. distance** — country / region / city / post-code are rule-based (string match against the address). Polygons are arbitrary drawn shapes. Distances are radii from a centre point. All three feed into the same `geo_zone` via the 11 operation types on [[settings-geo-zones]].
- **Zone rules are OR-combined within a zone, AND-combined across the method's other gates** — any single matching rule inside the zone qualifies; but the geo gate must pass AND the rate-model gate must produce a quote AND the payment-method gate must pass, etc.

## Where it applies

### `target = restofworld` (whole-world)

The simplest scope. Every customer address passes the geographic gate. Used by:

- Stores that ship globally with one method, and catch-all fallback methods.

### `target = geo_zone` (single zone)

The method references a `geo_zone_id` pointing at a zone configured on [[settings-geo-zones]]. The zone contains one or more rules. The method passes the geographic gate if **any one** rule in the zone matches the customer's address.

#### Rule types

The 11 operation types on [[settings-geo-zones]] are exhaustive — country, region (state / province), city, neighborhood, post-code, polygon, distance-from-point, plus exclusion variants of country / region / city / post-code. Examples:

- *"All of Bulgaria"* → country = `BG`.
- *"All of Bulgaria EXCEPT Sofia"* → country = `BG` AND city ≠ `Sofia` (exclusion variant).
- *"Within 5 km of the Plovdiv store"* → distance from `42.1421, 24.7499` ≤ `5000` (metres).
- *"This irregular delivery zone"* → polygon with N vertices on a map.
- *"Post-code 1000-1799 only"* → post-code pattern match.

#### Country normalization

Country lookup uses the customer's address normalised to a **two-letter ISO code**. "UK" / "United Kingdom" / "GB" all resolve to `GB`. The normalisation is platform-side; the merchant configures the zone with the ISO code from the country picker.

#### Polygon match — point-in-polygon

The merchant draws the polygon on [[geo-polygons-settings-main-new]]. At checkout, the platform geocodes the customer's address to a `(latitude, longitude)` pair, then runs a point-in-polygon test against every vertex of the merchant-drawn shape. If the point is inside, the rule matches.

#### Distance match — spherical great-circle

The merchant configures a centre point + radius on [[settings-geo-distances]] (radius is in **METERS**). The platform computes the **spherical-law-of-cosines great-circle distance** between the merchant's centre and the customer's geocoded coordinates, then compares to the radius. If `distance ≤ radius`, the rule matches.

#### Geocoding source

Polygon and distance lookups need the customer's address as `(lat, lng)`. The geocoder is either:

- **Google Maps Places**, when the merchant has set a Google Maps API key on [[settings-cart]]. More accurate at street level.
- **Platform's bundled coordinate dataset**, as a fallback. Coarser (typically city-level); free.

The source is chosen store-wide by whether an API key is set, not per method.

### Why per-method scope is a single value

One method cannot price Zone A and Zone B differently. For Custom methods the merchant creates one method per zone; both appear at checkout if the address matches BOTH zones (e.g., the "rest of Bulgaria" zone is `country = BG`, not `country = BG` except Sofia), so mutually exclusive zones need the exclusion operations — see [[settings-geo-zones]]. A courier integration such as [[apps-dpdbulgaria-speedy|DPD Bulgaria]] is installed once and gives one method; installing it again reuses the same method, so a second DPD Bulgaria method with its own zone cannot be added.

## Aspect pages

- [[shipping-calc-geo-gating-country-restriction]] — the "we don't deliver to this country" checkout restriction: how the served-country set is built from the active methods' geo-zones, and the autocomplete-error vs. pre-filtered-dropdown paths.

## Related

- [[shipping-calculation]] — hub.
- [[shipping-calc-cascade]] — full cascade with geo gating as Step 2.
- [[shipping-calc-rate-models]] — what runs AFTER the geo gate passes.
- [[settings-shipping]] — method-edit screen with the `target` + `geo_zone_id` fields.
- [[settings-geo-zones]] — zone editor with the 11 rule types.
- [[geo-polygons-settings-main-new]] — polygon zone editor.
- [[settings-geo-distances]] — radius zone editor.
- [[settings-cart]] — Google Maps API key.
- [[geo-targeting]] — cross-cutting concept covering zones / polygons / distances across the whole platform (not just shipping).
- [[checkout-flow]] — customer-facing screen where the geocoded address comes from.

## Open Questions

None.
