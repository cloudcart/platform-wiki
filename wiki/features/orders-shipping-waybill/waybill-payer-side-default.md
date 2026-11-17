---
type: feature
nav_path: "Orders → Order details → Shipping → Waybill → Payer side → Default side"
route_name: admin.internal.change-side
route_path: /admin/orders/action/shipping/:order_id/change-side
aliases: ["Default payer side", "Payer side pre-selected", "Why is Sender pre-selected", "Waybill side fallback", "Receiver missing from payer"]
tags: [orders, shipping, waybill, payer, side, cod]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 5
---

> Part of [[orders-shipping-waybill]]. Aspect of [[waybill-payer-side]] (the payer-side choices, per-courier support and the Receiver filter rules).

# Waybill — default payer side & fallback

## Purpose

How the waybill form decides which payer side to pre-select for an order, what happens when that side has been filtered out of the courier's allowed list, and the per-courier side it falls back to.

## Where to find it

On the waybill form (per-courier or generic) → **Side** dropdown — the value it opens with.

## What the merchant can do here

- See the pre-selected side when opening the waybill form, and change it to any side still in the allowed list (see [[waybill-payer-side]]).
- Set the courier's *"Default payer side"* in the courier app's admin-panel config (e.g., *Speedy → Settings → Default payer side*).

## Settings & fields

- The courier app's *"Default payer side"* setting — step 2 of the selection below.
- The order's saved `side` meta — step 1.

## Business rules

### Default side selection — 3-step fallback

When the merchant opens the waybill modal for a fresh order (no `side` meta saved yet), the platform decides which side to pre-select via:

1. **Order's saved `side` meta** — if the merchant or an integration previously stored a side on this order, that wins. Most newly-created orders have no `side` meta until a waybill is generated.
2. **Courier provider's configured default side** — every courier app has a *"Default payer side"* setting in its admin-panel config (e.g., *Speedy → Settings → Default payer side*). When empty or invalid, the **internal default is `Receiver`** (a leftover from the COD-dominated Bulgarian market where receiver-pays is the cultural norm).
3. **If the side picked in step 1 or 2 is NO LONGER in the filtered allowed list** (one of the filter rules above eliminated it), the platform falls back to **the first key remaining in the filtered allowed list**.

### "First remaining" fallback — concrete table

| Courier | Native order in `getWaybillSides` | If Receiver gets filtered out, fallback side becomes... |
|---|---|---|
| Econt | Receiver → Sender → Other | **Sender** |
| Speedy | Receiver → Sender | **Sender** |
| Cargus / Berry / DPD-style | Sender → Receiver | **Sender** (was already first; no effective change) |
| BoxNow (lockers) | Sender → Other | **Sender** (was already first; no effective change) |
| AlbanianCourier / Rapido / Elslogistic | Sender → Receiver | **Sender** |

**Merchant-visible consequence:** when a merchant has Speedy / Econt configured with *"Default payer side = Receiver"* (the BG-COD default) and one of the filter rules kicks in (free-shipping discount, order already paid including its delivery, seller-pays-shipping payment provider), the waybill modal opens with **Sender pre-selected** instead of the merchant's configured default. Receiver does not appear in the dropdown at all; the merchant can still pick Other where allowed.

### No silent corruption

The platform never picks a side that the courier doesn't allow. If the filtered list is empty (extreme edge case — courier publishes no allowed sides for this scenario), the side defaults to `null` and the courier-specific waybill form surfaces an error at save time rather than auto-picking something the courier would reject.

## Related

- [[orders-shipping-waybill]] — hub.
- [[waybill-payer-side]] — payer sides, per-courier support, the filter rules that remove Receiver.
- [[marketing-discounts-shipping]] — the `has_free_shipping` trigger table.
- [[apps-econt]] / [[apps-dpdbulgaria-speedy|Speedy]] — couriers whose default is often Receiver.

## Open questions

None.
