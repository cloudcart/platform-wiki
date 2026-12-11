---
type: feature
nav_path: "Customers → Customer details → Billing addresses → VIES validation"
route_name: customers-billing-addresses
route_path: /admin/customers/details/:id/billing-addresses
aliases: ["VIES VAT check", "EU VAT validation", "Company VAT validation", "VIES 7-day cache", "Invalid Company VAT or TAX ID"]
tags: [customers, addresses, billing, vat, vies, validation]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[customers-details-billing-addresses]]. See the hub for related aspects (list, modal, company fields, defaults, save hooks, storage, API).

# Customer billing address — VIES VAT validation

## Purpose

The EU VIES (VAT Information Exchange System) check the platform runs against the `company_vat` field on a billing address. It validates that the supplied VAT number is registered with the customer's EU member state. The check runs whenever a billing address with a company VAT number is saved — in the admin panel, in the storefront account and in the checkout's address step — and every EU country, Bulgaria included, is checked through VIES.

## Where to find it

The check runs transparently — there is no merchant-facing screen for it. Outcomes surface as:

- A field-level error on the VAT field when the save is refused: *"Invalid Company VAT or TAX ID"* (Bulgarian: *"Невалиден ИН по ЗДДС"*).
- A successful save with the validated VAT data persisted to the address row (when the check passes).
- A successful save with `vies.valid = false` persisted to the row (when the platform stores anyway — see Business rules below).

The merchant configures the master switch under [[settings-cart]] → `checkout_validate_company_vat` (default ON).

## What the merchant can do here

- Turn VIES enforcement ON / OFF globally via the `checkout_validate_company_vat` setting on [[settings-cart]].
- Save a billing address — the platform decides at save-time whether to call VIES based on the conditions below.
- Re-save the same address within 7 days — the cached VIES result is reused.
- Force a VIES refresh — change the VAT number (the validator treats VAT as "dirty") OR wait 7 days and re-save.

### What the merchant CANNOT do here

- Manually trigger a VIES refresh from the UI — there is no "Re-check VIES" button.
- See the raw VIES response object from the admin UI — it lives in the `vies` JSON column on the address row.
- Override / bypass VIES for one specific customer — the setting is store-wide.

## Settings & fields

| Setting / column | Where | Default | What it does |
|------------------|-------|---------|--------------|
| `checkout_validate_company_vat` | [[settings-cart]] | ON | Master switch; OFF skips VIES entirely. |
| `company_vat` (input) | Billing address panel | empty | The VAT number to validate. |
| `vies` (storage) | Address row, JSON column | `null` | Stores the VIES result object `{countryCode, vatNumber, requestDate, valid, name, address, checkDate}`. |

## Business rules

### When the check applies (ALL must hold)

The check applies when:

1. `checkout_validate_company_vat` on [[settings-cart]] is ON.
2. `company_vat` has a non-empty value.
3. The address country is in the EU list. Great Britain, Switzerland and other non-EU countries are not checked at all.

If any one of these fails, there is no check. Within the EU, the VAT number must also start with the address country's code (Greece: `EL`); a number with another prefix is not sent to VIES and counts as not confirmed.

### Outcomes

| VIES result | Address forms (admin panel, storefront account, checkout) | Stored `vies.valid` |
|---|---|---|
| Confirmed valid | Saved | `true`, with the registered name and address |
| Not valid, or wrong prefix | **Refused** with the VAT error | — |
| VIES unreachable | **Refused** with the same error: a number VIES cannot confirm counts as not confirmed | — |

So with the switch ON, a buyer cannot complete the checkout's address step with an EU company VAT number that VIES does not confirm at that moment; turning `checkout_validate_company_vat` OFF removes the check everywhere. The admin panel and the classic checkout apply the check on every save; the [[checkout-v2|new checkout]] applies it when the number or the country changed since the address was last saved.

Writes through JSON-API v2 do not run the form check: the address is stored and the platform's own lookup records `vies.valid = false` when VIES does not confirm it.

### 7-day cache + re-collect rules

The stored `vies` object includes a `checkDate`. On every read the platform validates the stored object against a 7-day TTL — if older than 7 days, it gets re-collected and re-stored on the next save.

Re-saving within 7 days hits the saving hook's checks: if the VAT is **not dirty** AND the existing data is still valid AND `valid: true`, the round-trip is skipped (the platform reuses the cached object).

If `company_vat` is dirty (changed since last save), OR the previous result was `valid: false`, VIES is re-called on save regardless of cache age.

### VAT prefix is country-bound

Before VIES is called, the validator confirms the VAT number's first 2 characters match the address country code. A French address with a `DE`-prefixed VAT is rejected before VIES is even called. Greece is the lone exception — its VAT prefix is `EL`, not `GR`.

## Programmatic access

API writes go through the JSON-API v2 path described in [[customer-billing-address-api]]. The same conditions and the 7-day cache apply to the stored result; the refusal on save applies only to the address forms (see Outcomes).

## Related

- [[customers-details-billing-addresses]] — hub.
- [[customer-billing-address-company-fields]] — the `company_vat` field and the `company_name ↔ company_vat` coupling that gates this check.
- [[customer-billing-address-save-validation]] — the broader save-time validation pipeline VIES runs inside.
- [[customer-billing-address-storage]] — the `vies` JSON column where the result is persisted.
- [[customer-billing-address-api]] — JSON-API v2 endpoints and the two-endpoint behaviour gap.
- [[settings-cart]] — `checkout_validate_company_vat` master switch.
- [[settings-taxes]] — downstream tax computation that depends on the address geo-zone (not on VIES validity).

## Open questions

- Confirm whether an error is logged anywhere the merchant can see (or only in backend logs) (verify).
- Confirm whether the 7-day TTL is calendar days or wall-clock seconds (verify).
