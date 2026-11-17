---
type: feature
nav_path: "Orders → Enable Bulk print → Waybills print"
route_name: orders.bulk-print.list
route_path: /admin/orders/bulk-print?tab=waybills
aliases: ["Why a waybill is not issued", "waybill not generated", "bulk waybill error", "Order has no shipping provider", "Order already has a waybill", "status that does not allow a waybill", "Orders in BGN cannot be shipped after 01.01.2026", "Sameday returned no pickup points", "Please select a Boxnow sender locker", "You have no addresses created", "Sameday не върна нито един адрес за вземане", "Поръчка №N няма избран куриер", "Моля, изберете Boxnow автомат за изпращане", "Нямате създадени адреси"]
tags: [apps, bulk-print, orders, waybills, shipping, couriers, errors]
plan_gates: ["bulk_print_daily_orders"]
created: 2026-11-17
updated: 2026-11-17
source_count: 15
---

> Part of [[apps-bulk-print]]; aspect of [[apps-bulk-print-waybills]].

# Bulk print — why a waybill is not issued

## Purpose

Every message a bulk **Generate waybills** run can record for an order, with its cause. The message shows in the red warning icon's tooltip under **Waybill** on the Waybills print tab.

## Where to find it

**Orders → Enable Bulk print → Waybills print** (Печат на товарителници), at `/admin/orders/bulk-print?tab=waybills` ([[apps-bulk-print-mode]]) → hover the red warning icon under **Waybill**.

## What the merchant can do here

- Read the reason the last attempt failed for an order and fix its cause (courier on the order, status, currency, courier app credentials, pickup points or sender address).
- Generate again once fixed; a later success removes the warning icon.

## Settings & fields

The messages and causes are in the table below.

## Business rules

### Why a waybill is not issued

| Message | Cause |
|---|---|
| *"Order #N has no shipping provider."* (Поръчка №N няма избран куриер.) | No courier on the order. |
| *"Order #N already has a waybill."* (Поръчка №N вече има товарителница.) | Issued already. |
| *"Order #N is in a status that does not allow a waybill."* (Поръчка №N е в статус, който не позволява издаване на товарителница.) | Only **Pending**, **Paid** and **Authorized** orders can get one. |
| *"Orders in BGN cannot be shipped after 01.01.2026. Please convert the order to EUR."* | The order is in BGN. |
| *"Order #N has no unshipped physical products."* (Поръчка №N няма неизпратени физически продукти.) | The delivery method has no courier API and every physical product is already shipped. |
| *"Order #N no longer exists."* | Deleted since selection. |
| *"Sameday returned no pickup points for this account. Check the Sameday app credentials and pickup points, then try again."* (Sameday не върна нито един адрес за вземане за този акаунт. Проверете данните за вход и адресите за вземане в приложението Sameday и опитайте отново.) | Sameday gave no pickup point. The run asks again for the next Sameday order, so one failed answer does not stop the rest. |
| *"Please select a Boxnow sender locker."* (Моля, изберете Boxnow автомат за изпращане.) | The BoxNow account returned no pickup point. |
| *"You have no addresses created. You need to create an address from the address list"* (Нямате създадени адреси. Нужно е да създадете адрес от списъка с адреси) | Evropat has no sender address. |
| The courier's own message | Refused by the courier, for example an invalid address or service. |

Errors list the order's internal number, which differs from the displayed one when the store shows a hashed order number ([[settings-cart-limits-and-decrement]]).

## Related

- [[apps-bulk-print-waybills]] — the Waybills print tab, the run and Cancel waybill.
- [[apps-bulk-print]] — hub.
- [[settings-cart-limits-and-decrement]] — hashed order numbers vs. the internal number in the errors.
- [[apps-sameday]] / [[apps-boxnow]] / [[apps-evropat]] — the courier apps named in the messages.

## Open questions

None.
