---
type: feature
nav_path: "Apps → DPD Romania"
route_name: apps.dpdromania.overview
route_path: /admin/shipping/dpdromania, /admin/shipping/dpdromania/settings, /admin/shipping/dpdromania/payments, /admin/shipping/dpdromania/shipments, /admin/shipping/dpdromania/shipments-return
aliases: ["DPD Romania settings", "DPD Romania Settings tab", "DPD RO sender data", "DPD Romania additional settings", "DPD Romania print format A4 A6", "DPD Romania shipments tab"]
tags: [apps, shipping, courier, romania, omniship, settings]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 5
---

> Part of [[apps-dpdromania]].

# DPD Romania — Settings tab layout and Shipments tabs

## Purpose

The DPD Romania **Settings** sub-page box by box (credentials, sender data, services and per-channel rate cards, the three additional-settings boxes) and how the **Shipments** / **Shipments return** tabs print labels in A4 or A6.

## Where to find it

Sidebar → Apps → install → **DPD Romania** → **Settings** (`/admin/shipping/dpdromania/settings`), **Shipments** and **Shipments return**. Hub: [[apps-dpdromania]].

## What the merchant can do here

- Enter credentials and renew the DPD client information.
- Set the sender pickup (client's address or office), services, rate cards and additional settings.
- Bulk-print labels from the Shipments tabs in the chosen paper size.

## Settings & fields

The full layout of the Settings tab and the print behaviour of the Shipments tabs follow.

## Settings tab — full layout (deep audit 2026-05-27)

### 1. Credentials box
- **Username** + **Password** — required.
- **Renew client information** button (when valid session) — refreshes DPD's client/contract metadata via `GET /admin/api/dpdromania/refresh-client`.

### 2. Name & logo (Visualization)

### 3. Sender data box — slide-down editor (`SenderDataSection.vue`)
- **Pickup** radio (required):
  - Client's address
  - Office
  - (Automat — commented-out in code; not exposed for RO. DPD Romania does NOT offer APS lockers in this integration.)
- **Client** (`address_id`) — async-search select against the DPD RO client list. Required.
- **Full name** (`client_name`) — required.
- **Phone number** (`client_phone`) — required.
- **Select DPD location** (`office_id`) — async-search against `/admin/api/dpdromania/offices`; ONLY when pickup = office. Required.

Pickup keys: `client_name`, `address_id`, `office_id`, `client_phone`.

### 4. Services / 5. Per-channel rate cards
Same as DPD Bulgaria — three channels (address / office / locker). Per-channel `SettingsModal` with:
- Pricing-type select.
- Office/Locker country picker (`/admin/api/dpdromania/countries`).
- Free-shipping service pickers (city / intercity / international tags).

### 6. Geo zones / 7. Payment providers — standard.

### 8. Additional settings — three boxes
SAME structure as DPD Bulgaria (the trait is mirrored), with these RO-specific differences:
- The COD contract checks (`codFiscalReceiptAllowed`, `moneyTransferAllowed`) are read from the DPD RO contract API instead of DPD BG.
- **Print paper size** (`speedy_print_size`) — All / A4 / A6.

Box 1 = `parcel_and_waybill_settings` (rendered first):
- side, payer_id, cd, cod_ref2, fiscal_receipt (contract-gated), pos_enabled, money_transfer (contract-gated), declared_value, fragile, back_documents, back_receipt, documents, sync_payments (plan-gated).

Box 2 = `general_settings`:
- default_weight (required), default_width/depth/height (mm), packing (required), order_content, item_sizes, boxes (multi-select), speedy_print_size.

Box 3 = additional pickup/services box (same shape as DPD BG).

### 9. Submit-changes sticky footer.

## Shipments / Shipments return tabs

`Shipments.vue` shared. Bulk-print obeys `speedy_print_size`:
- If `ALL`, opens **Print Format Select modal**: two big buttons — **A4** | **A6**. Picking one POSTs to `/admin/api/labels` with the type, opens the PDF blob in a new tab.
- For a return-voucher shipment, the same A4/A6 picker is presented but the resulting PDF is DPD's return-voucher label.

## Business rules

RON quoting, Romania-only coverage, COD and the on-demand PDF waybill are on [[apps-dpdromania]]; the shared rate-card field reference is on [[shipping-calc-rate-card-fields]].

## Related

- [[apps-dpdromania]] — DPD Romania hub.
- [[apps-dpdbulgaria-speedy]] — the mirrored DPD Bulgaria settings.
- [[shipping-calc-rate-card-fields]] — rate-card fields by type.
- [[orders-shipping-waybill]] — waybill flow.

## Open questions

None.
