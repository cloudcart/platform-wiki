---
type: feature
nav_path: "Apps → BoxNow"
route_name: apps.boxnow.overview
route_path: /admin/shipping/boxnow, /admin/shipping/boxnow/settings, /admin/shipping/boxnow/shipments, /admin/shipping/boxnow/shipments-return
aliases: ["BoxNow", "Box Now", "BoxNow locker", "Locker delivery", "Activate cash on delivery", "Активиране на наложен платеж", "lockers not showing at checkout", "локърите не се показват", "BoxNow not appearing at checkout", "why must COD be enabled for lockers"]
tags: [apps, shipping, locker, multi-country, omniship]
plan_gates: []
created: 2026-05-22
updated: 2026-12-11
source_count: 5
---
# BoxNow (locker shipping)

## Purpose

**BoxNow** is a **locker-only** delivery network operating across multiple countries (Bulgaria, Romania, Greece, Cyprus, Croatia, and others). Unlike traditional couriers ([[apps-econt|Econt]], [[apps-dpdbulgaria-speedy|Speedy]]), BoxNow does NOT deliver to home addresses — packages are deposited in self-service lockers, and the customer picks up using a code BoxNow sends by SMS.

Through the platform, BoxNow handles locker selection at checkout (the customer picks a specific locker), waybill generation, and parcel tracking. A defining UX trait: in [[orders-address-edit]] the "To address" shipping method is **hidden** for BoxNow — only "To locker" is offered.
## Where to find it

Sidebar → **Apps** → install → **BoxNow**, or via direct routes. Four sub-pages, no Addresses tab (the locker network is BoxNow-side) and no Payments tab (see Business rules):

| Sub-page | Route name |
|----------|------------|
| Overview | `apps.boxnow.overview` |
| Settings | `apps.boxnow.settings` (`/admin/shipping/boxnow/settings`) |
| Shipments | `apps.boxnow.shipments` |
| Shipments return | `apps.boxnow.shipments-return` |

## What the merchant can do here

- **Configure credentials** and connect to BoxNow's API (Settings).
- **Pick a pricing model** and rate card (locker channel only).
- **Choose the sender locker** for each waybill, from the pickup lockers on the BoxNow account.
- **Generate waybills** (creates the BoxNow shipment, returns a tracking number).
- **Print labels** in bulk (A4 / A6).
- **Issue return shipments** via the Shipments return sub-page (merchant-initiated; the customer drops the parcel in a BoxNow locker).

The merchant **cannot**: deliver to home addresses (locker-only by design); use BoxNow without an active contract in the operation country; override locker availability (if the chosen locker is full, BoxNow may reject — pick another); or get a live price from BoxNow (there is no calculator).

## Settings & fields

The Settings page uses the shared shipping form with BoxNow-specific boxes:

**1. Credentials** (`CourierCredentialsSection.vue`) — all three issued by BoxNow on contract signing, all required for every API call:
- **Client ID** (`client_id`).
- **Client secret** (`client_secret`) — stored encrypted; displayed as a plain input in this Vue (not UI-masked).
- **Partner ID** (`partner_id`).

A **Connect** button validates the credentials against BoxNow's API; "Invalid credentials" shows inline on failure.

**2. Name & logo** (Visualization). **3. Sender data** (`SenderDataSection.vue`) — three fields only (BoxNow does not expose a full sender address; the pickup point comes from its API): **Sender name** (`sender_name`), **Sender Phone** (`sender_phone`), **Sender Email** (`sender_email`).

**4–5. Services / rate cards** — BoxNow supports only the **locker** channel, so a single rate card. **6. Geo zones** + **7. Payment providers** — standard.

**Pricing models** — pick ONE. BoxNow has no calculator: at checkout the platform asks **BoxNow for no price**, so a table row is the price (no `calculator` / `calculator_fixed` / `free`, no fallback table): `fixed_price` (rows by order subtotal), `fixed_weight` (rows by weight) or `price_and_weight` (both). The app's own names are „Фиксирана стойност по цена / по тегло / по цена и тегло без BOX NOW калкулатор“ ("Fixed price / Fixed weight value / Fixed value by price and weight without BOX NOW calculator"); the Settings screen's option texts come from the admin's translations (verify on screen). Field reference: [[shipping-calc-rate-card-fields]].

