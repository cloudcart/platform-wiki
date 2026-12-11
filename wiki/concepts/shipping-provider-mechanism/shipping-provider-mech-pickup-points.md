---
type: concept
nav_path: "Concept → Shipping provider mechanism → Pickup points"
aliases: ["Pickup point selection", "Office picker", "Locker picker", "To office vs to locker", "Econtomat", "BoxNow locker", "Speedy APT", "Карта на офиси", "Избор на офис", "Избор на локер"]
tags: [shipping, couriers, providers, checkout, pickup-points, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[shipping-provider-mechanism]]. See the hub for the other aspects (configuration, pricing models, waybill, COD, geo routing, status tracking).

# Shipping provider mechanism — Pickup points

## Definition

**Pickup-point selection** is the checkout-time step where a customer who chose a "to office" or "to locker" delivery channel picks a *specific* carrier-owned location to collect from. The storefront reads the carrier's offices and lockers from the platform's synced copy of the carrier's list, renders the nearby locations on a map / list, and stores the chosen pickup point on the cart so the waybill (issued later via [[shipping-provider-mech-waybill]]) knows the exact destination.

This is the moment the customer commits to "Econt office #42 in Sofia Mladost", "BoxNow locker on Vitosha Blvd", or "Speedy APT 27 in Plovdiv". For "to address" channels the picker is skipped entirely — the customer's saved delivery address is used directly.

## Scope

Covered:

- When the picker appears and when it's skipped.
- The carrier's offices list, synced into the platform once a day, GLS's every 30 minutes (sync, search cache and stale pickup points on [[shipping-provider-mech-pickup-points-stale]]).
- Per-carrier network coverage (Econt, Speedy, BoxNow, Cargus).
- How the chosen pickup point is stored on the cart and surfaces in the waybill.

Not covered:

- The pricing of each delivery channel — see [[shipping-provider-mech-pricing-models]].
- The waybill API call that ships *to* the chosen pickup point — see [[shipping-provider-mech-waybill]].
- Local-store pickup ([[apps-stores]]) — that's the merchant's own store, not a carrier-owned location.

## Contrasts

- **To address vs. to office / branch vs. to locker**: most Bulgarian / Romanian carriers expose three delivery channels. To address = home delivery (the courier brings the package to the customer's door — no picker). To office / branch = the customer picks up at a specific carrier office staffed during business hours (picker shows office list with working hours). To locker = the customer picks up at a 24/7 self-service locker — Econtomat, BoxNow locker, Speedy APT (picker shows locker list with addresses + size hints). Each channel may have a different price; the customer picks one at checkout. BoxNow is locker-only (no "to address" option).
- **Office vs. locker**: offices are staffed during business hours and accept any package size the carrier supports. Lockers are self-service 24/7 but have hard size + weight limits per compartment — see [[shipping-provider-mech-locker-fit]].
- **Pickup point on the carrier vs. Local Pickup**: pickup-point selection on a carrier (Econt office, BoxNow locker) is part of the carrier's network — the customer chooses which carrier-owned location to receive at. Local Pickup ([[apps-stores]]) is the merchant's own physical store — the customer picks one of the merchant's locations from the catalogue and there's no carrier involved.

## Where it applies

### The picker at checkout

When the customer picks a delivery channel that requires a specific pickup point (to office or to locker), the storefront's office / locker picker searches the platform's copy of the carrier's list. The picker shows nearby carrier-owned locations with addresses, working hours (for offices), and any locker-specific notes (e.g., maximum parcel size). The customer picks one; the chosen pickup point is stored on the cart and travels with the order through to [[orders-shipping-waybill]].

For the "to address" channel the picker is skipped — the customer's saved delivery address (or the address they typed) is used directly.

### Per-carrier network coverage

Each carrier offers different pickup network coverage:

- **Econt**: Econt offices + Econtomat lockers in Bulgaria, Greece and Romania.
- **Speedy**: thousands of Speedy offices + Speedy APT lockers across Bulgaria + Romania.
- **BoxNow**: locker-only network across Bulgaria, Romania, Greece, Cyprus, Croatia.
- **Cargus**: home delivery + office network across Romania.
- **GLS**: GLS ParcelShops + GLS parcel lockers in the GLS account's country — Hungary, Croatia, Czechia, Romania, Slovenia or Slovakia ([[apps-gls-pickup-points]]).
- **MPL (Magyar Posta)**: post offices, PostaPont counters and parcel lockers across Hungary ([[apps-mpl]]).
- **DPD / DHL**: home delivery + limited pickup point networks in some markets (verify per carrier).

The merchant doesn't manage these networks — they belong to the carrier. The carrier updates its own office / locker registry; CloudCart syncs it from the carrier once a day (GLS every 30 minutes, because locker availability changes during the day). The sync takes the points as the carrier lists them: for Econt, every office and Econtomat Econt returns for those three countries is kept, with no filter of the platform's own, and an office Econt drops from its list leaves the picker at the next sync. Which offices take parcels is Econt's own list.

### Locker / office size + weight limits

Checkout offers a point only when the cart fits it: its weight, each item's size and, for a locker, the whole cart in one compartment. A product flagged **Not for parcel lockers** takes locker delivery away from the cart altogether. Rules, the compartment table per network and how "Submit product sizes" (`item_sizes`) relates: [[shipping-provider-mech-locker-fit]].

### How the chosen pickup point flows downstream

Once chosen at checkout:

- Stored on the cart as the office / locker identifier (carrier-specific code).
- Surfaces on [[orders-details]] in the shipping section, alongside the carrier and delivery channel.
- Passed to the carrier's `createBillOfLading` / `createAWB` / equivalent API when [[orders-shipping-waybill]] runs — the carrier uses it to route the package internally.
- Visible to the customer in the order-confirmation email + their account's order page.

## Aspect pages

- [[shipping-provider-mech-pickup-points-stale]] — the daily sync of the offices / lockers list and its search cache, and how a pickup point saved on the customer's address is restored and, when stale, blocks checkout with the generic red error.

## Related

- [[checkout-step-shipping-pickup]] — storefront UI of the office/locker picker; Google-Maps-vs-no-Maps fallback; the typeahead search that always works.

- [[shipping-provider-mechanism]] — hub.
- [[shipping-provider-mech-waybill]] — the per-order action that uses the chosen pickup point.
- [[shipping-provider-mech-pricing-models]] — per-channel pricing differences.
- [[shipping-provider-delivery-channels-waybill]] — sister entity-side documentation of the delivery channels and how they map to waybill API calls.
- [[shipping-provider-checkout-filters]] — what gates whether a channel is even offered at checkout.
- [[shipping-calc-cascade]] — the "no shipping method available" diagnostic cascade; a stale restored pickup point (see [[shipping-provider-mech-pickup-points-stale]]) is the customer-side cause of that same red error.
- [[shipping-provider-mech-locker-fit]] — whether a cart fits a locker or office, compartment sizes, **Not for parcel lockers**.
- [[settings-boxes]] — the Delivery boxes screen where packaging dimensions + weights are defined.
- [[checkout-flow]] — the cart-to-order transition where the picker appears.
- [[orders-details]] — per-order edit hub; shows the chosen pickup point.
- [[orders-shipping-waybill]] — per-order waybill action.
- [[apps-stores]] — merchant-owned Local Pickup (distinct from carrier offices).
- [[apps-econt]] / [[apps-dpdbulgaria-speedy|Speedy]] / [[apps-boxnow]] / [[apps-cargus]] — top carriers with per-carrier pickup networks.

## Open Questions

None.
