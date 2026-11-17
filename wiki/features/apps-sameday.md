---
type: feature
nav_path: "Apps → Sameday"
route_name: apps.sameday.overview
route_path: /admin/shipping/sameday, /admin/shipping/sameday/settings, /admin/shipping/sameday/shipments, /admin/shipping/sameday/shipments-return
aliases: ["Sameday", "Sameday Courier", "Sameday Romania", "Sameday Hungary", "Sameday EasyBox", "Sameday First Mile", "Ще оставя пратката в автомат", "Sameday price sync", "Sameday return waybill", "Товарителница за връщане Sameday", "Създадена товарителница за връщане", "Неуспешна товарителница за връщане", "Sameday не създаде товарителница за връщане", "Sameday не върна нито един адрес за вземане", "Sameday return easybox", "Locker Return", "Crossborder Locker return", "Услуга за връщане"]
tags: [apps, shipping, courier, romania, bulgaria, hungary, locker, omniship]
plan_gates: []
created: 2026-05-22
updated: 2026-11-17
source_count: 8
---
# Sameday (Romanian / Bulgarian courier)

## Purpose

**Sameday** integration — Romania's dominant courier service, also serving Bulgaria. Sameday offers three delivery channels: **traditional courier delivery** (to home / office), **office pickup**, AND **EasyBox lockers** (self-service pickup network). The app provides real-time quotes, waybill generation, sender configuration, and EasyBox locker selection at checkout.

## Where to find it

Sidebar → Apps → install → **Sameday** OR direct routes. Sameday exposes FOUR sub-pages — note there is **no Payments tab** (different from Econt / DPD); pair-with-payment-provider configuration lives only inside Settings.

| Sub-page | Route name | Path |
|----------|------------|------|
| Overview | `apps.sameday.overview` | `/admin/shipping/sameday/` |
| Settings | `apps.sameday.settings` | `/admin/shipping/sameday/settings` |
| Shipments | `apps.sameday.shipments` | `/admin/shipping/sameday/shipments` |
| Shipments return | `apps.sameday.shipments-return` | `/admin/shipping/sameday/shipments-return` |

Shipments and Shipments-return share one screen; bulk-print offers A4/A6 format select.

## What the merchant can do here

- Enter Sameday API credentials and pick the country instance (Settings).
- Enable one or more delivery channels: **To address**, **To EasyBox locker**, **To office**.
- Configure package defaults, COD, insurance, and return-waybill behaviour.
- Generate outbound and return waybills; bulk-print labels.

**What the merchant CANNOT do here:**
- Use a single Sameday account across multiple countries simultaneously — each country (BG, RO, HU) needs its own credentials/contract; configure one country per install.
- Select a Sameday market other than Bulgaria, Romania or Hungary.
- Generate waybills outside Sameday's served countries.

## Settings & fields

### Credentials box (`CourierCredentialsSection.vue`)
- **Username** (`username`) — Sameday API username; required.
- **Password** (`password`) — masked; required.
- **Country** (`country`) — select with THREE options: `Bulgaria (bg)` | `Romania (ro)` | `Hungary (hu)` (Унгария). A connection saved without a country uses Sameday's Bulgarian service, and the select now shows **Bulgaria** for it.

The sign-in token is obtained, cached and refreshed automatically. A "Connect" button shows until validated; invalid credentials show "Invalid credentials" on all three fields. The country picker drives the API endpoint, the service list, the locker network and the account's currency (see Business rules).

### Services / rate cards
The standard Services tags box is conditionally HIDDEN for Sameday — service tiers are managed per-channel inside the calculator instead. Each channel (address / office / locker) has its own rate card opened via the pencil. A Sameday-specific extra, **Type of services** (`allowed_methods_{channel}`), is a multi-tag select against `/admin/api/sameday/services?type={channel}` that picks which service tiers (e.g., NextDay / SameDay / 2H Express) offer that channel. Free-shipping service follow-ups (city / intercity) are available.

Geo zones and Payment providers boxes are standard. Name & logo (Visualization) is standard. Sameday's Vue defines no custom sender editor — the sender is chosen via `default_address` below.

### Additional settings (Box 1 and Box 2)

Box 1 (`general_settings`: package defaults, **Submit product sizes**, sender address, package type, content description) and Box 2 (`parcel_and_waybill_settings`: COD, insurance, open before payment, **Create return waybill**). Defaults out of the box: sender pays; address channel on; Sameday-calculator (real-time API quote) pricing. Field by field: [[apps-sameday-additional-settings]].

