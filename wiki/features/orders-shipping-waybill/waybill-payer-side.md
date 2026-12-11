---
type: feature
nav_path: "Orders → Order details → Shipping → Waybill → Payer side"
route_name: admin.internal.change-side
route_path: /admin/orders/action/shipping/:order_id/change-side
aliases: ["Payer side", "Receiver pays", "Sender pays", "Change side", "PAYER_RECEIVER", "PAYER_SENDER", "PAYER_OTHER", "Платец на доставка", "Платец", "Получател", "Подател", "Receiver missing from payer", "Receiver pays on a paid order", "TBI Bank order receiver pays"]
tags: [orders, shipping, waybill, payer, side, cod]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[orders-shipping-waybill]]. See the hub for other aspects (generate flow, courier specifics, print PDF, remove/void, generic modal, API path).

# Waybill — payer side (sender / recipient / other)

## Purpose

Payer side determines **who's billed for shipping** on the courier waybill:

- **Sender** — merchant pays the courier (typical for free-shipping promotions or absorbing shipping into product price).
- **Recipient** — customer pays courier on delivery (typical with COD).
- **Other** — third party (rarely used; only some couriers support this).

Changing side recalculates the order's shipping and totals; it does not change a waybill already issued at the courier.

## Where to find it

On the waybill form (per-courier or generic) → **Side** dropdown. Also exposed as a standalone action via the `admin.internal.change-side` POST route on existing waybills.

## Aspect pages

- [[waybill-payer-side-default]] — the 3-step default-side selection, the per-courier "first remaining" fallback table, the empty-list edge case.

## What the merchant can do here

- Pick a side from the courier's allowed list when generating a waybill.
- Change the side on the order (recalculates the shipping and totals).
- Cannot pick a side outside the courier's allowed set — error: *"Invalid side"*.

## Settings & fields

### Per-courier side support — concrete table (verified)

| Courier | Sender | Receiver | Other (Third Party) | Notes |
|---------|--------|----------|---------------------|-------|
| **Econt** | Yes | Yes | No | Sender or Receiver only |
| **Speedy** (discontinued v1 app) | Yes | Yes (only if destination = BG) | No | International destinations DROP receiver |
| **DPD Bulgaria** (Speedy v2) | Yes | Yes | Yes (Third party) | All three listed; for a destination outside Bulgaria a **Receiver** default or saved side is quoted and pre-selected as **Sender**; the waybill goes with the side picked on the form ([[apps-dpdbulgaria-speedy-settings]]) |
| **DPD Romania** | depends per manager override | — | — | Per-courier definition |
| **BoxNow** | Yes | No | Yes | Locker-only flow |
| **Pigeon Express** | Yes | Yes | No | Sender or Receiver only |
| **GLS / Cargus / DHL / Berry / AlbanianCourier / Ntclogistics / Tcscourier / Fancourier / EuShipment / ElsLogistic / Sendcloud** | each has its own override | — | Typically Sender + Receiver |

For the old Speedy v1 app: shipping to any destination country other than Bulgaria removes the receiver-pays option entirely — only the sender can pay.

### Allowed-sides filter rules

The platform asks the courier app for its allowed sides (Sender / Receiver / Other) and then filters that list. **Receiver** (Получател, the customer pays the courier) is removed from the payer choice when ANY of these is true:

