---
type: feature
nav_path: "Settings → Payment methods → Fibank BNPL"
route_name: apps.fibank_bnpl.overview
route_path: /admin/payment-providers/fibank_bnpl
aliases: ["Fibank BNPL", "Fibank Buy Now Pay Later", "Fibank E-Credit", "First Investment Bank BNPL", "Fibank installment", "Фибанк БНПЛ", "Фибанк покупка на изплащане"]
tags: [paymentproviders, payment-providers, fibank-bnpl, bnpl, installments, bulgaria]
plan_gates: []
created: 2026-05-21
updated: 2026-12-11
source_count: 1
---
# Fibank BNPL

## Purpose

**Fibank BNPL** ("Buy Now Pay Later") is the installment-loan payment method offered by Fibank (First Investment Bank, Bulgaria). The merchant signs a contract with Fibank for their E-Credit product, receives a **Store Unique ID** from the bank, enters it in this section of the admin panel, and the **Fibank BNPL** payment method becomes selectable on the storefront checkout. The customer picks an installment plan, fills in a credit application redirected from Fibank, and on approval the bank pays the merchant in full while the customer pays the bank back over the agreed number of months.

It has the same shape as [[payment-providers-dsk-bnpl|DSK BNPL]] (a Promotions tab, a redirect to the bank's application), but **Fibank's public key is bundled with CloudCart**, so the merchant only enters the Store Unique ID. If Fibank rotates the key, CloudCart ships the new one.

Three tabs: **Overview** (this page), **Settings** and **Promotions**. Loan products, eligibility, limits and eligible goods are managed by Fibank, not in CloudCart.

**Target market: Bulgaria.** Amounts go to Fibank in EUR. The customer flow is conducted in Bulgarian by Fibank. Loan terms (number of installments, monthly payment, NIR, APR, total repayment) are returned by Fibank's pricing in real time per order.

## Where to find it

Sidebar → **Settings** → **Payment methods** (*Методи за плащане*) → click **Fibank BNPL**.

The route is `/admin/payment-providers/fibank_bnpl`. The hub page renders the standard payment-provider overview shared with other providers, with three tabs at the top: **Overview**, **Settings**, **Promotions**. Switching tabs is handled by the router; the URL becomes `/admin/payment-providers/fibank_bnpl/<tab>`.

## What the merchant can do here

- **Install / Uninstall** the payment method with the overview's standard buttons.
- **Activate the payment method** once the Store Unique ID is saved and verified against Fibank.
- **Switch between the three tabs** to manage the lifecycle:
  - [[payment-providers-fibank-bnpl-settings]] — enter the Store Unique ID and set a minimum order value.
  - [[payment-providers-fibank-bnpl-promotions]] — override the calculated installment plans for specific products with a Fibank "promotion ID" assigned by the bank.

## Settings & fields

The overview holds only the standard controls every provider has:

| Field / Control | What it does | Default | Validation / notes |
|-----------------|--------------|---------|--------------------|
| **Active** switch (header) | Turns the payment method ON / OFF for storefront checkout. | OFF | Activation is refused unless the Store Unique ID is saved AND Fibank's calculation responds successfully. |
| **Logo / Title / Description** | Customer-facing label of the method on checkout. | Provider defaults | Standard payment-provider settings fields. |
| **Min / Max amount** | Order-total range in which Fibank BNPL shows on checkout. | Empty | Independent of the **Minimum order value** field on the Settings tab — both must pass. |
| **Discount** | Optional discount applied when the customer picks this method. | None | Standard. |

## Business rules

### How Fibank BNPL works for the merchant

Fibank BNPL is a **redirect-to-bank credit application** that ends with Fibank paying the merchant the order amount, settled outside CloudCart under the merchant's contract.

The customer flow is:

1. Customer adds products to cart and picks Fibank BNPL at checkout.
2. Fibank returns pricing schemes for the cart, each with: number of installments (Maturity), monthly payment, initial / down payment, NIR (yearly interest rate), APR (annual cost of credit), and total repayment.
3. Customer picks a scheme + variant + optional initial payment.
4. The customer is redirected to Fibank's E-Credit page (name / phone / email / address / postal code / cart items are sent along) to fill in the credit application — identity verification, employment income, etc. The order stays pending while this happens on Fibank's side.
5. Fibank approves or rejects. Once approved, the merchant receives the full order amount.

### Status mapping

Fibank's status codes map: **0-4 = PENDING; 5 = CANCELED; 6 = COMPLETED; 7 (and anything else) = FAILED.** (This differs from DSK BNPL's mapping.)

### What CloudCart sends for each product

- **Plan calculation:** a single ID in Fibank's `product_category_ids` field, taken from the first of the cart's products: its Fibank promotion ID when it has a row on the [[payment-providers-fibank-bnpl-promotions|Promotions tab]], otherwise its CloudCart product ID. Which plans Fibank offers for an ID is set on Fibank's side.
- **Credit application:** each item carries its CloudCart product ID, name, quantity and price, and as its category the promotion ID, or an empty category when the product has no promotion row. Shipping is sent as its own item.

The application (amount, customer, address, items) is sent once, when the customer is redirected to Fibank. Later edits to the order are not sent to Fibank.

### On the storefront

- **Checkout:** choosing the Fibank BNPL row opens, inside the row, the plan table from Fibank's calculation and below it the shopper's details (name, email, phone). When Fibank returns no plan for the cart, the table has no plan to pick. An application Fibank answers with an error at **Place order** marks the payment `failed` and returns Fibank's error text to the checkout; Fibank's answer is kept in the payment's data.
- **Product page:** the theme's leasing module ([[design-modules-utility-system]]) lists Fibank BNPL among the credit methods when the product's price reaches the **Minimum order value**. Fibank BNPL has no badge or promo block of its own.
- **Cart:** no Fibank BNPL element.

### In the admin

The plan the shopper picked (its number of instalments) is kept in the payment's provider data and the Full LOG ([[orders-details-payment-log]]); there is no separate readable card for it on the order.

### Status sync

A scheduled task runs hourly and asks Fibank for the status of every Fibank BNPL payment that is still initiated, requested or pending, updating the payment. Fibank does not push status updates back to CloudCart; CloudCart polls.

**Cancelling the order** in CloudCart sends nothing to Fibank: the credit application stays open on Fibank's side, and the payment keeps being checked hourly while it is not final. A stop of the application is arranged with Fibank.

### Refund handling

Refunds are not sent to Fibank from CloudCart; the merchant arranges them with Fibank.

### Plan-gating

This provider is NOT gated by CloudCart plan — every plan can install Fibank BNPL. (The merchant needs an active E-Credit contract with Fibank.)

### Country + currency

Bulgaria only. The credit application states the currency as EUR, and every request sends the order's amounts as they are, with no conversion; the method is meant for a store whose currency is EUR ([[multi-currency-payment-providers]]).

## Related

- [[payment-providers]] — parent hub.
- [[payment-providers-fibank-bnpl-settings]] — Store Unique ID + minimum order value.
- [[payment-providers-fibank-bnpl-promotions]] — per-product Fibank promotion-ID mapping.
- [[payment-providers-dsk-bnpl]] — DSK Bank's equivalent BNPL — same shape, but the merchant uploads their own public key.
- [[payment-providers-fusion-pay]] — TBI Bank installment payment (different bank, different API).

## Open questions

_None._
