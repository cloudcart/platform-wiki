---
type: feature
nav_path: "Apps → Econt → Settings"
route_name: apps.econt.settings
route_path: /admin/shipping/econt/settings
aliases: ["Econt Settings", "Econt configuration", "Настройки Еконт", "Fixed text for the shipment content", "Use the fixed text in the inventory too", "Econt fixed content", "Econt съдържание на пратката фиксиран текст"]
tags: [apps, shipping, courier, bulgaria, omniship, econt, settings]
plan_gates: []
created: 2026-06-10
updated: 2026-11-17
source_count: 5
---

> Part of [[apps-econt]]. See the hub for the other aspects (addresses, shipments, waybill mapping, pallet, COD / insurance, coverage / caches).

# Econt — Settings tab

## Purpose

The Settings tab connects the store to the merchant's Econt courier contract and configures per-channel rules, calculator, communication options, and pallet preferences across ten sections. Nothing auto-saves — a sticky **Save changes** / **Discard** bar appears whenever a setting changes.

## Where to find it

Sidebar → Apps → install → **Econt** → **Settings** tab.

Route: `apps.econt.settings` at `/admin/shipping/econt/settings`.

## What the merchant can do here

- Enter / validate Econt API credentials.
- Pick active delivery channels (address / office / locker).
- Per channel, use a real-time calculator or fixed-price / fixed-weight / combined tariffs.
- Toggle geo zones offered and payment providers that combine with Econt.
- Set general (weight / dimensions / content), parcel / waybill (COD + payouts), and communication (SMS, acknowledgments) preferences.
- Enable pallet shipment with category / weight triggers.

## Settings & fields

### 1. Credentials box (top of page)
- **Username** (`settings.username`) — required.
- **Password** (`settings.password`) — required, masked.
- Pencil icon (top-right) toggles inline edit mode.
- Before validation, a **Connect** button (bottom-right) validates the session against Econt; on success the form unlocks (slides open).
- The saved view shows a summary only.

### 2. Name & logo box ("Visualization")
- **Name** (`provider.name`) — customer-visible label ("Econt", or rebranded e.g. "Доставка с куриер"). Free text.
- **Logo** — upload a custom image replacing the default Econt icon; "Restore default" exists.

### 3. Sender data box ("pickup") — DISABLED FOR ECONT (does NOT appear on this tab)

> ⚠️ Unlike other couriers, Econt shows **no** "Данни на подателя / Начин на вземане" block here. The sender pickup is set **only** in the [[econt-addresses-tab|Addresses tab]].

### 4. Services box (Allowed methods)
- Multi-select tags input (`settings.allowed_methods`), populated from Econt's service-tier list.

### 5. "Service type to {address|office|locker}" cards — one per channel
- One card per supported channel (`address`, `office`, `locker`), each with an active/inactive badge + pencil → full-screen "Service type to {channel}" modal:
  - **Top toggle** — `to_{channel}` ON/OFF. Mutex guard: turning a channel OFF while no others are active flips another ON automatically (at least one always active).
  - **Delivery Price Calculation for {channel}** select — required; **five** options (Econt has **no** `calculator_fixed` / handling-fee option, unlike most other couriers):
    - `calculator` — Econt real-time calculator (no extra field).
    - `free` — calculator + free shipping: free when the cart total before shipping (subtotal minus discounts, plus taxes counted before shipping) is **at or above** "Minimum Order Value for Free Delivery"; an empty value makes it always free.
    - `fixed_price` — fixed per cart subtotal tier.
    - `fixed_weight` — fixed per weight tier.
    - `price_and_weight` — combined cart total + weight matrix.
  - **Fallback price for {channel} delivery** switch — for calculator / free; ON exposes fallback tiers used when the API returns no quote.
  - **Set different pricing conditions for products in category/ies for {channel} delivery** switch — ON exposes a category-filtered rate table.
  - `fixed_price` / `fixed_weight` / `price_and_weight` each show a flat rate-row table. The shared field-by-type reference is on [[shipping-calc-rate-card-fields]].

### 6. Geo zones box (per-zone enable)
- Lists the merchant's geo zones with toggles to allow/block Econt per zone.

### 7. Payment providers box
- Lists each store payment provider with a "combine with Econt" toggle. Drives Sync-COD; see [[econt-cod-insurance]] for the `sync_payments` plan-feature gate.

### 8. Additional settings — three inline-edit sub-boxes

Box 1 general settings (payer, default weight / dimensions, offices countries, content description, fixed shipment-content text, the опис switches incl. the department agreement and two tax groups, multi-package), Box 2 parcel & waybill settings (COD, agreement, client number, payout, declared value, `sync_payments`, payment after receiving / testing) and Box 3 communication settings (SMS, invoice before COD, acknowledgments): [[econt-settings-additional]].

### 9. Pallet box (Econt-specific)

Display shows the dimensions summary; pencil opens a slide-down editor. The eligibility decision tree + 60 cm minimum + default 60×60×60 cm dimensions live on [[econt-pallet]]; editor fields:

- **Pallet shipment** master switch.
- **Pallet dimensions** (only when switch ON): **Length (cm)**, **Height (cm)**, **Width (cm)** — each required, min 60.
- **Apply pallet shipping on** (with **AND** divider between):
  - Alert: *"You can select categories, if you do not select categories, the 'pallet shipment' type will be applied to each shipment."*
  - **Categories** — multi-tag select against the merchant's categories.
  - **Minimum weight** — integer kg (no decimals).

### 10. Submit-changes sticky footer

A sticky bottom bar with **Save changes** / **Discard** appears on any change — the only place to commit settings; nothing auto-saves.

## Business rules

- **Credentials gate the form.** Until **Connect** validates against Econt, the form is locked.
- **At least one channel always active.** Turning a channel OFF while no other is active flips another ON automatically.
- **Sender data is in Addresses, not Settings.** See section 3 and [[econt-addresses-tab]] for the Econt pickup point.
- **Rate tables (`fixed_price`, `fixed_weight`, `price_and_weight`).** Rows are per channel, both bounds inclusive, an empty upper bound open. With the category switch on, the cheapest row matching the cart and one of its products' categories wins; otherwise the cheapest general row. The two are not added up, and a category table with no matching row falls back to the general rows. When no row matches, that channel's Econt method is not offered for the cart (exact checkout message: verify).
- **`dc` ↔ `dc_cp` and `pay_after_accept` ↔ `pay_after_test` are pairwise mutex.** Only one of each pair can be ON.
- **`sync_payments` is plan-feature gated** (`SHIPPING_PAYMENT_SYNC`) — see [[econt-cod-insurance]] for COD rules and the 10000 BGN cap.

## Aspect pages

- [[econt-settings-additional]] — section 8 field by field: general, parcel & waybill and communication boxes, incl. the fixed shipment-content text and the опис switches.

## Related

- [[apps-econt]] — hub (links to the sibling aspects: addresses, COD / insurance, pallet).
- [[settings-payment-providers]] — providers listed in section 7.
- [[settings-boxes]] — package dimensions feed the calculator inputs.
- [[orders-shipping-waybill]] — where waybills are generated per order.

## Open questions

The open item on the Bulgarian labels of the fixed-text switches moved with section 8 to [[econt-settings-additional]].
