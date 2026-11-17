---
type: feature
nav_path: "Apps → Sendcloud"
route_name: apps.sendcloud.overview
route_path: /admin/shipping/sendcloud, /admin/shipping/sendcloud/settings, /admin/shipping/sendcloud/external/:id
aliases: ["Sendcloud", "Send cloud", "Shipping aggregator", "Multi-carrier shipping", "no enable disable button", "app has no active toggle"]
tags: [apps, shipping, aggregator, multi-carrier, europe, omniship]
plan_gates: []
created: 2026-05-22
updated: 2026-11-17
source_count: 7
---
# Sendcloud (shipping aggregator)

## Purpose

**Sendcloud** is a **shipping aggregator** (not a single courier) that lets the merchant reach MULTIPLE European couriers (DHL, DPD, UPS, PostNL, GLS, Colissimo, Bpost, etc.) through ONE Sendcloud account + contract. Instead of negotiating with each courier separately, the merchant gets one bill from Sendcloud (which negotiates aggregated rates) and picks any courier at shipment time. Ideal for cross-border merchants without enough volume to contract couriers directly.

> **No on/off control — this app has no "active / inactive" state.** Once it is installed it simply works; there is no Enable / Disable button and no "Activate application" switch on its screen. So *"the app is disabled"* is never the explanation for it not working — check its own settings, credentials, or plan access instead, and use **Uninstall** if the merchant genuinely wants it off.
>
> Activation here is **per courier**, not per app: each installed courier has its own Enable / Disable button in the top-right toolbar of its own settings page (`/admin/shipping/sendcloud/external/:id`).

## Where to find it

Sidebar → Apps → install → **Sendcloud**. Standard OmniShip sub-pages: parent Settings (`apps.sendcloud.settings`), per-courier settings (`apps.sendcloud.external/:id`), Shipments, Shipments return.

## Aspect pages

- [[apps-sendcloud-courier-settings]] — what each installed courier's own settings page holds, its pricing modes, and how its rate card is priced.

## What the merchant can do here

- Install / uninstall the integration (there is no app-level activate / deactivate — see the note above).
- Connect Sendcloud credentials on the Settings page.
- Install each available courier individually as its own shipping option.
- See real-time quotes at checkout once connected.
- View generated waybills in the Shipments sub-page; manage returns in Shipments return.

### What the merchant CANNOT do here
- Use the integration without an active courier contract + valid Sendcloud connection.
- Type the API keys directly — they arrive only via the Sendcloud-hosted Connect flow.
- Control which couriers appear in the list (driven by the Sendcloud contract).
- Generate waybills for destinations the chosen courier does not serve.

## Settings & fields

### Parent Settings page — Connect to Sendcloud

The merchant does NOT paste credentials. Clicking **Connect** redirects to `panel.sendcloud.sc/shops/cloudcart/connect/...`, where Sendcloud authorises CloudCart and posts the credentials back. After connecting, the page shows two read-only display fields — **Public key** (`public_key`) and **Secret key** (`secret_key`) — both always disabled (the merchant cannot type them). The platform also stores an `integration_id` received in the same callback, but it is never displayed or editable. Before connecting, a yellow info box reads "Once you connect to SendCloud, your public and private key will be automatically populated." A red **Disconnect** button clears the keys and drops the connection.

### Available couriers — per-merchant, CONTRACT-DEPENDENT

Once connected, the platform queries Sendcloud and syncs the couriers available to THIS merchant based on their Sendcloud contract. Different merchants see different couriers. The list (loaded from `/admin/api/sendcloud/couriers`) appears as a Shipping methods table; each row is one sub-courier with an **Install** button (or, once installed, a link to its detail page + a **Settings** button to the per-courier page). Empty state: "Currently no couriers installed".

### Per-courier installation

Each courier installs separately. Installing one (POST `/admin/api/sendcloud/install-shipping`, toast "Installation successful"):

1. Creates a separate shipping provider in CloudCart with its own identifier.
2. Adds the courier to the merchant's Suppliers list.
3. Replaces Install with a **Settings** button opening the per-courier page (`apps.sendcloud.external`).
4. Makes the courier its own checkout option (e.g., "DPD Standard", "DHL Express", "PostNL Service Point").

### Per-courier settings and pricing

Each installed courier has its own settings page (visualization, sender and return address, service cards, geo zones, payment providers, COD and insurance) with nothing cascading from the parent, its own Enable / Disable toggle, and its own pricing mode. Field list, the six pricing modes and the rate-card fields: [[apps-sendcloud-courier-settings]].

## Business rules

### Aggregator model (verified)

Sendcloud sits BETWEEN CloudCart and the underlying courier. On a quote request, Sendcloud returns options from multiple couriers at Sendcloud-negotiated pricing; at waybill time the merchant picks one and Sendcloud routes the request to that courier. All courier costs land on ONE Sendcloud invoice per period. The integration shows no margin or rate breakdown — detail and per-country courier availability live in Sendcloud's own portal, as does pickup scheduling.

### Each carrier is a separate shipping option (verified)

After connecting, the platform pulls the merchant's active Sendcloud contracts (DPD, DHL, UPS, PostNL, GLS, etc.) and the merchant installs each as its own shipping provider, visible to customers individually at checkout.

### Office / service-point support per carrier (verified)

By default this integration is door-to-door — supported delivery channels are `['address']`. But for carriers whose code is listed in Sendcloud's `service_point_carriers` global setting (e.g., PostNL, DHL ServicePoint), the External page also exposes an `office` service card, giving the same pickup-point picker as direct couriers. Carriers without service-point support remain address-only.

### No country restriction (verified)

The fallback allowed-countries list is empty — Sendcloud covers many EU markets and the quote API determines what is quotable.

### COD with cap (verified)

COD becomes available when the courier's `cod` setting is on AND the order is within the COD cap (10000 BGN for BGN stores).

### Waybill PDF on demand (verified)

Sendcloud returns waybill PDFs directly. Clicking **Print waybill** on an order fetches the PDF on demand. Same OmniShip quote → waybill → tracking flow — see [[orders-shipping-waybill]].

## Related

- [[shipping-calc-rate-models]] — rate-table semantics: when a method uses a from/to rate table (по тегло / по цена), an **empty upper bound (`до` / `to`) means no upper limit — the bracket runs to infinity** (both bounds inclusive). A blank top row is intended, not invalid, and never hides the method at checkout.
- [[apps]] — App Store.
- [[shipping]] — shipping landing.
- [[settings-shipping]] — standard shipping-provider settings each installed courier inherits.
- [[shipping-provider-mechanism]] — how a shipping provider produces quotes + waybills.
- [[orders-shipping-waybill]] — waybill flow.
- [[apps-sendcloud-courier-settings]] — per-courier settings, pricing modes and rate cards.

## Open questions
