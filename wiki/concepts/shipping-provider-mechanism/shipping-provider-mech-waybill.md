---
type: concept
nav_path: "Concept → Shipping provider mechanism → Waybill generation"
aliases: ["Waybill generation", "Bill of Lading", "AWB", "Shipping label", "Tracking number", "Issue waybill", "Етикет", "Товарителница", "Бил оф лейдинг", "Издаване на товарителница"]
tags: [shipping, couriers, providers, waybill, fulfillment, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-11-17
source_count: 1
---

> Part of [[shipping-provider-mechanism]]. See the hub for the other aspects (configuration, pricing models, pickup points, COD, geo routing, status tracking).

# Shipping provider mechanism — Waybill generation

## Definition

**Waybill generation** is the per-order merchant action that issues a tracking label via the carrier's API once the order is ready to ship. Across carriers the document goes by different names — *Bill of Lading* (Econt), *AWB* (international), *shipping label*, *товарителница* — but the lifecycle is identical: the merchant clicks the waybill action on the order, the platform packages the order data into a carrier-specific API request, the carrier returns a tracking number + a printable label, and the platform records both on the order and surfaces them to the customer.

This is the moment the order transitions from "I owe a package" to "the carrier has it" — the order's [[shipping-status]] becomes `fulfilled` (**Fulfilled**) if it is not already. From then on the parcel's progress is the carrier's own tracking status, which does not change the order's shipping status ([[shipping-provider-mech-status-tracking]]).

## Scope

Covered:

- The 5-step waybill flow.
- What data is sent in the API request (on [[shipping-provider-mech-waybill-request]]).
- What's returned and how it surfaces.
- Return waybills for customer-initiated returns.
- Label print formats (PDF / ZPL).

Not covered:

- The pickup point passed in the request — see [[shipping-provider-mech-pickup-points]].
- COD amount + COD-paid sync — see [[shipping-provider-mech-cod]].
- Currency conversions on the COD amount at API-call time — see [[shipping-provider-mech-geo-routing]].
- Post-dispatch status updates — see [[shipping-provider-mech-status-tracking]].
- Per-carrier waybill API specifics — see each carrier's app page.
- The UI of the per-order waybill action — see [[orders-shipping-waybill]].

## Contrasts

- **Waybill vs. tracking number**: the waybill is the *printable label* attached to the parcel (PDF / ZPL file the merchant prints). The tracking number is the *identifier* the carrier issues so the customer can check delivery progress on the carrier's tracking page. Both are returned in the same API response.
- **Outgoing waybill vs. return waybill**: a normal waybill ships the package from the merchant *to* the customer. A return waybill ships it back *from* the customer *to* the merchant — used for customer-initiated returns. The sender / receiver fields are swapped, and the COD flag is usually off on returns. Configured per-carrier (e.g., Econt's Shipments Return tab).
- **Pre-payment waybill vs. post-payment waybill**: most merchants wait until the order is paid before issuing the waybill, so a failed payment doesn't ship goods. The platform doesn't block issuing a waybill on an unpaid order — that's the merchant's discipline. (verify — whether any plan-gate or per-carrier toggle enforces "must be paid" before waybill.)

## Where it applies

### The 5-step waybill flow

After the order is paid, the merchant generates a waybill via [[orders-shipping-waybill]] to dispatch the package. The flow:

1. **Merchant opens the order** in [[orders-details]] and clicks the waybill action.
2. **The platform calls the carrier's `createBillOfLading` / `createAWB` / equivalent API** with the order data — see [[shipping-provider-mech-waybill-request]].
3. **The carrier returns a tracking number** + a printable label, which the platform stores on the order and surfaces in the order details + the customer's order-confirmation page.
4. **The order's [[shipping-status]] becomes `fulfilled`**, unless it already was ([[shipping-status-lifecycle]]).
5. **The merchant prints the label** (returned as a PDF / ZPL file by some carriers) and attaches it to the package; the carrier picks up the package per the configured pickup schedule.

### What's returned + how it surfaces

The carrier responds with:

- **Tracking number** — stored on the order; rendered as a clickable link in the order admin and the customer's order page (link goes to the carrier's tracking site).
- **Label file** — PDF (most carriers) or ZPL (label-printer format used by some carriers). The merchant downloads / prints the file and attaches it to the parcel.
- **Confirmation** — the carrier acknowledges the waybill was created; CloudCart sets [[shipping-status]] to `fulfilled` in the same save.

If the carrier API rejects the request (invalid pickup point, oversized package, expired credentials, etc.), the platform surfaces the carrier's error inline on the order so the merchant can correct and retry.

### Return waybills

Some carriers also offer **return waybills** for customer-initiated returns — managed under each carrier's app sub-page (e.g., Econt's Shipments Return tab). The flow is analogous but the sender / receiver are swapped: the customer becomes the sender, the merchant the receiver. Often used in conjunction with the order-credit / refund flow ([[orders-credit]]).

## Aspect pages

- [[shipping-provider-mech-waybill-request]] — what the waybill API request carries (sender, recipient / pickup point, package, channel, COD, insurance, services), which values are editable at generation, and the contents vs. content-description (`order_content`) fields.

## Related

- [[shipping-provider-mechanism]] — hub.
- [[orders-shipping-waybill]] — the per-order action UI.
- [[shipping-status]] — set to `fulfilled` by a successful waybill.
- [[shipping-provider-delivery-channels-waybill]] — sister entity-side documentation of channels + waybill mapping.
- [[shipping-provider-mech-configuration]] — sender address book + carrier credentials feeding the request.
- [[orders-details]] — per-order edit hub where the action lives.
- [[settings-boxes]] — package dimensions for the request.
- [[shipping-provider-mech-status-tracking]] — what happens after dispatch.
- [[orders-credit]] — refund flow that can pair with a return waybill.
- [[apps-econt]] / [[apps-dpdbulgaria-speedy|Speedy]] / [[apps-boxnow]] / [[apps-cargus]] / [[apps-dhl]] — per-carrier waybill API specifics.

## Open Questions

- ⏸️ Whether the platform enforces "order must be paid" before allowing waybill generation, or whether that's purely merchant discipline. (verify per carrier and per global setting.)
- ⏸️ The exact label format (PDF vs. ZPL vs. PNG vs. ZIP-of-labels) per carrier — needs a per-carrier reference list.