## Business rules

- **EasyBox is Sameday's locker network.** When enabled, customers pick a specific locker at checkout, as ONE of multiple Sameday options. A locker takes up to 20 kg in compartments of 10 / 20 / 39 × 44.5 × 47 cm and is offered only when the cart fits: [[shipping-provider-mech-locker-fit]].
- **PUDO points use the "to office" channel.** A location id under 500000 is an easybox locker, 500000 and above a PUDO point. Services at checkout and in the waybill: address uses `allowed_methods_address`, easybox `allowed_methods_locker`, PUDO the PUDO services in `allowed_methods_office`, falling back to the locker list until one is configured. The "to office" **Type of services** picker lists PUDO delivery services only.
- **Ship from a locker (First Mile).** The waybill modal offers *"I'll leave the parcel in a locker"* / *"Ще оставя пратката в автомат"* for every delivery type. Switching it on shows **Select locker** / **Изберете автомат**, a search of Sameday's points, and a point is then required (*"When First Mile is enabled, please choose a pickup point."*). The waybill names that point as the drop-off and adds Sameday's PDO service option (its commercial terms: verify with Sameday). It is chosen per waybill; the settings have no such switch.
- **"Open before paying" requires sender-pays.** Per the help text: *"The option Open before paying can only be used if the payer of the shipment is the SENDER."* On receiver-pays COD it is silently disabled regardless of the toggle.
- **COD supported per country**, synced via [[orders-sync-cod]]. The platform caps COD at 10000 BGN per order **only when the store currency is `BGN`** (or at the merchant's lower COD maximum). With EUR or RON there is no platform-side cap; Sameday's own limits apply.
- **Currency, quote contents, price sync, automatic waybills and payer:** [[apps-sameday-waybill-price]] (incl. RON amounts for a Romanian recipient, and Sameday's COD fee dropping when the customer switches to online payment).
- **Return waybills** (return service by the order's country, the drop-off easybox, a refused return cancelling the outbound waybill): [[apps-sameday-return-waybill]].
- **Services and cross-border.** The service list is what Sameday's API returns for the account; names like *"Crossborder HD 24H"* are Sameday's, and cross-border use depends on the merchant's Sameday contract (no quote when not covered).
- **Live service.** Quotes and waybills go to Sameday's production service for the country chosen (Bulgaria, Romania or Hungary).

## Per-channel delivery pricing

Each of the **3** channels (address, office, locker) is a separate rate card with its own toggle (`to_address` / `to_office` / `to_locker`) and a **Delivery price calculation** type:

- `calculator` — the real-time Sameday quote.
- `calculator_fixed` — the quote **plus** the **Parcel processing Fee**.
- `free` — the quote, but **free at or above** the **Minimum Order Value for Free Delivery**; adds **Free Delivery Service within the City** and **Intercity** selects.
- `fixed_price` / `fixed_weight` / `price_and_weight` — **Fixed value** tables by cart subtotal, total weight, or both; the quote is ignored.

Calculator types also have an optional **Fallback price** table; every type adds a **per-category** sub-table. Full mechanics: [[shipping-calc-rate-card-fields]] and [[shipping-calc-rate-models]].

## Aspect pages

- [[apps-sameday-additional-settings]] — Additional settings Box 1 and Box 2 field by field.
- [[apps-sameday-waybill-price]] — currency conversion, what the quote includes, the waybill price sync, automatic waybills and the payer.
- [[apps-sameday-return-waybill]] — return service by order country, the drop-off easybox, and refused returns.

## Related

- [[shipping-calc-rate-models]] — rate-table semantics (an empty upper bound means no upper limit).
- [[apps]] — App Store.
- [[apps-cargus]] — sister Romanian courier (often installed alongside; address-only).
- [[apps-boxnow]] — sister locker provider (locker-only; Sameday EasyBox is one option among many).
- [[shipping]] — shipping providers landing.
- [[orders-shipping-waybill]] — waybill generation flow.
- [[orders-sync-cod]] — COD payment sync.
- [[settings-payment-providers]] — COD configuration.
- [[shipping-provider-mechanism]] — common shipping (OmniShip) pattern.
- [[orders-history-action-codes]] — the return waybill entry (code 66) on the order history.
- [[apps-bulk-print-waybills]] — Sameday waybills issued in bulk, with the values of this form.

## Open questions

None.
