---
type: concept
nav_path: "Concept → Tax computation → OSS semantics"
aliases: ["OSS", "One-Stop-Shop", "oss_registration", "OSS flag", "B2B reverse charge", "VIES validation", "Reverse charge", "Without VAT reasons", "Cross-border B2C VAT"]
tags: [taxes, vat, finance, oss, eu, b2b, reverse-charge, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 1
---

> Part of [[tax-computation]]. See the hub for the other aspects (rate selection, pricing models, overrides, address resolution, order snapshot, fees-vs-VAT).

# Tax — OSS semantics + B2B reverse charge

## Definition

The **`oss_registration`** flag on a [[settings-taxes]] VAT rule decides whether buyers who would otherwise be exempt (VIES-validated businesses in another EU country, and buyers outside the EU) are still charged the rule's VAT. The flag does **NOT** auto-swap to the destination country's VAT rate — the merchant must define per-country VAT rules manually. Also covered: the per-country setup, VAT-number validation and the *"without VAT reasons"* wording.

## Scope

Covered: what `oss_registration = 1` **actually** does (exempt buyers are charged VAT); what it does NOT do (no auto destination-country rate lookup, no €10,000 threshold tracking); the per-country setup a Bulgarian OSS-registered merchant must build by hand; B2B reverse-charge mechanics via VIES (which countries are checked); the `without_vat_reasons` invoice wording for EU vs non-EU zero-rated sales.

Not covered here: the rate-selection engine, which rule wins — see [[tax-rate-selection]]; the address-resolution + snapshot rule driving WHICH country the buyer matched as — see [[tax-address-resolution]]; the frozen-on-order rule — see [[tax-order-snapshot]].

## What `oss_registration = 1` actually does

The OSS flag is a **B2B reverse-charge suppressor**, not a destination-country rate auto-lookup. Older wiki phrasing wrongly claimed it swaps to the destination country's VAT rate for cross-border B2C EU sales — it does not.

- The matched tax rule is **still the rule whose `geo_zone_id` contains the customer's address country**. The platform does NOT scan for a different rule when OSS is on; it picks the same rule it would pick without OSS (see [[tax-rate-selection]]).
- With OSS **off**, a B2B EU buyer in another EU country with a VIES-validated VAT number gets reverse charge (no VAT), and so does a buyer outside the EU. With OSS **on**, those buyers **are charged** the matched rule's VAT. B2C buyers in the EU are charged the matched rule's VAT either way.

The platform also does NOT auto-track the **€10,000** annual cross-border B2C threshold. The merchant must monitor their own sales and register with their tax authority manually.

## What the merchant must set up by hand

**To actually charge German VAT for German customers**, the merchant must explicitly create a German VAT rule with its own zone (a geo zone containing only `DE`) at the 19% rate. Without a per-country rule, the home-country rule matches (or none does) — there is no automatic German-VAT lookup.

### Practical setup for a Bulgarian merchant registered for OSS

1. Bulgarian VAT rule (20%, zone = `BG`).
2. German VAT rule (19%, zone = `DE`).
3. French VAT rule (20%, zone = `FR`).
4. Repeat for every EU destination country the merchant wants to charge correctly.
5. Keep a rest-of-world VAT rule. A customer outside every defined zone gets no VAT: "Prices include taxes" is a setting of the VAT rule, so with no rule nothing is taken out of the prices either. Prices count as entered, net equals total, and the invoice has no VAT row.

The per-country rules are what make consumers in each country pay that country's rate. The OSS switch is left **off** on them to keep reverse charge for VIES-validated businesses in those countries; switched on, those businesses are charged the country's VAT too.

**Maintenance burden:** as EU rates change, the merchant must update each per-country rule individually. CloudCart does not auto-sync EU VAT rates from any external authority.

## B2B reverse charge — VIES-validated VAT numbers

When the customer is in an EU country other than the merchant's, AND has a valid VIES-validated VAT number, AND the matched rule has `oss_registration = 0`:

- The order qualifies for **reverse charge** — the merchant charges zero VAT.
- The invoice prints the `without_vat_reasons` text (EU intra-community supply wording, e.g. *"Intra-community supply per Art. 138 Directive 2006/112/EC"* or the merchant's customised wording).
- The buyer declares and pays VAT in their own country.

No separate zero-rate rule is needed: the matched rule's VAT is simply left out of the order. The VAT number must pass the VIES check and start with the country's prefix (EL for Greece). Example: a customer enters a German VAT number at checkout, VIES validates it, and the order shows zero VAT with the reverse-charge wording on the invoice.

## VAT validation — VIES for EU countries

When a customer's billing address carries a company VAT number (checkout, storefront account or admin panel), the platform validates it against an external authority:

| Customer country | Validation service |
|---|---|
| Every EU country, Bulgaria included (AT, BE, BG, HR, CY, CZ, DK, EE, FI, FR, DE, GR/EL, HU, IE, IT, LV, LT, LU, MT, NL, PL, PT, RO, SK, SI, ES, SE) | **VIES** (VAT Information Exchange System) — EU-wide validator. |
| Great Britain (GB), Switzerland (CH) and other non-EU countries | **Not checked** — the number is stored as entered. |

The VIES check fires when `checkout_validate_company_vat = 1` (default ON), the customer's `country_iso2` is in the EU list, and the VAT number starts with the country prefix (e.g., `DE…` for Germany; for Greece the number starts with `EL`).

Validation runs when the address is saved; the result (`countryCode`, `vatNumber`, `requestDate`, `valid`, `name`, `address`, `checkDate`) is stored on the order's address row as a `vies` object. In the address forms (admin panel, storefront account, checkout) a number VIES does not confirm — invalid, wrong prefix, or VIES unreachable — is refused with *"Invalid Company VAT or TAX ID"*, so the order cannot go on with it; only JSON-API v2 writes store it with `valid: false` ([[customer-billing-address-vies-validation]]). Editing the number re-runs the check.

## "Without VAT reasons" — the invoice wording

When an order is sold zero-rated (export outside EU, or intra-community supply to a VAT-validated B2B buyer), the invoice must explain WHY no VAT was charged. Two text fields per tax rule:

- **`without_vat_reasons`** — for **EU customers** (typical: *"Intra-community supply, Art. 138 of Council Directive 2006/112/EC"*).
- **`without_vat_reasons_non_eu`** — for **non-EU customers** (typical: *"Export outside EU, zero-rated per local VAT law"*).

These appear on the invoice rendered by [[settings-invoicing]] when the tax line is zero. Empty values fall back to a platform default.

## Contrasts

- **OSS on vs OSS off** — with OSS on, exempt buyers are charged the rule's VAT; with it off, they are not. The flag does NOT swap to the destination country's rate.
- **Reverse charge vs OSS** — reverse-charge zero-rates B2B EU sales (buyer self-accounts). OSS handles B2C cross-border sales above the €10,000 threshold (merchant charges the destination rate via per-country rules).
- **VIES validated vs format-checked** — EU non-BG numbers are live-validated; GB and CH are format-checked only.

## Where it applies

- [[settings-taxes]] — the `oss_registration`, `without_vat_reasons`, and `without_vat_reasons_non_eu` fields all live on the VAT rule row.
- [[settings-cart]] — `checkout_validate_company_vat` toggles VIES validation.
- [[settings-invoicing]] — invoice rendering prints the *"without VAT reasons"* wording when the tax line is zero.
- [[orders-details]] — the order address row stores the `vies` object with validation result.

## Related

- [[tax-computation]] — hub.
- [[tax-rate-selection]] — the rule-matching layer that picks WHICH rule's OSS flag fires.
- [[settings-taxes]] — management screen.
- [[settings-cart]] — `checkout_validate_company_vat`.
- [[settings-invoicing]] — invoice wording rendering.
- [[settings-general]] — `operation_country`, the store's home country.

## Open Questions

None.