> **Rate-table rules** (both bounds inclusive, a blank `до` / `to` = no upper limit, cheapest overlapping row wins, no matching row = BOX NOW not offered, per-category rows price the whole parcel): [[apps-boxnow-checkout-availability]].

**Waybill form.** Generating a waybill opens a form on the order with: **Sender locker** (a list of the account's pickup lockers, fetched live from BoxNow; it opens on the locker used before for that order, otherwise the first), the delivery locker, **Package type** (**Small** / **Medium** / **Large**), **Weight**, **Description of the shipment**, and **Edit the amount for cash on delivery** with **Cash on delivery amount**. Bulk generation ([[apps-bulk-print]]) uses the account's first pickup locker; an account with none stops it with *"Please select a Boxnow sender locker."* (*"Моля, изберете Boxnow автомат за изпращане."*).

**Shipments** and **Shipments return** are the shared courier shipment lists, the same screen as described in [[econt-shipments]]: fulfilled BoxNow orders, and return vouchers, with date filters and label printing.

**8. Additional settings** — two backend-driven `SettingsBox` panels:

- Box 1 `general_settings` (inline edit): **Choose a content description** (`order_content` — Product name / SKU / barcode), **Enable cash on delivery** (`cd` — switch), **Default weight for one item** (`default_weight`).
- Box 2 `return_settings` (inline edit, BoxNow-specific): **Allow return of shipment** (`allowReturn` — switch). When `allowReturn = 1`, six fields appear — **Name** (`name`, required), **Select country** (`country`, from the platform country list), **Postal code** (`postalCode`), **Address** (`addressLine1`), **Additional address information** (`addressLine2`), **Note** (`note`). This defines where returned parcels are picked up from — distinct from the sender pickup point.

**9. Submit-changes** sticky footer.

## Business rules

- **Locker-only design.** BoxNow does not operate home delivery, so the "To address" radio is hidden in [[orders-address-edit]] for both merchant and customer — only a locker can be selected.
- **No platform-side country restrictions.** Which markets a merchant ships to is decided entirely by their BoxNow contract plus what the lockers API returns — not by CloudCart. BoxNow does not expose detailed city/country APIs; locker selection is via the lockers API.
- **Lockers, COD and checkout availability.** Locker selection and fit (up to 20 kg), the locker list and its refresh, real-time locker capacity, and the COD gates (contract, `cd` toggle, cap, no Payments tab, COD-only store): [[apps-boxnow-checkout-availability]].
- **The sender pays** for every BoxNow shipment; the waybill has no payer choice.
- **No open-before-pay option.** The BoxNow settings and waybill form carry no "Open before paying" choice.
- **Default weight for one item** (100 g unless changed) counts for every unit with no weight, both in the checkout weight lookup of the rate table and in the waybill's weight.
- **Side effects.** Saving settings validates credentials against BoxNow's API; waybill generation calls the API to create the shipment record (returns a tracking number; BoxNow then SMSes the customer's pickup code). Removing the waybill from the order ([[waybill-remove-void]]) sends BoxNow a cancel request for that shipment. Standard apps permission scope applies.
- **No COD payment sync.** BoxNow reports no cash-on-delivery collections back, so a BoxNow COD order is not marked paid automatically; its payment status is changed by hand. The payout of collected cash runs under the merchant's BoxNow contract.

## Aspect pages

- [[apps-boxnow-checkout-availability]] — why BoxNow is or isn't offered at checkout: rate-table rules, locker selection / fit / list / capacity, and the COD gates incl. the `cd` toggle in a COD-only store.

## Related

- [[apps]] — App Store hub.
- [[shipping]] — shipping providers landing.
- [[orders-shipping-waybill]] — per-order waybill flow (BoxNow's locker-only specifics).
- [[orders-address-edit]] — shipping method picker (BoxNow hides "To address").
- [[apps-econt]] — sister Bulgarian courier (home + office + Econtomat).
- [[apps-dpdbulgaria-speedy|Speedy]] — sister Bulgarian courier; Speedy Box lockers are one of several options (not locker-only).
- [[settings-payment-providers]] — COD configuration.
- [[settings-geo-zones]] — geo-zone filtering (BoxNow available only in served countries).
- [[orders-sync-cod]] — COD sync on carriers that report collections (not BoxNow).

## Open questions

None.
