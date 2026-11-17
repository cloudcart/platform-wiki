---
type: feature
nav_path: "Apps → DPD Bulgaria (Speedy)"
route_name: apps.dpdbulgaria.overview
route_path: /admin/shipping/dpdbulgaria, /admin/shipping/dpdbulgaria/settings, /admin/shipping/dpdbulgaria/payments, /admin/shipping/dpdbulgaria/shipments, /admin/shipping/dpdbulgaria/shipments-return, /admin/shipping/speedy, /admin/shipping/speedy/settings, /admin/shipping/speedy/payments, /admin/shipping/speedy/shipments, /admin/shipping/speedy/shipments-return
aliases: ["DPD Bulgaria", "DPD BG", "DPD Bulgaria courier", "Speedy", "Спиди", "Speedy v2", "Спиди v2", "Speedy AD", "Speedy shipping", "Speedy APT", "Speedy office"]
tags: [apps, shipping, courier, bulgaria, omniship]
plan_gates: []
created: 2026-05-22
updated: 2026-11-17
source_count: 7
---
# DPD Bulgaria (Speedy)

## Purpose

**DPD Bulgaria** integration, DPD's Bulgarian company (Geopost group): BG delivery and shipments abroad, an alternative to [[apps-econt]]. Standard OmniShip pattern: real-time quotes → bill-of-lading → tracking (see [[orders-shipping-waybill]]).

> **This is "Speedy v2".** The platform's own notice calls this app **Speedy v2**, with the same login as the old Speedy app. The old **Speedy** app (v1) is discontinued: at checkout it shows nothing, switches itself off and raises an alert to migrate here. Details: [[apps-dpdbulgaria-speedy-credentials]].

## Where to find it

Sidebar → Apps → install → **DPD Bulgaria**, or the direct routes. Standard OmniShip sub-pages: Overview, Settings, Payments, Shipments, Shipments return. Requires an active DPD contract; without one the courier cannot be used.

## What the merchant can do here

Three delivery channels are supported: `address`, `office`, `locker` (door / DPD office / APS locker) — the most flexible of the BG couriers, matching Econt. Each channel has its own enable toggle; the storefront only offers channels the merchant has enabled.

There is no fixed country list: a destination is offered when DPD returns a price for one of the selected **Services**, within the **Ships to** zone. Address matching abroad: [[apps-dpdbulgaria-speedy-parcels]].

DPD Bulgaria also supports per-order pickup-point changes after placement — the merchant or customer can update which DPD office the package departs from.

### What the merchant CANNOT do here
- Get waybills quoted in BGN — DPD always quotes in EUR (see Business rules).

## Settings & fields

Credentials: **Username** + **Password** (a `client_id` is also stored internally). A **Renew client information** button re-reads DPD's contract, sender addresses and services. Connecting, rejected logins and changing accounts: [[apps-dpdbulgaria-speedy-credentials]].

> **These are NOT the merchant's DPD website login.** The Username + Password entered here are dedicated **API / integration credentials** issued by DPD Bulgaria for connecting external platforms — they are different from the login the merchant uses for DPD's own website / client portal. Entering the website login here will not connect. A merchant who doesn't have the integration credentials should **call DPD Bulgaria and request the API credentials** for the CloudCart integration. (verify — a DPD rule, not the platform's.)

### Sender data
Pickup radio (required): **Client's address**, **Office**, or **Automat (APS locker)**. When pickup = APS, a yellow warning appears: *"Sending from a DPD Bulgaria locker (APS) requires prior authorization with DPD Bulgaria. Without valid identification, the service will not be available, regardless of the module settings."* Keys: `client_name`, `address_id`, `office_id`, `client_phone`. The **DPD location** select shows only when pickup = office (`office_id`, required); the **Automat** select (`apt_id`) shows only when pickup = apt.

### Services & per-channel rate cards

**Services** is a multi-tag select against DPD's services list. Three channel rate cards (to address / to office / to locker), each with the same six **Delivery price calculation** types; the fallback-price switch is shown but never applied. Full table and card fields: [[apps-dpdbulgaria-speedy-settings]].

### Additional settings

Parcel & waybill box (payer, COD, fiscal receipt, money transfer, declared value, return documents, paid-sync), General box (default weight and sizes, package type, content description, product sizes, delivery boxes, print paper size) and a last-mile box (options before payment, return service, return voucher, tracking): [[apps-dpdbulgaria-speedy-settings]].

## Business rules

### EUR base currency
DPD quotes in **EUR**, unusual among BG couriers (Econt quotes in BGN). The platform converts the order's BGN amounts to EUR on **each** API call — at quote time and at waybill creation — so no rate is locked at order placement. The conversion currency follows the recipient country: EUR for BG, RON for RO. Because BGN is pegged to EUR, any rounding difference between displayed price and courier invoice is effectively zero for BG. The declared (insurance) amount is likewise converted to the destination currency before being sent.

### COD support
Default is receiver-pays (customer pays courier, like Cargus), door delivery on, real-time calculator pricing. COD applies when the merchant's `cd` toggle is on AND the order is within the COD cap (10000 BGN for BGN stores, or a lower custom cap); above the cap the COD option is hidden and payment must be online. When a customer changes payment method on an existing order, shipping cost recalculates — DPD's COD fee comes off when payment moves online.

### Waybill price and COD
Syncing the order to the courier's price, the history entry, the cash-on-delivery and fiscal-receipt options and the delivery options of the waybill form: [[apps-dpdbulgaria-speedy-waybill-price]].

### Other behaviours
There is no test or DEBUG mode: every waybill is a real shipment. The waybill PDF comes directly from DPD's API, fetched when the merchant prints. Bulk-print on the Shipments tab honours `speedy_print_size`; when set to All, a Print Format Select modal (A4 / A6) opens.

## Aspect pages

- [[apps-dpdbulgaria-speedy-settings]] — Services, the per-channel rate cards with their six price-calculation types, and the three Additional settings boxes.

## Related

- [[shipping-calc-rate-models]] — rate-table semantics: when a method uses a from/to rate table (по тегло / по цена), an **empty upper bound (`до` / `to`) means no upper limit — the bracket runs to infinity** (both bounds inclusive). A blank top row is intended, not invalid, and never hides the method at checkout.
- [[apps-dpdbulgaria-speedy-waybill-price]] — waybill price, COD and waybill options.
- [[apps-dpdbulgaria-speedy-credentials]] — Speedy v1 / v2, credentials, account changes.
- [[apps-dpdbulgaria-speedy-parcels]] — parcels, boxes and foreign addresses.
- [[apps]] — App Store.
- [[apps-dpdromania]] — sister DPD operating company in Romania (different code base, different credentials).
- [[apps-gls]] — pan-European alternative.
- [[apps-econt]] — Bulgarian alternative courier.
- [[shipping]] — shipping landing.
- [[orders-shipping-waybill]] — waybill flow.
- [[orders-sync-cod]] — COD sync.

## Open questions
