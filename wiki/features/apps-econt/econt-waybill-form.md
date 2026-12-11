---
type: feature
nav_path: "Orders → Order details → Shipping → Fulfill products (Econt)"
route_name: apps.econt.waybill
route_path: /admin/orders/details/:order_id (Econt waybill modal)
aliases: ["Econt waybill form", "Econt waybill fields", "Генериране на товарителница", "Опис на пратката", "Econt inventory rows", "Econt опис fields", "Econt department per product", "Econt 9% VAT опис", "Edit inventory description", "Редакция на описа", "Econt receiver pays paid order", "Econt fixed content"]
tags: [apps, shipping, courier, bulgaria, econt, waybill, inventory, opis]
plan_gates: []
created: 2026-11-09
updated: 2026-12-11
source_count: 2
---

> Part of [[apps-econt]]. See the hub for the other aspects (settings, addresses, waybill save, recipient mapping, pallet, COD / insurance).

# Econt — the waybill form

## Purpose

The form opened by **Fulfill products** (**Подготви за изпращане**) on an Econt order. Its fields are pre-filled from the order and the Econt settings; the merchant reviews them and clicks **Generate Waybill** (**Генериране на товарителница**). What happens on that click is on [[econt-waybill-save]].

## Where to find it

[[orders-details]] → Shipping row → **Fulfill products**. The button and its conditions are on [[orders-details-shipping]].

## What the merchant can do here

- Review and change the pre-filled fields below, then generate the waybill.
- See the inventory (опис) rows built for Econt and edit each row's description before generating.

## Settings & fields

Labels as the admin shows them (English / Bulgarian):

| Field | Pre-filled from | Notes |
|---|---|---|
| The package is sent from / Пратката се изпраща от | Default Econt address | Shown only with more than one sender address ([[econt-addresses-tab]]). |
| Description of the shipment / Съдържание на пратката | "Поръчка: <number>, " plus the order's products as names, SKUs or barcodes (**Choose a content description**, [[econt-settings-additional]]), or plus the app's **Fixed text for the shipment content** when set ([[econt-settings-tab]]) | Free text, sent up to 200 characters. |
| Packages / Пакети | Order products (Econt does not pack into the Delivery boxes) | Name and dimensions per package; **Pallet shipment / Палетна пратка** select (Colet / Pallet) when pallets are on ([[econt-pallet]]). |
| Who pay the shipping cost / Страна платец по подразбиране | Order's payer side | Receiver is offered only when the order allows it; see Business rules and [[waybill-payer-side]]. |
| Enable SMS notifications / Активирай известие чрез SMS при доставка на пратката | Econt settings | |
| Deliver invoice before payment of COD / Предай фактура преди плащане на наложения платеж | Econt settings | The label warns it may raise the delivery price. |
| Acknowledgment of receipt / Активирай обратна разписка | Econt settings | Same warning. |
| Back documents request / Заявка за обратни документи | Econt settings | |
| Instructions / Инструкция за предаващия куриер | Empty | Sent only with the back-documents request. |
| Package count / Брой пакети, weight | The latest checkout quote, else the order's products | |
| Under **Допълнителни настройки от следния тип**: Payment after receiving / Разрешаване само на преглед на пратката преди заплащане, and Payment after testing / Разрешаване на преглед и тестване на пратката преди заплащане | Econt settings | Only one of the two; not for an Econtomat. |
| При отказ на пратка след преглед: доставката и връщането да са за моя сметка / …: връщането да е за моя сметка | Econt settings | Who pays when the customer refuses after inspection; only with one of the two options above. |
| Specify a sending date / Дата на изпращане | Today | |
| Delivery date / Дата на доставка | Empty | Optional; a list of days. |
| Priority hour / Фиксиран час на доставка | Order's delivery hour | Type and hour. |
| Package number / Номер на пакета | Empty | Optional. |
| Cash on delivery: switch and **Сума за наложен платеж** | A manually set COD amount, else the order's COD total | Hidden on a paid order. |
| Insurance / Обявяване на стойността на пратката и застраховане | The order's insurance flag and amount | |
| **Опис на пратката** | Order lines | Table: item, unit price, quantity, total, inventory total. Each row's **description** is an editable box (up to 255 characters), pre-filled with the product name, or the fixed text when **Use the fixed text in the inventory too** is on. Prices and quantities are not editable. |

## Business rules

### Inventory (опис) rows

The опис is sent only when **Inventory Enable** is on ([[econt-settings-tab]]). Each row carries an inventory number, a description (the product name, the app's fixed text when **Use the fixed text in the inventory too** is on, or what the merchant typed in the row's box), weight, price and count, plus, in the one case below, an alternative-tax-group flag. No VAT rate, department or agreement number is sent per row. The cash-on-delivery agreement number goes once per shipment, not per row ([[econt-cod-insurance]]).

Rows besides products: tax and shipping lines, and, under a department agreement, negative discount and wallet lines. Zero-priced products and returned quantities are left out. With cash on delivery, the rows are adjusted so their total equals the cash-on-delivery amount.

### Changing the destination before the waybill

There is no office field among the fields: the waybill goes to the order's address, office or Econtomat. Above the fields, buttons change that destination first: **Change to delivery to address** (*Промени на доставка до адрес на клиент*), **Change to pickup at Office** or **Change Provider Office** (*Промени на доставка до офис на куриер* / *Промяна на офиса на куриера*), and **Change delivery to machine** or **Courier locker change** (*Промени на доставка до автомат на куриер* / *Промяна на автомата на куриера*). Each opens a panel whose save changes the order's own delivery address or office and recalculates the delivery.

### Editing the inventory descriptions

The description box of each опис row can be changed before **Generate Waybill**; the text typed is what Econt receives for that row. A box left empty keeps the generated description. Under a department agreement the опис is the customer's fiscal receipt ([[online-sales-without-cash-register]]). Only the descriptions change: prices, quantities and the cash-on-delivery total stay as built.

### Who pays: Receiver on a paid order

Receiver (**Получател**) is hidden on a Paid or Completed order only when its payment also covered the delivery; an order paid for the goods only (for example through TBI Bank) offers it. A paid order with no payment amount on record (status set by hand) hides it. Other conditions that hide Receiver: [[waybill-payer-side]]. This filter applies on the web admin's order screen and in bulk printing, not yet in the CloudCart Admin app.

### Department and VAT routing

No department is chosen per product, category or shipment. The only routing is automatic: with **Inventory Enable**, the department agreement and **I have an agreement with two tax groups** all on, every row whose product VAT rate is 9% is flagged for the alternative tax group. Without the two-tax-groups switch, nothing about VAT reaches Econt.

### Price sync question

On an order that is not paid or completed, Generate Waybill first asks **Do you want to sync the prices? / Искаш ли да синхронизираш цените?** Yes replaces the order's shipping price with the waybill's price and recomputes the totals; No keeps them. Details: [[econt-waybill-save]].

## Related

- [[apps-econt]] — hub.
- [[econt-waybill-save]] — what Generate Waybill does, errors, timeouts, duplicates.
- [[econt-waybill-recipient-mapping]] — how the recipient block is built.
- [[econt-cod-insurance]] — department agreement and discount lines in the опис.
- [[online-sales-without-cash-register]] — the regime behind the department agreement.
- [[orders-details-shipping]] — the Shipping row and its buttons.

## Open questions

None.
