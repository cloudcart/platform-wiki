---
type: concept
nav_path: "Concept → Shipping calculation → Carrier integrations"
aliases: ["Carrier shipping integrations", "Live carrier quote", "getQuotes API", "Econt quote", "Speedy quote", "BoxNow quote", "Cargus quote", "Live shipping quote", "Куриерска интеграция", "Жива оферта от куриер"]
tags: [shipping, carriers, integrations, omniship, multi-currency, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 2
---

> Part of [[shipping-calculation]]. See the hub for the other aspects (rate models, geo gating, the checkout cascade, COD surcharge, discounts + Cart Rules, persistence).

# Shipping — carrier integrations

## Definition

**Carrier integrations** are shipping methods with `type = integration` whose quote comes from a **live API call to the carrier's `getQuotes` endpoint** at checkout-time — Econt, Speedy, Cargus, Sameday, Fan Courier, DHL, DHL Express, DPD, and so on. [[apps-gls|GLS]] and [[apps-mpl|MPL]] give no live quote: their own rate tables are the price. The merchant cannot edit per-row prices the way they can on a custom method ([[shipping-calc-rate-models]]); the carrier owns the price and the platform passes it through unchanged.

The integration is installed + configured via the carrier's dedicated app screen ([[apps-econt]], [[apps-dpdbulgaria-speedy|Speedy]], [[apps-boxnow]], [[apps-cargus]], [[apps-sameday]], [[apps-dhl]], [[apps-dhlexpress]], etc.) — credentials, sender data, default-service options, pallet rules. Once installed AND configured, the carrier appears as a shipping method on [[settings-shipping]] alongside custom methods, where the merchant toggles it active / inactive, sets its `target` geo scope ([[shipping-calc-geo-gating]]), and its allowed-payment-method allow-list (shipping methods have no customer-group filter, [[shipping-provider-checkout-filters]]) — the price arithmetic is delegated to the carrier.

An **installed-but-misconfigured** carrier integration (missing or invalid credentials) does NOT show at checkout: the carrier rejects the quote and the method silently disappears, unless the courier applies a **fallback price** ([[shipping-calc-rate-card-fields]]).

## Scope

Covered: the live `getQuotes` call and what it sends; FX conversion to the carrier's currency; the country-default recommendation filter on the [[settings-shipping]] "Browse integrations" modal; the per-carrier behaviours and failure modes under "Where it applies" below.

Not covered here:

- The carrier's own app-configuration screens (credentials, sender data, pallet-rule editors) — see [[apps-econt]], [[apps-dpdbulgaria-speedy|Speedy]], [[apps-boxnow]], etc.
- The custom-method rate-row path — see [[shipping-calc-rate-models]].
- COD surcharge mechanics in detail — see [[shipping-calc-cod-surcharge]].
- The structural shipping provider abstraction every carrier registers under — see [[shipping-provider-mechanism]].
- Waybill generation (the per-order action after the order is placed) — see [[orders-shipping-waybill]].

## Contrasts

- **Carrier integrations vs. custom methods** — integrations ask the carrier's API live and pass through; custom methods use merchant-editable rate-row tables ([[shipping-calc-rate-models]]). Both appear side-by-side at checkout.
- **Carrier's quoted price vs. discount layer** — the carrier's quote is what it is. To make it cheaper, the merchant uses [[marketing-discounts-shipping]] (zeros it) or [[apps-cart-rules]] (any modification). See [[shipping-calc-discounts-rules]].
- **Service-option choice at checkout vs. fixed-method selection** — carriers like Econt and Speedy return MULTIPLE service options per quote ("Next-day to address 3.32 EUR", "Same-day 6.14 EUR", "To Econtomat 2.05 EUR") — the customer picks one inside the method's row at checkout. BoxNow returns only the locker option; the customer doesn't see a sub-choice.

## Where it applies

### The `getQuotes` call

When a carrier-integration method survives the [[shipping-calc-geo-gating|geo gate]], the platform calls the carrier's `getQuotes` API with:

- The **receiver address** — country / city / post-code / street, with carrier-specific address resolution (Speedy to its site IDs, Econt to its city/office catalogue).
- The **package dimensions + weight** — derived from products (sum of `weight × quantity`); for the carriers that pack into boxes (Speedy, DPD Bulgaria, DHL / DHL Express, MPL, Pigeon Express, Next Level), from the boxes selected in that carrier's settings ([[settings-boxes-packing]]).
- **Service options** the customer has selected — `address` / `office` / `locker` for Speedy and Econt.
- **COD amount**, if the customer's payment method is COD ([[shipping-calc-cod-surcharge]]).
- **Insurance amount**, when configured per-method or per-order.

The carrier responds with one or more service options, each with its own price. The customer's selected option is stored on the cart for the order ([[shipping-calc-persistence]]).

### Multi-currency FX conversion

The platform converts COD / insurance / subtotal into the carrier's currency before the call, at the latest synced exchange rate ([[multi-currency]]):

- **Speedy** uses the receiver country's currency, by default **EUR** (DPD Romania: **RON**).
- **Cargus** bills in **RON**.
- **Econt** is the exception: amounts go unconverted, in the store currency ([[econt-coverage-and-caches]]).

### Country-default carrier-recommendation filter

The [[settings-shipping]] "Browse integrations" modal filters its list by the store's [[settings-general]] operation country. Bulgarian stores see Econt, Speedy, BoxNow BG, etc.; Romanian stores see Cargus, Sameday, Fan Courier, DPD Romania, etc. The merchant cannot override this filter from the modal — to access integrations for other countries, change the country in Settings → Store settings.

### Per-carrier behaviours

**Speedy** (BG / RO)

- Three **delivery channels**: `address` (to door), `office` (to Speedy office), `locker` (to APT / parcel locker). The customer picks one inside the Speedy row.
- **Insurance amount** is always converted to **EUR** — DPD Bulgaria (Speedy)'s billing currency — regardless of the store currency.
- **10,000 BGN COD cap** — legacy, only for stores on the `BGN` currency; a store on `EUR` (the new norm) gets no platform cap. Carts above this with COD selected get silently dropped (see [[shipping-calc-cod-surcharge]]).

**Econt** (BG / RO)

- **Pallet shipping** is triggered by category / weight thresholds when [[apps-econt]] has Pallet Shipment enabled. Carts matching the pallet rules quote at pallet rates instead of parcel rates.
- **10,000 BGN COD cap** — legacy, only for stores on the `BGN` currency; a store on `EUR` (the new norm) gets no platform cap.
- **Office-delivery weight cap of 1,000 kg** — above this, only address delivery is offered.

**BoxNow** (BG / RO / GR / CY / HR)

- **Locker-only**; the customer picks the locker.
- **No live quote.** BoxNow is never asked for a price: the merchant's fixed table is the price, in the store currency ([[apps-boxnow]]).

**Cargus** (RO)

- Supports **home + office** delivery.
- Supports **COD**.
- **Automatic re-quote on payment-method switch** — every payment pick at checkout calls `getQuotes` again for the chosen courier and service, with the COD amount when cash on delivery is picked and as prepaid otherwise. This is not Cargus-specific: every courier integration does the same ([[shipping-calc-cod-surcharge]]).

### Failure modes

- **Invalid credentials or no priced service** — no live price, so the method is skipped (or priced from the fallback table where the courier applies one).
- **COD cap exceeded** — for BG carriers above 10,000 BGN, COD options are dropped; the customer must pay online.
- **Weight cap exceeded** — Econt's office-delivery 1,000 kg cap forces address-delivery only.
- **No matching table row** (BoxNow, and any courier on a fixed table) — no price, so the method is not offered.

## Related

- [[shipping-calculation]] — hub.
- [[shipping-calc-rate-models]] — the custom-method alternative.
- [[shipping-calc-geo-gating]] — the gate that runs BEFORE `getQuotes`.
- [[shipping-calc-cod-surcharge]] — the COD-cap and re-quote rules in detail.
- [[shipping-calc-persistence]] — how the chosen carrier quote is saved on the cart and order.
- [[multi-currency]] — FX-rate sourcing for the carrier's billing currency.
- [[settings-shipping]] — "Browse integrations" modal.
- [[settings-boxes]] — package dimensions feeding volumetric quotes.
- [[apps-econt]] / [[apps-dpdbulgaria-speedy|Speedy]] / [[apps-boxnow]] / [[apps-cargus]] / [[apps-sameday]] / [[apps-dhl]] / [[apps-dhlexpress]] — per-carrier configuration screens.
- [[orders-shipping-waybill]] — downstream waybill issuance for the carrier the customer picked.

## Open Questions

- **Per-product shipping surcharge.** There is no first-party "this product adds €5 to the shipping line" feature on carrier integrations. [[apps-cart-rules|Cart Rules]] cannot add a charge (their actions are amount off, percent off and free shipping), so a per-product surcharge is built into the product's price.
