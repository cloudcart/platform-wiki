---
type: feature
nav_path: "Apps → Sameday"
route_name: apps.sameday.overview
route_path: /admin/shipping/sameday, /admin/shipping/sameday/settings, /admin/shipping/sameday/shipments, /admin/shipping/sameday/shipments-return
aliases: ["Sameday return waybill", "Товарителница за връщане Sameday", "Създадена товарителница за връщане", "Неуспешна товарителница за връщане", "Sameday не създаде товарителница за връщане", "Sameday did not create the return waybill", "Sameday return easybox", "Locker Return", "Crossborder Locker return", "Услуга за връщане", "Return Service", "Sender and recipient country must be the same for non cross border expedition"]
tags: [apps, shipping, courier, romania, bulgaria, hungary, omniship, waybill, returns]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 8
---

> Part of [[apps-sameday]].

# Sameday — return waybills

## Purpose

How the Sameday return waybill is created with the outbound one: which return service is preselected (by the order's country), which easybox the customer drops the return at, and what happens — including the order-history entries — when Sameday refuses the return.

## Where to find it

The order page's Sameday waybill form ([[orders-shipping-waybill]]), driven by the app's settings at Sidebar → Apps → install → **Sameday** → **Settings** (`/admin/shipping/sameday/settings`). Hub: [[apps-sameday]]. The switch is **Create return waybill** in Additional settings → Box 2 ([[apps-sameday-additional-settings]]).

## What the merchant can do here

- Change the preselected **Return Service** (Услуга за връщане) on the waybill form.
- Correct the form after a refusal and generate again.

## Settings & fields

**Create return waybill** and its COD, insurance, **Select return service** and validity fields are listed on [[apps-sameday-additional-settings]]; the waybill form shows the **Return Service** row while the switch is on.

## Business rules

- **Return waybill.** With **Create return waybill** on, the waybill form shows the **Return Service** row (Услуга за връщане) whatever outbound service is chosen (it used to hide for most services while the return still went out with it). The return service is preselected by the **order's country**: **Locker Return** when the customer's delivery address is in the Sameday account's country (the app's country: Bulgaria, Romania or Hungary), **Crossborder Locker return** otherwise. The app's saved **Select return service** no longer decides it, because Sameday refuses the in-country return on a cross-border order (*"Sender and recipient country must be the same for non cross border expedition"*) and the cross-border one on a domestic order. The merchant can still change it in the row.
- **Where the customer drops the return.** For an order delivered to an address, the return waybill names the **easybox nearest the delivery address** as the drop-off: an easybox in the customer's city, otherwise in their county / province, otherwise anywhere in the country, the closest by the address's map position, otherwise by postcode. Only easybox lockers are used, never PUDO points. Before this, every such return named the same first locker of the country (often in another city). For an order delivered to an easybox or PUDO point CloudCart names no drop-off locker, and Sameday's own handling applies (verify).
- **Return refused.** When Sameday refuses the return waybill, the outbound one is cancelled as well, so the order is never shipped without the return asked for: *"Sameday did not create the return waybill: {error}. The outbound waybill was cancelled."* (Sameday не създаде товарителница за връщане: {error}. Товарителницата за изпращане е анулирана.) The order history gets **Създадена товарителница за връщане** (Return waybill created) with the return waybill number and code, or **Неуспешна товарителница за връщане** (Return waybill failed) with Sameday's answer, both with the request and response ([[orders-history-action-codes]], code 66). After any error from Sameday the form stays usable: the merchant corrects it and presses generate again, and each answer shows its error once (repeated tries used to stack the same error pop-up several times).

## Related

- [[apps-sameday]] — Sameday hub.
- [[apps-sameday-additional-settings]] — the return-waybill settings.
- [[orders-history-action-codes]] — the return waybill entry (code 66) on the order history.
- [[apps-bulk-print-waybills-request]] — bulk printing, which still uses the app's **Select return service**.

## Open questions

None.
