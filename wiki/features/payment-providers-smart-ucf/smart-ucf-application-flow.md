---
type: feature
nav_path: "Settings → Payment methods → Smart UCF"
route_name: apps.smart_ucf.settings
route_path: /admin/payment-providers/smart_ucf, /admin/payment-providers/smart_ucf/settings
aliases: ["Smart UCF application flow", "Smart UCF redirect", "Smart UCF status sync", "SMART status codes", "UCF payment status", "UCF waiting for identification", "UCF application timed out", "UCF items list", "Чака идентификация", "Купи на изплащане", "Кандидатстване за кредит УКФ", "Доставка"]
tags: [paymentproviders, payment-providers, smart-ucf, ucfin, bulgaria, credit, installments, unicredit, redirect, checkout]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 2
---

> Part of [[payment-providers-smart-ucf]]. See the hub for the connection settings and the other aspects.

# Smart UCF — application flow and status sync

## Purpose

What happens after a shopper picks Smart UCF at checkout: the redirect to UniCredit Consumer Financing's site, the online application, how the application's status in UCF's system (SMART) becomes the order's payment status, and what CloudCart sends UCF about the cart (the items list, the shipping line, the middle name and EGN).

## Where to find it

The flow runs on the **storefront checkout** (the **Buy on credit** group, see [[checkout-step-payment]]) and on UCF's site. The method itself is set in Settings → **Payment methods** → **Smart UCF** (`/admin/payment-providers/smart_ucf`); the resulting payment status shows on the order (see [[orders-details]]).

## What the merchant can do here

- Nothing is set on this aspect: it describes the flow the [[payment-providers-smart-ucf|Smart UCF]] method runs once it is installed and active.
- Read the payment status on the order to know when the merchant can deliver (**Completed**).

## Settings & fields

No fields of its own. The connection (username, password, test / live mode) is on the hub's **Settings** tab; the codes and plans offered are on [[smart-ucf-financing]] and [[smart-ucf-schemes]].

## Business rules

### Customer flow — redirect + online underwriting

Smart UCF is a **hosted redirect** credit flow:

1. **At checkout** — the customer fills the credit form (with **Middle name** and **EGN**) and picks a plan (term, down payment where allowed) under **Buy on credit**. The installments are shown in the store's currency (euro). The plan may already come from the product page's [[smart-ucf-storefront|credit calculator]].
2. **At order placement** — CloudCart creates a payment in Pending status and redirects the customer to UCF's site with the order details (order number, customer name, phone, email, delivery address, online product code, total / initial / monthly price, installment count, items list).
3. **Customer applies on UCF's site** — prefilled with the middle name and EGN; adds employer info, income, etc., and may be asked to identify online.
4. **UCF reports the outcome**; CloudCart reads the status from SMART (see below).

A customer who comes back to pay the same order again does not start a second credit request while the first is still alive (submitted, or waiting for identification): they are sent to follow that application. A new application starts only when the earlier one was never submitted or has ended.

### Status mapping

SMART reports a status code for the application, mapped to the payment status:

| SMART status | Payment status |
|--------------|----------------|
| The customer signed online, the contract is concluded, or activated (55, 60, 65) | **Completed** — the merchant can deliver. |
| Rejected, PIN attempts used up, expired, refused, annulled (70, 75, 80, 85, 90); refused by the customer (91, 92, 94 — 94 means the customer told UCF they will not continue the identification); withdrawn by the merchant (93) | **Canceled** |
| Anything else, including 37 *"Чака идентификация"* (waiting for the customer's online identification, which UCF's call center may follow up) | **Pending** |

An error from a failed call to SMART is not a status and leaves the payment unchanged. Both the customer's return and a background check read the status from SMART, so the flow survives a closed browser; a payment already Canceled is never reopened. The background check runs every 10 minutes in the first hour, then hourly for the first day, then every 4 hours; an application still open **30 days** after it was sent is read from SMART once more and, if still not final, set to **Timeouted** (Изтекло).

### Items metadata & shipping line

The cart's items are forwarded to UCF as a structured list — code (product ID), name, count, single price. Items with no ID (services, fees) have their amounts redistributed proportionally across items that do have IDs (so the total still matches), plus a **shipping line** named `"Доставка"` (Bulgarian for "Delivery") for the shipping amount.

### Middle name and EGN at checkout

Both are required on the storefront credit form and sent to UCF, so its portal opens prefilled. Headless and admin-created orders check them only when sent.

## Related

- [[payment-providers-smart-ucf]] — hub.
- [[smart-ucf-invoices-notices]] — the invoice sent to UCF after signing, and the notices UCF receives.
- [[smart-ucf-financing]] — the codes and plans the shopper can pick.
- [[smart-ucf-storefront]] — the product-page credit calculator the plan may come from.
- [[checkout-step-payment]] — the **Buy on credit** group at checkout.
- [[payment-status]] — Pending / Completed / Canceled mapping.
- [[checkout-flow]] — storefront checkout concept.

## Open questions

- None specific to this aspect; see the hub's open questions.
