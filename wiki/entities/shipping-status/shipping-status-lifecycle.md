---
type: entity
nav_path: "Entity → Shipping Status → Lifecycle"
aliases: ["Shipping status lifecycle", "Fulfillment lifecycle", "Shipping status transitions", "Fulfillment status flow", "Auto-fulfill on waybill", "Жизнен цикъл на статус на доставка"]
tags: [entity, orders, shipping, statuses]
created: 2026-06-10
updated: 2026-12-11
source_count: 0
---

> Part of [[shipping-status]]. See the hub for the other aspects (values, side-effects).

# Shipping Status — the lifecycle

## Identity

This page documents **how an [[order|Order]]'s Shipping Status moves** through its values over time — the flow between its two values, what triggers each transition, who drives it (the merchant by hand, a courier waybill, or an automatic rule), and which gates apply. For the meaning of each value, see [[shipping-status-values]]; for what a transition triggers downstream (notifications, webhook, auto-completion), see [[shipping-status-side-effects]].

## Aliases

- "Shipping status lifecycle" / "Fulfillment lifecycle" — the order of states over time.
- "Shipping status transitions" — the moves between values.
- "Auto-fulfill on waybill" — the rule that issuing a label sets `fulfilled`.
- Bulgarian: "Жизнен цикъл на статус на доставка".

## Key Attributes

### The flow

```
not_fulfilled ⇄ fulfilled
```

There are only these two values. Nothing comes after `fulfilled`: a courier's tracking events do not change the shipping status, delivery is recorded only as the expected **Delivery date** entered with the fulfilment, and a parcel that comes back is a separate return record ([[orders-details-returns]]).

### Transition triggers

| Transition | Trigger |
|------------|---------|
| `not_fulfilled` → `fulfilled` | The merchant clicks **Fulfill products** on [[orders-details-shipping]]: a courier waybill ([[orders-shipping-waybill]]), or a manual record of the dispatch for shipping methods without a courier integration. Also picking **Fulfilled** in the order's status menu (shipping methods without a courier integration only), and automatically when an order with only digital products becomes paid. |
| `fulfilled` → `not_fulfilled` | **Mark as unfulfilled** on the same row, or picking **Not fulfilled** in the status menu (shipping methods without a courier integration only). Automatically when a fulfilled order moves to a negative status (cancelled, refunded …). |

### Manual stores vs courier-integrated stores

- **Without a courier integration**: the merchant records the dispatch with **Fulfill products**, or picks the value in the status menu.
- **With a courier integration**: issuing the waybill fulfils the order (below). The status menu does not offer the shipping values; the courier's own tracking status, where an integration keeps one, is shown in that integration's shipments list (for example [[econt-shipments]]), not as the order's shipping status.

### Auto-fulfill on waybill issue (every courier integration)

Every courier integration fulfils the order in the same save that issues the waybill through [[orders-shipping-waybill]]: ACS Courier, Albanian Courier, Berry, BoxNow, Cargus, D Express, DHL, DHL Express, DPD Bulgaria (Speedy), DPD Romania, Econt, ELS Logistic, EuShipment, Evropat, Fan Courier, Glovo, GLS, MikMik, MPL, Next Level, NTC Logistics, Pigeon Express, Rapido, Sameday, Sendcloud, Speedex, TCS Courier, Ultracep and Wolt Drive. No courier setting turns this off. The fulfilment carries the waybill number as tracking number, the courier's expected pickup and delivery dates, and the tracking link.

A waybill is refused on an order that is already fulfilled or already has a fulfilment record: *"The order already has a waybill. Please cancel it first if you want to issue a new one."*

### After the waybill: courier progress

The courier's later events (picked up, in transit, delivered, collected at an office or locker, returned) do not change the order's shipping status or order status, and send no customer notification. Two exceptions come from couriers that report the delivery themselves:

- **Glovo (ODR) and Wolt Drive** — a delivery report sets the delivery date, and the two delivered-order switches (off by default) can mark a cash-on-delivery order paid and a paid order completed; a delivery the courier reports as cancelled (Glovo) or rejected (Wolt) returns the fulfilled order to `not_fulfilled`. GLS sets the delivery date and applies the same two switches while one of them is on. See [[shipping-provider-mech-delivered-order]].
- **Cash-on-delivery payout sync** (Econt, DPD Bulgaria and others) marks orders **paid** from the courier's payout report, not from the parcel's pickup ([[orders-sync-cod]]).

## Where it appears

- [[orders-details]] — the per-order edit hub where the merchant changes the Shipping Status manually (the status menu offers **Fulfilled** / **Not fulfilled** for shipping methods without a courier integration).
- [[orders-shipping-waybill]] — waybill issuance that auto-fulfills the order in the same save.
- [[shipping-provider-mechanism]] — courier integrations, whose waybill sets `fulfilled`.
- [[order]] — carries the current `status_fulfillment` value the lifecycle moves through.

## Related

- [[shipping-status]] — hub.
- [[order]] — carries the `status_fulfillment` value through its lifecycle.
- [[shipping-provider]] — the courier whose waybill fulfils the order in integrated stores.
- [[shipping-provider-mechanism]] — how courier integrations issue waybills.
- [[orders-shipping-waybill]] — waybill issuance and the auto-fulfill rule.
- [[shipping-provider-mech-delivered-order]] — couriers that report the delivery (Glovo ODR, Wolt Drive, GLS).
- [[orders-details]] — manual status changes.
- [[order-status-workflow]] — how the lifecycle interacts with Order and Payment status.

## Open Questions

No outstanding questions.
