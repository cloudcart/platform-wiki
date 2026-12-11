---
type: feature
nav_path: "Apps → Sameday"
route_name: apps.sameday.overview
route_path: /admin/shipping/sameday, /admin/shipping/sameday/settings, /admin/shipping/sameday/shipments, /admin/shipping/sameday/shipments-return
aliases: ["Sameday price sync", "Do you want to sync the prices?", "Искаш ли да синхронизираш цените?", "Обнови сумата на поръчката според товарителницата", "Sameday waybill price", "Sameday currency", "Sameday waybill cost currency", "Sameday automatic waybill", "Sameday payer", "Платец", "Sameday price without VAT", "Sameday courier VAT", "Sameday delivery VAT missing"]
tags: [apps, shipping, courier, romania, bulgaria, hungary, omniship, waybill, cod]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 9
---

> Part of [[apps-sameday]].

# Sameday — currency, quote contents, courier VAT, waybill price sync and payer

## Purpose

How Sameday amounts are converted between currencies, what a Sameday quote includes, how the courier VAT is added to it, the *"Do you want to sync the prices?"* step when generating a waybill, how automatic waybills update the shipping price, and which payer the waybill starts on.

## Where to find it

The order page's Sameday waybill form ([[orders-shipping-waybill]]), driven by the app's settings at Sidebar → Apps → install → **Sameday** → **Settings** (`/admin/shipping/sameday/settings`). Hub: [[apps-sameday]].

## What the merchant can do here

- Answer **Yes** / **No** to the price-sync question when generating a waybill on an unpaid order.
- Change the waybill form's service, package, parcels, sizes, weight and options before quoting.
- Change the waybill's payer.

## Settings & fields

The price-sync question appears on generating the waybill; the payer and the optional services are on the waybill form; the recalculation lock (**Забрани преизчисляване на цената за доставка**) is in the order totals ([[order-pipeline-recalculation]]).

## Business rules

- **Currency.** For a recipient in Romania, the cash-on-delivery and insured amounts are converted to RON; otherwise they go in the order's currency. The waybill's cost comes back without a currency and is read in the Sameday account's currency (RON for Romania, EUR for Bulgaria, HUF for Hungary), then converted to the store's currency. A quote in another currency than the store's (a Bulgarian Sameday account quotes in EUR, also for a RON store) is converted before it is added to the cash-on-delivery amount, and an order whose shipping price is locked keeps it in the store's currency on the waybill. When the customer switches payment method (e.g. COD → online), shipping recalculates and Sameday's COD fee disappears.
- **What the quote includes.** Insurance is priced only when the waybill carries it: on the waybill form, its **Insurance** switch; at checkout, the app's **Insurance** setting. With **Open before payment** on, the address-delivery quote at checkout includes that option, as the waybill does. Quoting from the waybill form (its calculate button and the price sync) uses the form's service, package type, number of parcels, sizes, weight and ticked options, not the app's checkout defaults. The waybill's optional services (swap package, return documents, open before payment) are the ones ticked on the form, for the chosen service.
- **Courier VAT.** Sameday returns its prices without VAT, for every service and country. The percentage set in **VAT to add to the Sameday price by country** for the receiver's country, else the one **for all other countries** ([[apps-sameday-additional-settings]]), is added to Sameday's checkout quote and to the cost of the created waybill, rounded to the cent, before the method's own pricing rules. So the order's shipping price and a synced waybill price carry the same VAT. A store whose prices are entered without VAT adds no courier VAT. With both settings empty, Sameday's price is used as it comes.
- **Waybill price sync.** On an order that is not paid or completed, generating the waybill asks *"Do you want to sync the prices?"* / *"Искаш ли да синхронизираш цените?"* (in the Admin API the field is **Обнови сумата на поръчката според товарителницата**). **Yes** prices the shipment with a Sameday quote for the waybill about to be created, after the method's own pricing rules, makes it the order's shipping price and recomputes the totals **before** the waybill goes out, so the cash on delivery it collects is the new order total. The quote, as at checkout, includes Sameday's COD fee and optional services, which Sameday bills apart from the delivery itself. With the checkout's parameters the order keeps its price; only a changed package (sizes, weight, service, options) moves it. A COD amount the merchant typed is kept. When Sameday gives no price, the waybill is not created and Sameday's reason is shown. **No** changes nothing. A paid order changes only when its recalculation lock (**Забрани преизчисляване на цената за доставка**, the lock in the order totals, not a waybill control) is off ([[order-pipeline-recalculation]]). No order-history entry is written for it. **Уведоми клиента** is in the order's customer card, not the waybill form.
- **Automatic waybills.** A Sameday waybill created without the form (for example by Pick & Pack dispatch, [[apps-pick-and-pack]]) converts Sameday's cost to the store's currency and applies the method's pricing rules, like the form. It updates the order's shipping price under the same recalculation-lock rule as above.
- **Payer.** The waybill form's payer starts on the order's payer, otherwise the app's payer setting (sender by default), and the order's payer list falls back to the app's. The waybill keeps the payer chosen, so a sender-paid order stays sender-paid on the order after the waybill (**Платец**).

## Related

- [[apps-sameday]] — Sameday hub.
- [[order-pipeline-recalculation]] — the shipping-price recalculation lock.
- [[shipping-provider-mech-cod-amount]] — how the collected COD amount is computed.
- [[apps-pick-and-pack]] — automatic waybills made without the form.
- [[orders-sync-cod]] — COD payment sync.

## Open questions

None.
