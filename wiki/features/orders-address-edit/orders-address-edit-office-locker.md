---
type: feature
nav_path: "Orders → Order details → Address → Office / Locker"
route_name: admin.orders.address.office.edit
route_path: /admin/orders/address/shipping/{order_id}/edit (office radio) + /admin/orders/address/office/{order_id}
aliases: ["Office pickup", "Locker pickup", "Courier office", "Parcel locker", "BoxNow locker", "Econt office", "Speedy depot", "EuShipment external_id", "Shipping method radio"]
tags: [orders, address, office, locker, courier, shipping]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[orders-address-edit]]. See the hub for related aspects (flows, form fields, propagation, side effects).

# Order address — Office / Locker selection

## Purpose

Swapping an order's shipping destination between a home address, a courier office and a parcel locker: the radio row, the picker, and the BoxNow and EuShipment specifics.

## Where to find it

Office / locker selection is reached through **Panel A's shipping-method radio row**: when the merchant opens Edit shipping address ([[orders-address-edit-flows]]), the top of the form has up to three radios (Address / Office / Locker), and picking Office or Locker switches the form to the picker mode. The waybill form of a courier with offices opens the same pickup panel ([[orders-details-addresses-edit-panel]]). The separate Office panel (Panel C, `admin.orders.address.office.edit`) has no link on the order page.

Office / Locker is **shipping-only**. Billing addresses have no concept of courier office.

## What the merchant can do here

### Shipping-method radio row (Panel A)

When the order's courier registers an `apps.<courier>.offices` and / or `apps.<courier>.lockers` route, the Edit form shows up to three radios at the top:

| Radio | Label | Visible when | Selected when |
|-------|-------|--------------|---------------|
| **address** | "Delivery to address" (*Доставка до адрес*) | All couriers EXCEPT BoxNow | The order has no office linkage. |
| **office** | "Delivery to office" (*Доставка до офис*) | Courier registers `apps.<courier>.offices` | The order has an office linkage AND it is NOT a locker. |
| **locker** | "Ship to locker" (*Доставка до автомат*) | Courier registers `apps.<courier>.lockers` | The order has an office linkage AND it is flagged as a locker. |

For couriers without any office / locker support, the radio row doesn't render at all and the form is plain address.

### Picking a radio

- Picking **address** swaps the form's action back to the standard `admin.orders.address.shipping.edit` route, shows the standard address-fields block, and hides the office / locker blocks.
- Picking **office** swaps the form's action to `apps.<courier>.changePickup?type=office&provider_id=<id>`, shows the office picker + recipient name + phone, and hides the other blocks.
- Picking **locker** swaps the form's action to `apps.<courier>.changePickup?type=locker&provider_id=<id>`, shows the locker picker + recipient name + phone, and hides the other blocks.

### Picker behaviour (live, per-courier)

The picker is a Select2 AJAX-loaded dropdown:

- Each query goes through the courier app's `apps.<courier>.offices` / `apps.<courier>.lockers` autocomplete route, which searches the platform's stored copy of the courier's points (see Business rules).
- Each option shows: office / locker name, full address, working hours (when the courier returns them).
- Placeholders read *"Изберете офис"* / *"Изберете автомат"* in every admin language.
- After picking, the platform sets a hidden "office name" input and the form is ready to save.

## Settings & fields

### Picker fields

See [[orders-address-edit-form-fields]] for the Office / Locker picker field block (Office name, First name, Last name, Phone).

### Courier integration prerequisites

The radio options are visibility-gated by route registration:

- The courier app must register `apps.<courier>.offices` for the Office radio to appear.
- The courier app must register `apps.<courier>.lockers` for the Locker radio to appear.

Without the courier app installed (or with the relevant route not registered), the merchant only sees the standard Address option.

Courier apps that register both routes, so an order shows Office and Locker: DPD Bulgaria (Speedy), Econt, Sameday, GLS, DPD Romania, EuShipment, MPL, Next Level, Pigeon Express. Office only: ACS Courier, Cargus, DHL Express, ELS Logistic, Evropat, FAN Courier, Rapido, SendCloud. Locker only: BoxNow, D Express.

### EuShipment `external_id` extraction

The EuShipment courier integration is special — the form parses the integration string in the `eushipment_<id>` format and extracts the `<id>` as `external_id`, which is then passed as a query parameter on the picker AJAX call. This routes the office / locker list to the correct sub-courier within EuShipment's aggregator-style integration.

### BoxNow special handling

BoxNow is locker-only. The address radio is hidden. The merchant cannot ship a BoxNow order to a home address — the only valid choice is a locker.

## Business rules

### Shipping method switch re-quotes the delivery

Changing Address / Office / Locker re-quotes the delivery ([[orders-address-edit-side-effects]]). An order with a waybill is fulfilled, so its address controls are hidden until the waybill is removed on [[orders-shipping-waybill]].

### Office / locker list comes from the platform's daily copy

The courier app's office / locker autocomplete searches the platform's own copy of the courier's offices and lockers, which is synced from the courier once a day, and on most couriers a search is cached for up to a day. A point the courier opened or closed since can take up to that long to appear or disappear in the dropdown. Sync and cache: [[shipping-provider-mech-pickup-points-stale]].

### Panel C is a thin wrapper with no link

Panel C (`admin.orders.address.office.edit`) re-uses the standard address form, not a dedicated office picker, and the order page shows no link to it; office picking is done through Panel A's Office radio.

### Office address overwrites the home address

When the merchant picks a different office or locker and saves, the order's country, city and postal code are filled from the courier's record of that point (the postal code is the city's). A courier record without a city leaves the order's city empty; picking the same point again does not refresh these fields. The original home address on the order is gone: switching back to **Delivery to address** needs it re-typed, or **Change** to pull a saved one.

### Delivery to address clears the office link

Saving with **Delivery to address** removes the office / locker from the order's shipping address and re-quotes the delivery. Couriers that verify addresses check it with the courier on this save ([[orders-address-edit-side-effects]]).

### Shipping address swap re-applies courier mapping

When the merchant uses Change (Panel B) to swap shipping addresses, the platform also re-applies courier-specific country / city mapping. So if the merchant has both an Econt-mapped and a Speedy-mapped version of a city saved on the customer's profile, the swap picks the mapping matching the order's current courier integration. The quarter field is always wiped on swap to force re-resolution.

## Related

- [[orders-address-edit]] — hub.
- [[orders-address-edit-flows]] — Office / Locker entry-point matrix.
- [[orders-address-edit-form-fields]] — picker field inventory.
- [[orders-address-edit-side-effects]] — what happens on save (courier re-quote, waybill warning).
- [[orders-shipping-waybill]] — must void manually before changing shipping method.
- [[apps]] — courier integrations register the relevant routes.

## Open questions

- **Verify** — does the Office / Locker picker support search by postal code on every courier, or only Econt? The placeholder text suggests city / area search by name only.
- **Verify** — when EuShipment routes to a sub-courier that itself has no `external_id` (legacy integration), does the picker fall back to the parent EuShipment list, or fail silently?
