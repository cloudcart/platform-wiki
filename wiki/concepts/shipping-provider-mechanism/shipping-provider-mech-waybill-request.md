---
type: concept
nav_path: "Concept → Shipping provider mechanism → Waybill generation → Request data and parcel contents"
aliases: ["Waybill request data", "What is sent to the courier", "Waybill contents", "Content description", "order_content", "Choose a content description", "Fixed text for the shipment content", "Съдържание на пратката", "съдържание", "заб.", "Описание на съдържанието", "Поръчка: номер"]
tags: [shipping, couriers, providers, waybill, fulfillment, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 1
---

> Part of [[shipping-provider-mechanism]]; aspect of [[shipping-provider-mech-waybill]].

# Shipping provider mechanism — waybill request data and parcel contents

## Definition

When the merchant issues a waybill ([[shipping-provider-mech-waybill]]), the platform sends the carrier the merchant's saved configuration plus order-specific data, and the merchant can adjust those values in the waybill form first. This page lists what rides in the request and how the two text fields — contents (съдържание) and content description (заб.) — are filled.

## Scope

Covered:

- The data sent in the waybill API request and which values are editable at generation.
- The contents vs. content description fields, the `order_content` setting, the per-product fallback and Econt's fixed text.

Not covered here: the 5-step flow, what the carrier returns and return waybills — see [[shipping-provider-mech-waybill]]; how the COD amount is computed — see [[shipping-provider-mech-cod-amount]].

## Contrasts

- **Contents (съдържание) vs. content description (заб.)** — the order number vs. the product-level note chosen by `order_content`.
- **Form values vs. stored order figures** — what the merchant enters in the waybill form is what the carrier receives, not necessarily the order's stored figures.

## Where it applies

### What data is sent in the API request

The merchant's saved configuration ([[shipping-provider-mech-configuration]]) plus the order-specific data ride along in the request:

- **Sender address** — from the merchant's sender address book; for multi-warehouse setups, the warehouse picked on this order.
- **Recipient address** — the customer's delivery address (for "to address" channel) OR the pickup-point identifier (for "to office" / "to locker" channels, per [[shipping-provider-mech-pickup-points]]).
- **Package dimensions + weight** — from [[settings-boxes]] and the line items' physical weights. Carriers use this for tariff calculation and locker-size validation.
- **Delivery channel** — to address / to office / to locker.
- **COD amount + currency** — when the order is COD ([[shipping-provider-mech-cod]]).
- **Insurance amount** — when the merchant flagged the package for insurance.
- **Additional services** — fragile, signature required, hazardous goods, etc.

**These values are editable in the waybill form at generation.** The merchant can adjust the COD amount, insurance amount, weight, contents, package type and payer side before issuing the label — the values entered there are what gets transmitted to the carrier, not necessarily the order's stored figures. The **COD amount** entered is stored back on the order as `cod_manual` and re-used on later waybills (so it can diverge from the live order total — see [[shipping-provider-mech-cod-amount]]). The **insurance amount** defaults to the order total excluding shipping.

For multi-currency stores, the COD / insurance / subtotal amounts may be converted to the carrier's billing currency at API-call time — see [[shipping-provider-mech-geo-routing]].

### Parcel contents & content description (`order_content`)

The waybill carries two editable text fields, and it is easy to confuse them:

- **Contents (съдържание)** — defaults to the **order number**: `Поръчка: <order number>`. On the printed label this is what prints as **съдържание** (e.g. "ПОРЪЧКА # 178476").
- **Content description / note (заб.)** — the **product-level** description. Its text is chosen by the courier's **"Choose a content description"** setting (`order_content`), a dropdown of **Product name / Product SKU / Product barcode**. This lands in the note (**заб.**) field, **separate** from the order-number contents field — so `order_content` does **not** change the "съдържание"; it changes the product note.

**Per-product fallback:** when `order_content` is set to **SKU** or **barcode** but a given product has none, that product's **name** is used for that line instead; identical descriptions are de-duplicated and comma-joined. So a product missing its SKU / barcode still shows a readable name.

This is **shared behaviour across every OmniShip courier that issues waybills and exposes `order_content`** except Econt (below) — [[apps-dpdbulgaria-speedy|DPD Bulgaria / Speedy]], [[apps-sameday|Sameday]], [[apps-cargus|Cargus]], and others (each courier page just notes the setting and links here). One nuance: some couriers' waybill forms merge the two into a single prefilled `Поръчка: <order number>, <product description>` textarea, but the printed label still separates order-number-as-съдържание from product-description-as-note.

**Econt sends one field.** On Econt the form's single textarea, *"Поръчка: <order number>, "* plus the `order_content` list, goes to Econt whole as the shipment description; no separate note is sent.

**Econt fixed text.** Econt also has **Fixed text for the shipment content**: when set, it replaces the product description on every new Econt waybill (*"Поръчка: <order number>, <fixed text>"*), from the form and from automatic waybills alike, and, only with a separate opt-in switch, the product names in the опис ([[econt-settings-tab]]).

## Related

- [[shipping-provider-mech-waybill]] — waybill hub.
- [[shipping-provider-mechanism]] — hub.
- [[shipping-provider-mech-configuration]] — sender address book + carrier credentials feeding the request.
- [[shipping-provider-mech-pickup-points]] — the pickup-point identifier sent for office / locker channels.
- [[shipping-provider-mech-cod-amount]] — the computed and `cod_manual` COD amount.
- [[shipping-provider-mech-geo-routing]] — currency conversion at API-call time.
- [[settings-boxes]] — package dimensions for the request.
- [[econt-settings-tab]] — Econt's fixed text for the shipment content.
- [[apps-econt|Econt]] / [[apps-dpdbulgaria-speedy|DPD Bulgaria / Speedy]] / [[apps-sameday|Sameday]] / [[apps-cargus|Cargus]] — couriers exposing `order_content`.

## Open Questions

None.
