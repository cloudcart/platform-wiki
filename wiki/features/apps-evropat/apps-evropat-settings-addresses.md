---
type: feature
nav_path: "Apps → Evropat"
route_name: apps.evropat.overview
route_path: /admin/shipping/evropat, /admin/shipping/evropat/settings, /admin/shipping/evropat/addresses, /admin/shipping/evropat/shipments, /admin/shipping/evropat/shipments-return
aliases: ["Evropat settings", "Evropat Settings tab", "Evropat addresses", "Evropat sender address", "Evropat additional settings", "Evropat API key", "Evropat cash on delivery", "Европат настройки", "Европат адреси"]
tags: [apps, shipping, courier, bulgaria, omniship, settings]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 5
---

> Part of [[apps-evropat]].

# Evropat — Settings and Addresses tabs layout

## Purpose

The Evropat **Settings** sub-page box by box (API key, sender main address, rate cards, the two additional-settings boxes) and the **Addresses** tab, the sender address book (multi-warehouse / multi-pickup-point) that the Settings main address and the waybills draw from.

## Where to find it

Sidebar → Apps → install → **Evropat** → **Settings** (`/admin/shipping/evropat/settings`) and **Addresses** (`/admin/shipping/evropat/addresses`, visible once credentials are validated). Hub: [[apps-evropat]].

## What the merchant can do here

- Enter and validate the API key.
- Pick the primary sender address and set the general and parcel & waybill settings.
- Add, edit and delete sender addresses (from an office or from an address).

## Settings & fields

The full layout of both tabs follows.

## Settings tab — full layout (deep audit 2026-05-27)

### 1. Credentials box (custom `CourierCredentialsSection.vue`)
Single field:
- **API key** (`api_key`) — required. Placeholder: "Enter your API key".

On invalid: shows "API key is not valid" inline. Connect button until validated.

### 2. Name & logo (Visualization)

### 3. Sender data box — slide-down editor (`SenderDataSection.vue`)
- **Main address** (`address_id`) — async-search select against `/admin/api/evropat/addresses`. Required. Lists the addresses configured in the Addresses tab.

The merchant picks the PRIMARY sender address here; per-order overrides happen at waybill time.

Pickup keys: `address_id`.

### 4. Services / 5. Per-channel rate cards
Standard per-channel rate cards (address + office channels).

### 6. Geo zones / 7. Payment providers — standard.

### 8. Additional settings — two boxes (backend-driven)

#### Box 1 — `general_settings`
- **Payer of the courier service upon return** (`return_shipment`) — radio (sender / receiver / other).
- **Default weight for one item** (`default_weight`).
- **Default width / length / height** (mm).
- **Choose a content description** (`order_content`).

#### Box 2 — `parcel_and_waybill_settings`
- **Who pay the shipping cost** (`side`) — radio.
- **Enable cash on delivery** (`cd`) — switch.
- **Enable pos terminal payment for cash on delivery** (`allowPosTerminalPayment`) — switch; depends on `cd = 1`.
- **Payment of cash on delivery** (`cod_pay`) — select: `cash` (Cash) | `client_number` (By client number). Depends on `cd = 1`.
- **Client number** (`client_number`) — string; depends on `cod_pay = client_number`.
- **Insurance** (`insurance`) — switch.
- **Select a document that declares the value shipment value** (`insurance_document`) — select; depends on `insurance = 1`. Options: Invoice (only when store has invoicing enabled) / Receipt.
- **Money transfer** (`money_transfer`) — switch.
- **Verification with ID card** (`verification`) — switch.
- **View** (`allowShipmentCheck`) — switch (allow recipient to inspect package).
- **Notify the recipient via SMS / VIBER** (`notification`) — switch.
- **Fragile shipment** (`breakable`) — switch.
- **Back documents** (`returnReceipt`) — switch.
- **Accompanying documents** (`accompanyingDocuments`) — switch.

### 9. Submit-changes sticky footer.

## Addresses tab — full layout (`Addresses.vue` + `AddAddress.vue`)

Manages saved sender addresses (multi-warehouse / multi-pickup-point).

### List table
Columns: **Address name** (clickable, opens edit modal via `AddressName.vue`), **Primary Address** (Yes/No), **Actions** (trash).

The empty state (`#noResult` slot) renders the same **+ Add address** button.

### Add address modal (`AddAddress.vue`)
Triggered by **+ Add address** button. Right-side slide-in modal (size lg). Header: title + Cancel + Save.

Fields:
- **Address name** (`address.name`) — required.
- **Pickup** radio (`address.address.type`):
  - **Send from office**
  - **Send from address**
- **First and last name** (`address.address.name`) — required.
- **Company name** (`address.address.company`) — optional.
- **Phone number** (`address.address.phone`) — phone input, required.
- When pickup = office:
  - **Office** (`address.address.office`) — async-search select against `/admin/api/evropat/offices`. Required.
- When pickup = address:
  - **Select city** (`address.address.city`) — async-search select against `/admin/api/evropat/cities`. Required.
  - **Enter an address** (`address.address.address`) — text input. Required.

POST to Evropat's address endpoint on Save; success toast "Saved successfully".

## Business rules

Coverage, calculator modes and the open-before-paying rule are on [[apps-evropat]]; the per-channel rate-card fields are on [[shipping-calc-rate-card-fields]]. Bulk waybills use the app's address, otherwise the account's first ([[apps-bulk-print-waybills-request]]).

## Related

- [[apps-evropat]] — Evropat hub.
- [[shipping-calc-rate-card-fields]] — rate-card fields by type.
- [[apps-bulk-print-waybills-errors]] — the "no addresses created" message in bulk printing.
- [[orders-shipping-waybill]] — waybill flow.

## Open questions

None.