- **The order is Paid or Completed and its payment also covered the delivery.** The payment counts as covering the delivery when the order's shipping amount is zero, when the order has no completed payment amount on record (for example a status set by hand: it is treated as fully paid), or when the completed payments add up to **more than the order total minus the shipping**. So on a paid order Receiver stays available only when the shipping is above zero and the completed payments came to no more than the goods, for example a TBI Bank instalment purchase that financed the order total minus the delivery: the delivery is still owed and the customer can pay it to the courier. Such an order also keeps the payer side it had when the payment method was set, instead of being switched to Sender.
- The shipping method's **Delivery price calculation** is one of the fixed tables (**Fixed value by price**, **Fixed value by weight**, by price and weight) or the calculator plus a **Parcel processing Fee** (the shipping cost is already set by the store). Receiver stays only with the courier's plain live calculator or the free-over-a-threshold calculator ([[shipping-calc-rate-card-fields]]).
- The shipping method has no pricing type.
- The order has free shipping from a discount. See [[marketing-discounts-shipping#free-shipping-discount-marks-the-order-as-has-free-shipping-hides-receiver-pays-option-on-the-waybill|the trigger table on marketing-discounts-shipping]] for all the ways this happens.
- Part of the order was paid from the customer's wallet ([[virtual-wallet-shipping-cod]]).
- The payment method is one where the seller pays the shipping.
- The shipping method's free-shipping threshold is set to an amount above 0 and the order's total without shipping reaches it. An empty or zero threshold does not trigger this rule.

Courier-specific: Speedy drops Receiver for any destination outside Bulgaria (its own allowed list, before this filter).

When Receiver is removed, the form falls back to the first side left (see below). Removing the waybill does not bring Receiver back; only a change in one of the conditions above does.

**Where the filter applies.** The payer choice on the order screen in the web admin (the courier's waybill form and the payer change on the order) and bulk waybill printing ([[apps-bulk-print-waybills]]). The CloudCart Admin app's waybill form ([[mobile-admin-app-orders]]) does not apply it yet and may still offer Receiver; that is a known open defect, not intended behaviour, so for these cases issue the waybill from the web admin.

## Business rules

### Default side and fallback

A fresh waybill pre-selects the order's saved side, else the courier's configured default (internal default **Receiver**); if that side was filtered out, the first remaining allowed side is used — so a "Default payer side = Receiver" Speedy / Econt store sees **Sender** pre-selected when a filter rule applies. The platform never picks a side the courier doesn't allow. Detail and the per-courier fallback table: [[waybill-payer-side-default]].

### Side change on the order

When the merchant changes the payer side on the order, the platform:

1. Recalculates the shipping quote with the new payer side and updates the order's shipping line.
2. Recalculates the order totals.
3. Records the shipping before / after in the order history ([[orders-history]]).

No courier is called: a waybill already issued keeps the payer side it was created with, for every courier, DPD Bulgaria included. To change who pays on an issued waybill, remove it ([[waybill-remove-void]]) and generate a new one. Toast: *"Shipping provider changed"* (the message isn't side-specific).

### If the merchant wants Receiver to ALWAYS be available

Despite the filters, the workarounds are:

- Don't attach a free-shipping discount (use a [[apps-cart-rules|Cart Rule]] with `value_type=free_shipping` instead — it discounts the shipping line but does NOT set the `has_free_shipping` flag; see [[marketing-discounts-shipping#free-shipping-discount-marks-the-order-as-has-free-shipping-hides-receiver-pays-option-on-the-waybill|the receiver-pays trigger table]]).
- Generate the waybill BEFORE the order is paid (the *paid* / *completed* filter only kicks in after a payment that covered the delivery; a payment for the goods only, such as a TBI Bank purchase without the delivery, leaves Receiver available).
- Use a shipping pricing model OTHER than `fixed_price` / `fixed_weight` / `calculator_fixed` / `price_and_weight` (e.g., live-quote from the courier).
- For Speedy specifically: only ship to a Bulgarian address.

## Related

- [[orders-shipping-waybill]] — hub.
- [[marketing-discounts-shipping]] — the `has_free_shipping` trigger table (6 ways the flag flips).
- [[apps-cart-rules]] — the `free_shipping` value-type cart rule (does NOT set `has_free_shipping`).
- [[orders-history]] — `OrderShippingChange` event records side changes.
- [[shipping]] — shipping pricing models referenced in the filter rules.
- [[settings-cart]] — payment provider's `is_seller_payer_shipping` flag.

## Open questions

None.
