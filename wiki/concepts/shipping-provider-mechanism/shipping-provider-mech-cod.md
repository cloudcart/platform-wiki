---
type: concept
nav_path: "Concept → Shipping provider mechanism → Cash on delivery"
aliases: ["Cash on delivery", "COD", "COD surcharge", "10000 BGN cap", "COD-paid sync", "Auto mark paid", "Карта при доставка", "Наложен платеж", "Изплащане при доставка", "Лимит наложен платеж", "Activate cash on delivery", "cd toggle", "courier missing at checkout", "courier disappeared from checkout", "COD-only store", "shipping method hidden when only COD", "cod_manual", "COD amount on waybill", "COD amount editable", "COD amount wrong on label", "сума наложен платеж", "COD amount does not match order total"]
tags: [shipping, couriers, providers, payments, cod, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 2
---

> Part of [[shipping-provider-mechanism]]. See the hub for the other aspects (configuration, pricing models, pickup points, waybill, geo routing, status tracking).

# Shipping provider mechanism — Cash on delivery (COD)

## Definition

**Cash on delivery (COD)** is the payment mode where the customer pays the carrier at the moment of delivery (in cash, or via a card terminal the courier carries), and the carrier remits the collected amount back to the merchant. The carrier collects on the merchant's *behalf* — this requires a separate contractual setup between the merchant and the carrier's bank, and a configured COD-account number per carrier in CloudCart.

Three things distinguish a COD order from a normal online-paid order on CloudCart:

- A **COD surcharge** is added to the shipping price (the carrier's cost of collecting + remitting cash).
- A **currency-specific COD cap** (10,000 BGN, applied **only** to stores still on the legacy `BGN` currency) may hide the COD option at checkout for high-value carts — a store on **EUR** (the new Bulgarian norm) gets **no** platform cap.
- An **automatic paid-sync** flips the order's payment to `completed` once the carrier reports the cash collected — the merchant doesn't have to mark it paid manually.

This page documents the carrier-integration variant of COD. Standalone COD without a carrier integration ([[payment-providers-cod]]) is a different mechanism — the merchant collects the cash themselves.

## Scope

Covered:

- COD surcharge models (integration vs. custom-method).
- The 10,000 BGN cap and how it's currency-aware.
- The auto paid-sync flow.
- COD account configuration + carrier-side validation.
- Pre-conditions for COD to work end-to-end.

Not covered:

- Standalone COD without carrier integration — see [[payment-providers-cod]].
- The full payment provider mechanism — see [[payment-provider-mechanism]].
- The mark-paid UI on the order — see [[orders-sync-cod]].

## Contrasts

- **COD via carrier integration vs. standalone COD**: with a carrier integration, the carrier collects the cash + remits to the merchant + reports the collection back to CloudCart (automatic paid-sync). Standalone COD ([[payment-providers-cod]]) means the merchant collects the cash themselves (e.g., personal handoff, own delivery driver) and marks the order paid manually.
- **Integration COD surcharge vs. custom-method COD fee**: integration methods bake the COD margin into the carrier-quoted rate (Speedy / Econt return a higher number when COD is selected). Custom methods let the merchant set a flat COD fee that's added on top of the rate-row price.

## Where it applies

### COD surcharge model

The carrier adds a COD-handling fee to the shipping price (the cost of collecting and remitting cash). The shape varies by pricing model:

- **For carrier-integration methods** (live API quote), the surcharge is *included* in the carrier's quoted shipping price. Speedy, Econt, etc. bake their COD margin into the rate they return — the customer sees a single shipping number that already includes COD overhead.
- **For custom methods** (merchant-defined rate rows), the merchant sets a *flat COD fee* that the platform adds on top of the rate-row price when the customer picks COD as the payment method.

### Automatic paid-sync — the [[orders-sync-cod]] flow

When the carrier collects the cash from the customer at delivery, the carrier's API reports the COD-collected event back to CloudCart. The platform automatically marks the order's payment as `completed` via the [[orders-sync-cod]] flow. The merchant doesn't have to mark it paid manually unless the carrier's sync is misconfigured (or the carrier doesn't support COD sync — some don't).

This is the "Automatically set order status to paid when we get information from shipping provider with Cash on delivery" toggle in the carrier's app settings. When OFF, the merchant must mark the order paid manually after confirming the remittance with the carrier.

### Pre-conditions for end-to-end COD

For COD to work end-to-end, the merchant must:

1. **Have the carrier's COD agreement** — a contractual setup with the carrier's bank that authorises the carrier to collect cash on the merchant's behalf and remit it via bank transfer.
2. **Configure the COD agreement number in the carrier's settings** where it has one (Econt's agreement number, sent as `cod_account`). DPD Bulgaria (Speedy) has no such field ([[apps-dpdbulgaria-speedy-settings]]).
3. **Enable the COD-sync toggle** in the carrier's app settings (the "automatically set order status to paid…" option).
4. **Test with a real order** — the carrier's COD account is validated against the merchant's registered carrier-side clients before each quote — outdated configs are silently dropped to prevent failed transactions.

## Aspect pages

- [[shipping-provider-mech-cod-availability]] — whether COD shows at checkout: the currency-aware 10,000 BGN cap and per-courier `cd_max`, the `cd` toggle, the COD-only-store filter, carrier-side COD-account validation and the "COD missing at checkout" checklist.
- [[shipping-provider-mech-cod-amount]] — how the collected COD amount on the waybill is computed (payer side, free shipping, flat-rate couriers, returns) and the sticky `cod_manual` amount.

## Related

- [[shipping-provider-mechanism]] — hub.
- [[shipping-provider-cod]] — sister entity-side documentation of the COD attributes per provider row.
- [[orders-sync-cod]] — the COD-sync sub-flow that marks the order paid.
- [[shipping-provider-mech-waybill]] — waybill API call carrying the COD amount + currency.
- [[order-pipeline-recalculation]] — frozen-vs-live model; why a `cod_manual` amount can differ from the current order total.
- [[shipping-provider-mech-pricing-models]] — how the surcharge attaches to the priced line.
- [[payment-providers-cod]] — standalone COD payment provider (no carrier collection).
- [[payment-provider-mechanism]] — sister concept for payment integrations.
- [[multi-currency]] — currency rules that make the 10,000 BGN cap currency-aware.
- [[apps-econt]] / [[apps-dpdbulgaria-speedy|Speedy]] / [[apps-dpdbulgaria-speedy]] — top Bulgarian carriers with COD support.

## Open Questions

Both open items (the resolved per-order cap question and the per-carrier COD-account validation item) moved with their sections to [[shipping-provider-mech-cod-availability]].
