---
type: concept
nav_path: "Concept → Shipping provider mechanism → Delivered-order switches"
aliases: ["Delivered-order switches", "Mark the order as completed when the courier delivers it", "Mark cash on delivery orders as paid when the courier delivers them", "complete_on_delivery", "cod_paid_on_delivery", "Order completed on delivery", "COD paid on delivery", "Courier delivered, order still pending", "Поръчката да стане завършена при доставка", "Наложеният платеж да стане платен при доставка"]
tags: [shipping, couriers, providers, cod, order-status, concepts]
plan_gates: ["shipping_payment_sync"]
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---

> Part of [[shipping-provider-mechanism]]. See the hub for the other aspects (configuration, pricing, pickup points, waybill, COD, status tracking).

# Shipping provider mechanism — Delivered-order switches

## Definition

Three courier apps can change the order by themselves when the courier reports that the customer has the parcel: [[apps-wolt|Wolt Drive]], [[apps-glovo|Glovo]] on the ODR API, and [[apps-gls|GLS]]. Each has the same two switches in its settings, both **off** by default:

| Switch (label with the courier's name) | Key | What a delivery does |
|---|---|---|
| **Mark the order as completed when … delivers it** | `complete_on_delivery` | A **paid** order becomes **Completed**. |
| **Mark cash on delivery orders as paid when … delivers them** | `cod_paid_on_delivery` | A **pending** order paid by cash on delivery gets its payment completed, so the order becomes **paid**. The courier collected the cash. |

With both on, a pending cash-on-delivery order goes to paid and then to completed in the same step. Order statuses: [[order-status]].

## Scope

Covered: the two switches, which couriers have them, what counts as delivered for each, and the plan allowance behind the cash-on-delivery switch.

Not covered: the courier payment sync that reads payouts from Econt, DPD Bulgaria and the other payout couriers ([[orders-sync-cod]]); the order's shipping status, which a waybill sets to **Fulfilled** ([[shipping-provider-mech-status-tracking]]).

## Contrasts

- **Cash-on-delivery switch vs. COD sync.** COD sync reads the courier's cash-on-delivery payouts and marks those orders paid ([[orders-sync-cod]]). The switch here marks the order paid on the courier's delivery report, for couriers that report deliveries. Both use the same plan feature, `shipping_payment_sync`, and the same monthly allowance ([[orders-sync-cod-quota]]). An order marked paid this way is listed on the COD sync page like a synced one.
- **Completed vs. Fulfilled.** Fulfilled is the shipping status a waybill gives the order. Completed is the order status this switch sets after the delivery.

## Where it applies

### Which orders move

- **Completing** applies only to an order whose status is **paid**, including one the cash-on-delivery switch has just made paid. A pending order paid another way stays pending.
- **Marking paid** applies only to a **pending** order whose payment method is cash on delivery and whose payment is not completed yet. The waybill number becomes the payment's reference.
- The cash-on-delivery switch carries a **Paid service** box. When the plan has no payment syncs left for the month, the payment stays open and the order stays pending.

### What counts as delivered, per courier

| Courier | How the delivery reaches CloudCart | Delivered means |
|---|---|---|
| [[apps-wolt]] | Wolt's delivery status, by the webhook set up on Save. | Wolt reports the order delivered. |
| [[apps-glovo]] (ODR API) | Glovo's status call to the store's **Status callback URL** ([[apps-glovo-odr]]). The switches show only with ODR selected. | Glovo reports the delivery delivered ([[apps-glovo-odr-delivery-status]]). |
| [[apps-gls]] | GLS sends no delivery call, so CloudCart checks the store's GLS parcels every hour ([[apps-gls-tracking]]). | Delivered, delivered to a neighbour, delivered to the parcel box, or picked up at the ParcelShop or locker. A parcel waiting at the ParcelShop is not yet delivered; a parcel returned to the sender never is. |

For GLS the hourly check runs only while at least one of the two switches is on. It looks at GLS orders fulfilled in the last 30 days that a delivery could still move: paid orders when completing is on, pending cash-on-delivery orders when marking paid is on.

### What the order shows

The courier's own delivery line goes into the order history ([[orders-details-history]]), and the delivery date is set on the shipment: *"Wolt Drive delivered the order"* (Wolt Drive достави поръчката), *"Delivered by Glovo"* (Доставена от Glovo) and *"GLS delivered the parcel: …"* (GLS достави пратката: …). For GLS this happens only while one of the switches is on, because only then does the hourly check run. The status change then appears as any other status change.

## Related

- [[shipping-provider-mechanism]] — hub.
- [[shipping-provider-mech-status-tracking]] — the shipping status and the carrier's own tracking.
- [[orders-sync-cod]] — courier payment sync for payout-reading couriers.
- [[orders-sync-cod-quota]] — the `shipping_payment_sync` allowance.
- [[order-status]] — pending, paid, completed.
- [[apps-wolt]] / [[apps-glovo-odr-delivery-status]] / [[apps-gls-tracking]] — the three couriers' pages.

## Open Questions

- None.
