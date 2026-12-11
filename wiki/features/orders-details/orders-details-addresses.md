---
type: feature
nav_path: "Orders → Details → Addresses"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Order addresses", "Order shipping address", "Order billing address", "Address edit on order", "Office pickup", "Locker pickup", "Choose existing address"]
tags: [orders, order-details, addresses, shipping-address, billing-address, pickup]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[orders-details]]. See the hub for the other aspects (header, products, payment, shipping, history, actions, known issues).

# Order details — Addresses

## Purpose

The shipping + billing address blocks in the right-hand sidebar of the order details page. The merchant can view both addresses, edit either (with a multi-mode panel that switches between plain address, courier office pickup, and parcel-locker pickup), swap to a different saved address from the customer's profile, or add an address from scratch when the order has none.

This page documents the SIDEBAR SECTION as it appears on order details. The full field-by-field edit flow is on [[orders-address-edit]].

## Where to find it

Sidebar of `/admin/orders/details/<order_id>`, under the **Customer** card. The **Shipping address** (*Адрес за доставка*) block sits above the **Billing address** (*Адрес за фактуриране*) block; each has its own pencil-icon (edit), a **Change address** (*Промени адрес*) link under a filled address, and, when empty, an **Add address** (*Добави адрес*) button with a **Choose existing address** (*Избери съществуващ*) link. The two links show when the customer has at least one saved address of that type.

## Aspect pages

- [[orders-details-addresses-edit-panel]] — the pencil-icon edit panel: plain-address vs office / locker mode, radio-driven submit switching, required pickup fields.

## What the merchant can do here

### View

Each address block shows the full address as a multi-line snippet: first name + last name + phone + country + city + zip + street + (for couriers that support it) office or locker name.

When the **Customer** card has a Google Maps API key configured (set on [[settings-cart]]), a small Google Maps thumbnail of the shipping address (or billing, for digital-only orders) appears in the customer card.

For an order placed by a **registered customer**, the Customer card also shows that customer's **lifetime stats** — total spend (`orders_total_price`), total order count, completed-order count, and income — plus the customer's [[customers-custom-groups|customer group]]. It's a quick "who is this buyer" summary (returning high-value customer vs first-timer) read from the customer record; guest orders (no `customer_id`) show no stats block.

### Edit (pencil icon)

Opens a slide-in side-panel when the address type is still editable (gates below). Most carriers get a plain-address form with an **Update address in customer's profile** checkbox; couriers with office / locker pickup add **To address** / **To office** / **To locker** radios that swap the form body and its submit target. Full panel description: [[orders-details-addresses-edit-panel]].

### Choose existing address (swap)

Visible when the customer has ≥1 saved address of that type. Opens a slide-in panel with a single field:

- **Customer address** — select dropdown (`customer_address_id`). Options come from the customer's saved addresses, each formatted as a single-line snippet.

POSTs to `admin.orders.address.{shipping|billing}.change`.

### Add address (when no address yet)

Visible only when the order has no address of that type. Opens a slide-in panel (medium width) with the **same form** as the plain-address edit mode, including the **Update address in profile** checkbox.

## Settings & fields

The address blocks read from the order's shipping- and billing-address snapshots. The form fields are documented in detail on [[orders-address-edit]] and re-use the customer-address form (see [[customers-details]] for the parent customer profile).

The Google Maps thumbnail is gated on a Google Maps API key set in [[settings-cart]] — without it, the thumbnail is hidden but the addresses themselves still display normally.

## Business rules

### Address change does NOT propagate by default

For a **shipping** address, saving updates only the order unless **Update address in customer's profile** (`update_address_in_profile`, default OFF) is ticked. A **billing** edit ignores that checkbox: it always updates the customer's saved billing address it came from, and adding a billing address also adds it to the customer's saved billing addresses ([[orders-address-edit-propagation]]).

This is the same toggle exposed on Add-address. The merchant should expect that, by default, addresses on the order DRIFT from the customer's profile after an edit. See [[orders-details-known-issues]].

### Billing and shipping are gated DIFFERENTLY — an invoice blocks only billing

This is the single most misread rule on the page. The pencil / **Choose existing address** / **Add address** controls are hidden per address type, and the two types do **not** use the same condition:

| Address | Editing is blocked when |
|---|---|
| **Billing** | an **invoice number** exists on the order, **OR** the order status is `completed`, **OR** the order is fulfilled. |
| **Shipping** | the order status is `completed`, **OR** the order is fulfilled. **An invoice number does NOT block it.** |

So on a `paid`, invoiced, not-yet-fulfilled order the merchant **can still fix the shipping address** (a wrong street, a wrong courier office) but **cannot** touch the billing address — the billing address is what the issued invoice was made out to, so it is frozen with it. That asymmetry is deliberate, not a bug.

Being `paid` on its own no longer freezes the billing address — only the invoice, `completed`, or fulfilment does. And note that with default invoicing settings the invoice number is issued automatically as soon as the order becomes `paid` / `completed` / fulfilled, so in practice most paid orders have a locked billing address anyway (see [[orders-details]]).

The **line-item** editing gate and the **customer-info** gate are different again — see [[orders-details-products]] and [[orders-details-actions]].

### Pickup-mode form rules

In office / locker mode the radio rewrites the form's submit target and makes first name, last name and phone required — see [[orders-details-addresses-edit-panel]].

### Fully-digital orders may show no shipping address

When **every** line on the order is digital AND the store's `checkout_digital_shipping` setting is off, the order has no shipping address block — there is nothing to ship, so the platform drops the shipping-address relation and the customer card falls back to the **billing** address (and its map thumbnail). A mixed order (at least one physical line) keeps the shipping address.

## Related

- [[orders-details]] — hub (side-by-side comparison of the three edit gates).
- [[orders-address-edit]] — canonical address-edit detail page.
- [[orders-details-products]] — the line-item edit gate (invoice-first).
- [[orders-details-actions]] — the customer-info edit gate (`pending` / `paid` / `disputed`).
- [[customers-details]] — parent customer profile (`update_address_in_profile` writes here).
- [[customers-details-shipping-addresses]] / [[customers-details-billing-addresses]] — the customer's saved-address lists surfaced by **Choose existing address**.
- [[settings-cart]] — Google Maps API key for the sidebar address thumbnail.
- [[shipping]] — shipping integrations + the office / locker autocomplete endpoints.
- [[apps-econt]] / [[apps-dpdbulgaria-speedy|Speedy]] / [[apps-eushipment]] / [[apps-boxnow]] / [[apps-sameday]] — couriers with office / locker pickup modes.

## Open questions

None.
