---
type: feature
nav_path: "Apps → Glovo → Settings → Additional Settings → API Version → ODR"
route_name: apps.glovo.settings
route_path: /admin/shipping/glovo/settings
aliases: ["Glovo ODR", "ODR API", "Glovo On-Demand", "Glovo ClientID", "Glovo KeyID", "Glovo Scope", "Glovo ODR credentials", "Glovo ново API", "Преминаване към ODR", "Glovo не прие ODR", "Glovo connection details", "Status callback URL", "Callback secret", "Glovo price source", "Glovo live price", "Check Glovo delivery at checkout", "ODR (Glovo On-Demand, new)", "v2 (Legacy)"]
tags: [apps, shipping, on-demand, glovo, credentials]
plan_gates: []
created: 2026-11-03
updated: 2026-12-11
source_count: 9
---

> Part of [[apps-glovo]]. See the hub for prerequisites, locations, pricing and the channel rate card.

# Glovo — ODR API mode

## Purpose

**ODR (Glovo On-Demand, new)** is the default choice in the **API Version** setting; the only other choice is **v2 (Legacy)**, for stores Glovo has not migrated yet. A new install starts on ODR, and a store that still had the removed `v1` saved is treated as ODR. ODR uses **one set of credentials for the whole store**, instead of keys per location; a single location can have its own client ([[apps-glovo-odr-outlets]]).

## Where to find it

Sidebar → **Apps → Glovo → Settings**, **Additional Settings** box → **API Version** → **ODR (Glovo On-Demand, new)**. The fields below appear only with ODR selected.

## What the merchant can do here

- Hand Glovo everything it needs without staff: the public key, the status callback URL and the callback secret, from the **Glovo connection details** card.
- Switch the store to ODR with the credentials Glovo issued.
- Test on Glovo's stage environment, then go live by switching to **Production** and entering the production credentials.
- Check each location's **Glovo outlet** on the **Stores** tab, pick or enter the outlet Glovo gave, and write the pickup instructions couriers see ([[apps-glovo-odr-outlets]]).
- Choose whether checkout uses the store's price list or Glovo's live price, and whether checkout asks Glovo if it delivers to the address.
- Let a Glovo delivery mark the order paid or completed ([[apps-glovo-odr-delivery-status]]).
- Go back to **v2 (Legacy)**. Waybills keep working on the API they were created on.

## Settings & fields

| Field | Key | Default | Notes |
|---|---|---|---|
| **Glovo ODR ClientID** | `odr_client_id` | | From Glovo. |
| **Glovo ODR KeyID** | `odr_key_id` | | From Glovo. |
| **Glovo ODR Scope** | `odr_scope` | | From Glovo. |
| **Glovo ODR country** | `odr_country` | Bulgaria (`bg`) | Bulgaria or Romania (`ro`). |
| **Glovo ODR environment** | `odr_test_mode` | Stage (test) (`1`) | Stage (test) or Production (`0`). |
| **Glovo price source** | `odr_price_source` | **Your price list** | **Your price list** or **Glovo live price**. Help: *"Glovo live price uses the fee Glovo quotes for each address, and hides Glovo for addresses outside its delivery area. If Glovo does not answer, your price list is used, so keep it filled in."* |
| **Check Glovo delivery at checkout** | `odr_checkout_check` | Off | Switch. Help: *"Asks Glovo whether it delivers to the customer's address. Glovo is hidden for addresses outside its delivery area, and the estimated delivery time is shown at checkout. It does not change the price."* |
| **Mark the order as completed when Glovo delivers it** | `complete_on_delivery` | Off | Switch ([[apps-glovo-odr-delivery-status]]). |
| **Mark cash on delivery orders as paid when Glovo delivers them** | `cod_paid_on_delivery` | Off | Switch, a paid service ([[apps-glovo-odr-delivery-status]]). |

All other Additional Settings (cash on delivery, default weight, order execution, shipment type, vehicle type) work as on [[apps-glovo]].

### Glovo connection details

With the ODR API selected, a **Glovo connection details** card below the settings holds what the merchant sends Glovo: *"Send Glovo the public key, the status callback URL and the callback secret when they set up your ODR client. Enter the ClientID, KeyID and Scope they give you in the settings above, then check the Glovo outlet of each location on the Stores tab."*

| Row | What it is |
|---|---|
| **Public key** + **Download public key** | The file `cloudcart-glovo-odr.pub`. One CloudCart key serves every store. |
| **Status callback URL** | The address Glovo sends delivery status changes to. One address for all stores; a copy button. |
| **Callback secret** | The store's own secret for signing those calls, masked, with a copy button. Each store has its own, so a merchant never sees another store's. |

### Per location: outlet and Glovo client

Each location's **Location Details** modal on the **Stores** tab has a **Glovo outlet** card (outlet list or ID, connection badge, pickup instructions) and a **Glovo client** card for a location with its own ClientID / KeyID: [[apps-glovo-odr-outlets]].

## Business rules

### Outlets

Glovo needs an outlet near every pickup point. CloudCart creates or checks one for each active location when the ODR settings are saved; the rules are on [[apps-glovo-odr-outlets]].

### Orders on ODR

The checkout check and Glovo live price, what the courier is told and the cancel messages are on [[apps-glovo-odr-orders]]. Glovo's status updates on the order, the tracking link and the delivered-order switches are on [[apps-glovo-odr-delivery-status]]; they need the **Status callback URL** at Glovo.

### Saving checks the credentials first

Saving with ODR selected requests a token from Glovo against the selected environment. If that fails, the save is blocked:

> *"Glovo did not accept the ODR ClientID / KeyID / Scope. Check them with Glovo — the store stays on the current API until they work."*
> *"Glovo не прие ODR ClientID / KeyID / Scope. Проверете ги с Glovo — магазинът остава на текущото API, докато не заработят."*

### Credentials are per store

One ODR client covers all locations, except a location given its own client ([[apps-glovo-odr-outlets]]). In ODR mode the **Stores** list shows the ClientID and a mask instead of each location's keys, and the "No credentials is entered" badge does not apply. Each location still needs its address, working hours and price list.

### Waybills follow the API they were created on

Older waybills keep working after the switch to ODR, and ODR waybills keep working after going back. Cancelling and tracking use the API the waybill was booked on, not the store's current setting; a waybill booked on the old v1 is handled through v2.

### Pricing and phones

- Checkout pricing is the store's own per-location price list, unless **Glovo price source** is **Glovo live price** ([[apps-glovo-odr-orders]]).
- Sender and recipient phones are converted to international format.

## Related

- [[apps-glovo]] — hub.
- [[apps-glovo-odr-orders]] — checkout check, live price, courier notes and cancelling on ODR.
- [[apps-stores]] — the locations Glovo dispatches from.
- [[orders-shipping-waybill]] — the waybill flow.

## Open questions

None.
