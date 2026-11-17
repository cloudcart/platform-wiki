---
type: feature
nav_path: "Apps → Econt → COD & insurance → Inventory (опис) discount handling"
route_name: apps.econt.settings
route_path: /admin/shipping/econt/settings
aliases: ["department_agreement", "Econt опис", "Econt inventory discount", "Econt negative discount line", "Online sales without cash register", "Договор по департамент", "Онлайн продажби без касов апарат", "Department agreement", "The inventory total does not match the cash-on-delivery amount", "Econt rejects cart-wide discount", "ticket-88965"]
tags: [apps, shipping, courier, bulgaria, econt, cod, opis, discounts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 4
---

> Part of [[apps-econt]]; aspect of [[econt-cod-insurance]].

# Econt — inventory (опис) discount handling and the department agreement

## Purpose

How a cart-wide discount appears in the Econt shipment inventory (опис), controlled by the **"I have an 'Online sales without cash register' agreement with Econt"** switch (`department_agreement`), why Econt rejects the waybill when the switch is on without that agreement, and the rounding-mismatch message.

## Where to find it

Sidebar → Apps → Econt → **Settings** tab → **Additional settings** → **Box 2 — `parcel_and_waybill_settings`**, the `department_agreement` switch shown with the shipment-inventory (опис) feature (`packing_list`, on [[econt-settings-tab]]). Hub: [[econt-cod-insurance]].

## What the merchant can do here

- Choose whether a cart-wide discount is spread across the products in the опис (switch OFF) or sent as a separate negative line (switch ON, only with a signed department agreement).
- Read the two Econt messages below and fix their cause.

## Settings & fields

| Field | Notes |
|---|---|
| **I have an "Online sales without cash register" agreement with Econt** (`department_agreement`) | Switch shown with the опис feature. Enable **only** with a signed department contract. |

## Business rules

### Inventory (опис) discount handling — `department_agreement`

When the merchant submits a shipment **inventory** (опис — the `packing_list` switch on [[econt-settings-tab]]), the опис lists each product so its total equals the cash-on-delivery amount. **Econt has no field for an order-level (whole-order) discount** — the опис can only carry per-product lines — so a **cart-wide discount** must be represented in one of two ways, controlled by the **`department_agreement`** switch (*"I have an 'Online sales without cash register' agreement with Econt"*):

- **`department_agreement` OFF** (no department contract — the safe default): because Econt cannot take an order-level discount, CloudCart **distributes the discount proportionally across the products** in the опис — there is no separate "Discount" line — so the опис total still matches the COD amount.
- **`department_agreement` ON** (merchant has signed the contract): the discount is sent as a **separate negative line** in the опис — which Econt accepts **only** under the "Online sales without cash register" (department) agreement.
- **`two_tax_groups` ON as well, with 9% goods in the опис:** 9% lines go to the alternative tax group, and discounts and wallet amounts are distributed across the products rather than sent as a negative line.

**Enabling this switch means the store already has a signed *department* agreement with Econt** — the specific **"Договор по департамент" / "Онлайн продажби без касов апарат"** agreement. This is a **separate, additional agreement — NOT the store's general / standard Econt shipping contract**: having a regular Econt contract does **not** mean the store has this department agreement. Turn the switch ON **only** if that specific department agreement is actually signed — see [[online-sales-without-cash-register]] for what that regime is and how the courier issues the fiscal receipt. If it is ON **without** an active agreement, Econt rejects the waybill (the ticket-88965 symptom); to avoid the error, keep it **OFF** unless the agreement is signed. The rejection message is: *"The order has a cart-wide discount which we send as a separate (negative) inventory line because the 'Department agreement' setting is enabled. Econt rejects this — you most likely do not have an active such agreement. Solutions: 1) sign an 'Online sales without cash register' agreement with Econt, or 2) turn off the 'Department agreement' setting — the discount will then be distributed proportionally across the products."*

If the опис total drifts from the COD amount (rounding), Econt returns: *"The inventory total does not match the cash-on-delivery amount (rounding difference). Check whether the cash-on-delivery amount was edited manually; if the 'Department agreement' setting is off and the error persists, contact support."*

## Related

- [[econt-cod-insurance]] — COD, declared value and insurance hub.
- [[apps-econt]] — Econt hub.
- [[econt-settings-tab]] — the `packing_list` (опис) switch and the full Settings layout.
- [[online-sales-without-cash-register]] — the department-agreement regime and the courier-issued fiscal receipt.
- [[econt-waybill-form]] — the опис rows on the waybill form.

## Open questions

None.
