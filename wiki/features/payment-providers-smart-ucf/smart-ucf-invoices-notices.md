---
type: feature
nav_path: "Orders → order details → УниКредит Кънсюмър Файненсинг card"
route_name: apps.smart_ucf.settings
route_path: /admin/payment-providers/smart_ucf, /admin/payment-providers/smart_ucf/settings
aliases: ["Smart UCF invoice", "Send invoice to UCF", "UCF down-payment invoice", "SMART did not accept invoice", "UCF support notices", "Изпрати към УКФ", "Обнови статуса", "SMART не прие фактура", "Отказ от клиент", "УниКредит Кънсюмър Файненсинг"]
tags: [paymentproviders, payment-providers, smart-ucf, ucfin, bulgaria, credit, unicredit, invoicing, orders]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 2
---

> Part of [[payment-providers-smart-ucf]]. See the hub for the connection settings and the other aspects.

# Smart UCF — invoice sending and notices to UCF

## Purpose

How the store's invoice reaches UniCredit Consumer Financing so UCF pays out, what the order page's **УниКредит Кънсюмър Файненсинг** card offers, and when UCF's own support is e-mailed about a store's problems.

## Where to find it

The card is on the order page (see [[orders-details]]) of an order paid with Smart UCF. The method is set in Settings → **Payment methods** → **Smart UCF** (`/admin/payment-providers/smart_ucf`).

## What the merchant can do here

- On the order's **УниКредит Кънсюмър Файненсинг** card: refresh the status with **Обнови статуса**, attach the invoice (and a separate down-payment invoice) and send it with **Изпрати към УКФ**.
- Withdraw a credit request in SmartUCF by setting it to **Отказ от клиент** (cancelling the order in the store does not do it).

## Settings & fields

| Control (order card) | What it does | Notes |
|---|---|---|
| **Обнови статуса** | Refreshes the application's status shown on the card. | |
| Invoice / down-payment invoice upload | Attaches the files to send to UCF. | PDF, JPG or PNG, up to 2 MB each. |
| **Изпрати към УКФ** | Sends the attached invoice(s) to UCF. | Only between the signature and the closing of the deal. |

## Business rules

### Invoice sending

UCF pays out after it has the invoice. Once the customer has signed, the store's invoice is sent to UCF automatically when the order is fulfilled or completed, and an invoice UCF already accepted is not sent again. The order page's **УниКредит Кънсюмър Файненсинг** card shows the request, the offer, the contract and the last SMART error; it has **Обнови статуса** and a form to attach the invoice (and a separate down-payment invoice) and **Изпрати към УКФ** — PDF, JPG or PNG, up to 2 MB each, and only between the signature and the closing of the deal. A refused invoice shows *"SMART не прие фактура …"* with UCF's reason. The card also reminds that UCF finances the amount sent with the request, so the order (products, delivery, discounts) must not change afterwards, and that cancelling the order in the store does not withdraw the credit request: that is done in SmartUCF by setting the request to **Отказ от клиент**.

### Notices UCF receives

For stores in **live** mode, UCF's support is e-mailed (by default at UCF's own CloudCart support mailbox, the request handler.BG`, the address UCF gave; CloudCart can change the addresses) when a cart within the store's amount limits finds no code (at most once a day per store), and when a call to SMART fails (at most once an hour). Test-mode stores are not reported. A rejected Smart UCF username or password is not reported to UCF either: it is the store's own setup, to fix on the Settings tab.

## Related

- [[payment-providers-smart-ucf]] — hub.
- [[smart-ucf-application-flow]] — the redirect, the application and the status mapping.
- [[orders-details]] — the order page, where the UCF card sits.
- [[payment-status]] — Pending / Completed / Canceled mapping.

## Open questions

- None specific to this aspect; see the hub's open questions.
