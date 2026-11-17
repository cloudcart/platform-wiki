---
type: concept
nav_path: "Concept → Shipping provider mechanism → Cash on delivery → Collected COD amount"
aliases: ["COD amount", "COD amount on waybill", "COD amount editable", "COD amount wrong on label", "COD amount does not match order total", "cod_manual", "Sender pays vs receiver pays COD", "сума наложен платеж", "Изпращач", "Получател"]
tags: [shipping, couriers, providers, payments, cod, waybill, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 2
---

> Part of [[shipping-provider-mechanism]]; aspect of [[shipping-provider-mech-cod]].

# Shipping provider mechanism — the collected COD amount

## Definition

The amount a courier collects at the door is the waybill's COD field, pre-filled with a computed COD total rather than the live order total. This page explains how that figure is computed (calculation model, payer side, free shipping, completed orders, returns) and why it can stay fixed once the merchant edits it.

## Scope

Covered: how the COD total is computed, the payer-side rule, flat-rate couriers, paid orders, returns, editing at generation and the sticky `cod_manual` amount.

Not covered here: whether COD is offered at all — see [[shipping-provider-mech-cod-availability]]; the surcharge and paid-sync — see [[shipping-provider-mech-cod]].

## Contrasts

- **Sender pays vs. receiver pays**: sender pays → shipping is included in the COD; receiver pays → shipping is left out.
- **Computed default vs. manual amount**: the default follows the computed COD total; once a manual amount is entered it is re-used on later waybills and no longer tracks the order total.

## Where it applies

### How the collected COD amount is determined

The amount collected at the door is **not always the live order total**. The waybill's COD field is pre-filled with a **computed COD total** that depends on three things — the courier's **pricing / calculation model**, the **payer side** chosen on the waybill (who pays the courier for the delivery: *Изпращач* / sender, or *Получател* / receiver), and whether the order has **free shipping**:

- **The payer side decides whether the delivery fee is folded into the COD** (for couriers priced by a live quote / calculation model):
  - **Sender pays (Изпращач):** the merchant fronts the delivery fee to the courier and **recoups it from the customer**, so the COD is the **full order total — shipping INCLUDED**.
  - **Receiver pays (Получател):** the customer settles the delivery with the courier **directly**, so the COD is the **order total WITHOUT shipping** (shipping excluded).
  - **On Econt, Sameday, Pigeon Express, DPD Bulgaria and DPD Romania with the sender paying**, the courier's COD fee is a percentage of goods + shipping, so the quote is taken again on that total until the price settles, at checkout and at fulfilment alike. A quote in another currency than the store's (a Bulgarian Sameday account quotes in EUR, also for a RON store) is converted to the store's currency before it is added.
- **Free shipping:** the shipping cost is 0, so the COD is just the goods total — no delivery fee is collected either way.
- **Flat-rate couriers** (fixed-price / fixed-weight calculation) pre-fill the **full order total** regardless of payer side.
- **Completed / paid orders** pre-fill the **full order total** (minus any returned-item value).
- **Returns:** the value of items already sent back via completed returns is **deducted** from the computed COD, so the label collects only what actually ships.

> The direction is the opposite of the intuitive reading: it is **not** "the sender pays, so shipping is left out". When the **sender** is the payer side, the shipping **is** in the COD (the merchant is recouping the fee it paid the courier); shipping is left out of the COD only when the **receiver** is the payer side, or when shipping is free.

- **Editable at generation:** the merchant can change it in the waybill form (`waybill.total`).
- **Sticky (`cod_manual`):** once an amount is entered at generation it is stored as the `cod_manual` meta and re-used on every later waybill — it does **not** auto-track later order-total changes.

So a label's COD figure can differ from the current order total (payer side, free shipping, prepayment, post-waybill edit, returns) — the default follows the computed COD total above, and once a manual amount is entered it follows `cod_manual` / the form value, not the live total.

## Related

- [[shipping-provider-mech-cod]] — COD hub.
- [[shipping-provider-mechanism]] — hub.
- [[shipping-provider-mech-waybill]] — waybill API call carrying the COD amount + currency.
- [[order-pipeline-recalculation]] — frozen-vs-live model; why a `cod_manual` amount can differ from the current order total.
- [[apps-econt]] / [[apps-sameday]] / [[apps-dpdbulgaria-speedy|DPD Bulgaria]] / [[apps-dpdromania]] — couriers with the sender-pays re-quote.

## Open Questions

None.
