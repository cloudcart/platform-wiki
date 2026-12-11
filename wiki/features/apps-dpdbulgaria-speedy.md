---
type: feature
nav_path: "Apps → DPD Bulgaria (Speedy)"
route_name: apps.dpdbulgaria.overview
route_path: /admin/shipping/dpdbulgaria, /admin/shipping/dpdbulgaria/settings, /admin/shipping/dpdbulgaria/payments, /admin/shipping/dpdbulgaria/shipments, /admin/shipping/dpdbulgaria/shipments-return, /admin/shipping/speedy, /admin/shipping/speedy/settings, /admin/shipping/speedy/payments, /admin/shipping/speedy/shipments, /admin/shipping/speedy/shipments-return
aliases: ["DPD Bulgaria", "DPD BG", "DPD Bulgaria courier", "Speedy", "Спиди", "Speedy v2", "Спиди v2", "Speedy AD", "Speedy shipping", "Speedy APT", "Speedy office", "DPD private person sender", "Фирма изпращач", "Не се очаква име на контакт"]
tags: [apps, shipping, courier, bulgaria, omniship]
plan_gates: []
created: 2026-05-22
updated: 2026-12-11
source_count: 9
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

On an existing order the merchant can move the delivery to an address, another DPD office or a locker from the waybill form; the shipping is priced again. The office the store sends from is the store-wide **Sender data** below. Details: [[apps-dpdbulgaria-speedy-delivery-address]].

### What the merchant CANNOT do here
- Have DPD quote in the store's own currency when it differs from the destination's (see Business rules).
- See the parcel's courier status on the Shipments tab: it is on the tracking page ([[apps-dpdbulgaria-speedy-shipments-tracking]]).

## Settings & fields

Credentials: **Username** + **Password** (a `client_id` is also stored internally). A **Renew client information** button re-reads DPD's contract, sender addresses and services. Connecting, rejected logins and changing accounts: [[apps-dpdbulgaria-speedy-credentials]].

> The Username + Password are the integration credentials DPD Bulgaria issues for external platforms; whether they differ from the login to DPD's own website is DPD's rule ([[apps-dpdbulgaria-speedy-credentials]]).

### Sender data
Pickup radio (required): **Client's address**, **Office**, or **Automat (APS locker)**. When pickup = APS, a yellow warning appears: *"Sending from a DPD Bulgaria locker (APS) requires prior authorization with DPD Bulgaria. Without valid identification, the service will not be available, regardless of the module settings."* Fields: **Client** (`address_id`, the contract client the store sends as), **Full name** (`client_name`), **Phone number** (`client_phone`). **Full name** is required unless the chosen **Client** is a private person on the DPD contract: DPD refuses a contact name for a private-person sender, so the field is optional then and the waybill goes without a contact name. With pickup = **Client's address**, the waybill's sender address is the chosen client's own. When no **Client** is chosen, or the chosen one is no longer on the contract, the contract's first client is used. Quotes are asked from that client (and from the chosen office when pickup = office), so the sender choice can change DPD's price. The **DPD location** select shows only when pickup = office (`office_id`, required); the **Automat** select (`apt_id`) shows only when pickup = apt.

### Services & per-channel rate cards

**Services** is a multi-tag select against DPD's services list. Three channel rate cards (to address / to office / to locker), each with the same six **Delivery price calculation** types; the fallback-price switch is shown but never applied. Full table and card fields: [[apps-dpdbulgaria-speedy-settings]].

### Additional settings

Parcel & waybill box (payer, COD, fiscal receipt, money transfer, declared value, return documents, paid-sync), General box (default weight and sizes, package type, content description, product sizes, delivery boxes, print paper size) and a last-mile box (options before payment, return service, return voucher, tracking): [[apps-dpdbulgaria-speedy-settings]].

## Business rules

### Currency of the DPD calls
DPD is asked in **EUR**, or in the recipient country's own currency when DPD's country list gives one: EUR for Bulgaria and the euro countries, RON for Romania, and so on for other destinations. When the store currency differs, the platform converts the cash-on-delivery and declared (insurance) amounts on **each** call, at the quote and at waybill creation, so no rate is locked at order placement. An order whose own currency is BGN is not shipped through DPD at all: like every courier, the waybill is refused until the order is converted to EUR ([[waybill-generic-modal]]).

### COD support
Default is receiver-pays (customer pays courier, like Cargus), door delivery on, real-time calculator pricing. COD applies when the merchant's `cd` toggle is on AND the order subtotal is within the COD cap; above it the COD option is hidden. The platform's cap is 10,000 only for a store whose currency is still BGN; a store in EUR has no platform cap. The settings screen has no field for a lower cap of the merchant's own; a lower cap saved earlier on the former settings form still applies. DPD's quote is asked with the cash-on-delivery amount, so DPD's own COD charge is inside its price. A Fee row scoped to cash on delivery ([[settings-taxes-fees]]) is a separate line on the order total and is added on top of it. When a customer changes payment method on an existing order, shipping cost recalculates — DPD's COD fee comes off when payment moves online.

### Waybill price and COD
Syncing the order to the courier's price, the history entry, the cash-on-delivery and fiscal-receipt options and the delivery options of the waybill form: [[apps-dpdbulgaria-speedy-waybill-price]].

### Recipient, office and locker
What the checkout quote and the waybill send for an address, an office or a locker, the company recipient and DPD's name checks, and the messages when DPD cannot serve an address: [[apps-dpdbulgaria-speedy-delivery-address]].

### Other behaviours
There is no test or DEBUG mode: every waybill is a real shipment. The waybill PDF comes directly from DPD's API, fetched when the merchant prints. The Shipments tabs, label printing, the tracking link and the refresh of DPD's office list: [[apps-dpdbulgaria-speedy-shipments-tracking]].

## Aspect pages

- [[apps-dpdbulgaria-speedy-settings]] — Services, the per-channel rate cards with their six price-calculation types, and the three Additional settings boxes.
- [[apps-dpdbulgaria-speedy-delivery-address]] — address, office and locker sent to DPD; changing the delivery point; address errors.
- [[apps-dpdbulgaria-speedy-shipments-tracking]] — Shipments tabs, label printing, the tracking link, DPD's office list.

## Related

- [[shipping-calc-rate-models]] — rate-table semantics; an empty upper bound (`до` / `to`) means no upper limit.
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
