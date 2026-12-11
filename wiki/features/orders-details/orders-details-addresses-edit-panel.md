---
type: feature
nav_path: "Orders → Details → Addresses → Edit panel"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Address edit on order", "Order address edit panel", "Office pickup", "Locker pickup", "Delivery to address", "Delivery to office", "Ship to locker", "Доставка до адрес", "Доставка до офис", "Доставка до автомат", "Обнови в профила", "Промяна на офиса на куриера", "Update address in customer's profile"]
tags: [orders, order-details, addresses, shipping-address, billing-address, pickup]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 4
---

> Part of [[orders-details]]. Aspect of [[orders-details-addresses]] (the sidebar address blocks and their edit gates).

# Order details — Address edit panel

## Purpose

The slide-in panel the pencil icon opens on a shipping or billing address block of the order details page: the plain-address layout most carriers get, the office / locker layout for couriers with pickup points, how the radio choice switches where the form submits, and which fields become required in pickup mode.

## Where to find it

Sidebar of `/admin/orders/details/<order_id>`, under the **Customer** card → pencil icon on the shipping or billing address block. The full field-by-field edit flow is on [[orders-address-edit]].

## What the merchant can do here

### Edit (pencil icon)

Opens a slide-in side-panel (medium width) when the address type is still editable (the gates differ for billing vs shipping — see Business rules). Two layouts depending on whether the order's shipping integration exposes office / locker pickup:

**Plain-address mode** (most carriers):

- Full address form (re-uses the customer-address form template): first name, last name, phone (with international phone validation), country, city (with geo-zone autocomplete), zip, street, etc.
- **Update in profile** (*Обнови в профила*) checkbox (`update_address_in_profile`) — on a shipping address, when ON the address is also written to the customer's saved addresses (default OFF). The billing form shows it too, but a billing save always updates the linked saved billing address ([[orders-address-edit-propagation]]).

**Office / locker mode** (Econt, Speedy, SameDay, EuShipment, BoxNow, etc.):

- Three radio buttons at the top: **Delivery to address** (*Доставка до адрес*) / **Delivery to office** (*Доставка до офис*) / **Ship to locker** (*Доставка до автомат*) — BoxNow shows only the locker one.
- Switching the radio swaps the form body between three blocks:
  - **Address block** — full address form.
  - **Office block** — office picker (autocomplete from `apps.<integration>.offices`) + first name, last name, phone (all required).
  - **Locker block** — locker picker (autocomplete from `apps.<integration>.lockers`) + first name, last name, phone (all required).
- Switching the radio also dynamically REWRITES the form's POST action URL to point at the integration's `changePickup` endpoint instead of the standard address-change endpoint.

On success: reloads `#order_shipping_address` (or `#order_billing_address`), `#order_summary`, `#order_history`. Full field catalogue: [[orders-address-edit]].

### Changing the pickup point from the waybill form

The waybill form of a courier with offices (DPD Bulgaria (Speedy), Econt and others) carries its own buttons that open the same pickup panel: on an office order **Change to delivery to address** (*Промени на доставка до адрес на клиент*), **Change Provider Office** (*Промяна на офиса на куриера*) and **Change delivery to machine** (*Промени на доставка до автомат на куриер*); on an address order, the office and locker ones the courier's settings allow.

## Settings & fields

The form re-uses the customer-address form (see [[customers-details]] for the parent customer profile); field detail on [[orders-address-edit]]. Whether the pencil is shown at all depends on the billing / shipping edit gates on [[orders-details-addresses]].

## Business rules

### Address-edit form — radio-driven URL switching

When the shipping integration exposes office / locker pickup, switching the radio at the top of the edit panel REWRITES the form's POST action URL on the fly:

- **Delivery to address** → `admin.orders.address.shipping.edit` (standard endpoint).
- **Delivery to office** → `apps.<integration>.changePickup?type=office`.
- **Ship to locker** → `apps.<integration>.changePickup?type=locker`.

So the SAME form submits to different backend endpoints depending on the radio choice. Office / locker submissions also expose **required** first-name / last-name / phone fields that aren't required when editing a plain address.

### Office / locker fields are required when in pickup mode

Switching the radio to **Office** or **Locker** turns first-name, last-name, and phone into REQUIRED fields. The plain-address mode allows partial entries; office / locker mode does not.

## Related

- [[orders-details]] — hub.
- [[orders-details-addresses]] — the address blocks, swap / add, and the billing vs shipping edit gates.
- [[orders-address-edit]] — canonical address-edit detail page.
- [[orders-address-edit-office-locker]] — courier-specific office / locker picker behaviour.
- [[customers-details]] — parent customer profile (`update_address_in_profile` writes here).
- [[shipping]] — shipping integrations + the office / locker autocomplete endpoints.
- [[apps-econt]] / [[apps-dpdbulgaria-speedy|Speedy]] / [[apps-eushipment]] / [[apps-boxnow]] / [[apps-sameday]] — couriers with office / locker pickup modes.

## Open questions

None.
