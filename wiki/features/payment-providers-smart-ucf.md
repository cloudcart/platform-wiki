---
type: feature
nav_path: "Settings → Payment methods → Smart UCF"
route_name: apps.smart_ucf.settings
route_path: /admin/payment-providers/smart_ucf, /admin/payment-providers/smart_ucf/settings, /admin/payment-providers/smart_ucf/financing, /admin/payment-providers/smart_ucf/codes, /admin/payment-providers/smart_ucf/schemes, /admin/payment-providers/smart_ucf/promo-schemes, /admin/payment-providers/smart_ucf/promotions, /admin/payment-providers/smart_ucf/mapping
aliases: ["SmartUcf", "Smart UCF", "UCFin", "UniCredit Consumer Financing", "UCF online", "UCF Bulbank", "Bulgarian consumer credit", "Bulgarian installment", "УниКредит Кънсюмър Файненсинг", "УКФ", "Купи на изплащане", "КОП", "SMART"]
tags: [paymentproviders, payment-providers, smart-ucf, ucfin, bulgaria, credit, leasing, installments, unicredit, redirect, invoicing]
plan_gates: []
created: 2026-05-22
updated: 2026-12-11
source_count: 2
---
# Smart UCF

## Purpose

**Smart UCF** (also called UCFin) is the online installment-financing channel of **UniCredit Consumer Financing** (a UniCredit Bulbank subsidiary), used by Bulgarian merchants to offer **consumer-credit / installment plans** on retail purchases. When the customer picks it at checkout, instead of charging a card the store sends a financing request to UCF's system, **SMART**; the customer applies online on UCF's site, and on approval the order is paid in installments.

Like [[payment-providers-bnp|BNP Paribas Personal Finance]], Smart UCF is a **credit-payment** provider, not a card gateway. The integration provides a **redirect** application flow, **status sync**, **invoice sending**, product-page **buttons** and a **credit calculator**, and **standard and promotional (0%) schemes** that assign UCF's online product codes (КОП) to categories and products.

Smart UCF is **Bulgarian-market-only** and works in euro: CloudCart's platform limits for the module are by default **75 to 25,000 EUR** and **3 to 36 months** (the code's defaults, UCF's own limits for goods credit; CloudCart can change them for every store at once). Nothing is converted: order amounts are compared with these limits and sent to UCF as the store prices them, so the module assumes a store priced in EUR.

### Aspect pages

- [[smart-ucf-financing]] — **Financing** tab: working mode, default and promotional codes, product-page buttons switch, 0% label, calculator layout, down payment; warnings for codes SMART dropped.
- [[smart-ucf-codes]] — **Online product codes** tab: the store's codes, which SMART still offers.
- [[smart-ucf-schemes]] — **Standard schemes** and **Promotional schemes** tabs: rows per category / product, review and SMART check, spreadsheet **export and import**.
- [[smart-ucf-storefront]] — the product-page buttons, the credit calculator, the **0% лихва** ribbon, mixed carts.
- [[smart-ucf-application-flow]] — the redirect application, SMART status mapping, the items list sent to UCF.
- [[smart-ucf-invoices-notices]] — invoice sending, the order page's UCF card, notices UCF receives.

## Where to find it

Settings → **Payment methods** → **Smart UCF** (`/admin/payment-providers/smart_ucf`). The tabs are **Overview**, **Settings**, **Financing**, **Online product codes**, **Standard schemes** and **Promotional schemes**. A store not yet converted from the old setup also has **Category mapping** and **Promotions** tabs and is asked to **Convert to schemes**; after the conversion those two tabs disappear.

## What the merchant can do here

- **Install / Uninstall** the method and **toggle Active** in the header.
- **Switch between Test and Live mode** — different UCF credentials per mode.
- **Settings** tab: enter the UCF username and password and a **Minimum amount**; read the **Smart UCF Fingerprint**.
- **Financing** tab: choose the codes, promotions, product-page buttons, calculator and down payment ([[smart-ucf-financing]]).
- **Online product codes** tab: keep the list of codes UCF issued ([[smart-ucf-codes]]).
- **Standard / Promotional schemes** tabs: say which code finances which category or product; export and import them as a spreadsheet ([[smart-ucf-schemes]]).
- **Override the customer-facing label** (logo / title / description) and an optional **discount**.

## Settings & fields

The **Settings** tab holds the connection; everything about offers is on the tabs above.

| Field / Control | What it does | Default | Validation / notes |
|-----------------|--------------|---------|--------------------|
| **Test mode** | Switches between UCF test and live. | Test | Test or live. |
| **Smart UCF username** | UCF-issued username. | Empty | Required. Error: "Please, enter username". |
| **Smart UCF password** | UCF-issued password. | Empty | Required. Error: "Please, enter password" |
| **Minimum amount** | The store's own minimum for credit. | Empty | Required. Error: "Minimum price is required". The platform minimum (75 EUR by default) applies when it is higher. |
| **Default online product code** | Shown only on a store not yet converted to schemes; afterwards the default code is set on the [[smart-ucf-financing\|Financing]] tab. | Empty | |
| **Smart UCF Fingerprint** | Read-only; see below. | | |
| **Logo / Title / Description** | Standard storefront-label override. | Provider defaults | |
| **Min / Max amount** | Standard amount-range filter. | Empty | |
| **Discount** | Discount applied when customer picks Smart UCF. | None | |

## Business rules

### Application flow, status sync and items sent

A **hosted redirect** credit flow: the shopper applies on UCF's site, and SMART's status becomes the payment status (**Completed** = deliver). Steps, status table and the items sent: [[smart-ucf-application-flow]].

### Invoice sending and notices to UCF

UCF pays out after it has the invoice, sent automatically or from the order's **УниКредит Кънсюмър Файненсинг** card; UCF's support is e-mailed about some live-store problems: [[smart-ucf-invoices-notices]].

### Schemes and codes

Which online product code finances a product is set on the [[smart-ucf-financing|Financing]] tab (one default code for every product, or schemes by category and product), the [[smart-ucf-codes|Online product codes]] tab and the [[smart-ucf-schemes|scheme tabs]]. When a cart finds no code, the shopper sees *"Няма налична оферта за изплащане за тази сума."* A code or term that SMART dropped gives no offer for the products that use it: the admin tabs flag these on every load.

### Plan-tier gating

Smart UCF is a credit-payment type — group `credit` rather than `regular`. This shows in the order's `order-payment-color-credit` colour class and storefront grouping.

### Fingerprint onboarding

The Settings page also shows a read-only **Smart UCF Fingerprint** — the platform's identifier UCF uses to know which CloudCart store is calling. The merchant gives this to UCF when onboarding; UCF whitelists it so the integration can connect.

## Related

- [[payment-providers]] — hub.
- [[smart-ucf-financing]] — Financing tab.
- [[smart-ucf-codes]] — Online product codes tab.
- [[smart-ucf-schemes]] — Standard and Promotional schemes tabs, import and export.
- [[smart-ucf-storefront]] — buttons, calculator, 0% ribbon, mixed carts.
- [[smart-ucf-application-flow]] — redirect flow and status mapping.
- [[smart-ucf-invoices-notices]] — invoice sending and notices to UCF.
- [[checkout-step-payment]] — the **Buy on credit** group at checkout.
- [[orders-details]] — the order page, where the UCF card sits.
- [[settings-payment-providers]] — global list where Smart UCF is installed.
- [[payment-providers-ucf]] — older / simpler UCF integration using the email-request flow rather than the online API.
- [[payment-providers-bnp]] — analogous Bulgarian consumer-credit provider (BNP Paribas Personal Finance).
- [[payment-providers-fibank-bnpl]] — Bulgarian BNPL credit (Fibank).
- [[payment-providers-dsk-bnpl]] — Bulgarian BNPL credit (DSK).
- [[payment-provider]] — entity definition.
- [[payment-status]] — Pending / Completed / Canceled mapping.
- [[checkout-flow]] — storefront checkout concept.

## Open questions

- Whether CloudCart has changed any platform parameter of the module in production. The code's defaults are 75 to 25,000 EUR, 3 to 36 months, a 12-month default term, promotional financing off, product-page buttons on, down payment allowed, and UCF's support mailbox for the notices; values CloudCart staff saved override them for every store, and those saved values exist only in the production database (no migration or seeder sets them).
- The Bulgarian admin labels of the Smart UCF tabs and fields: the admin translates them from its production translation table; none is in the code or a translation seed. The Bulgarian names in the aspect pages' aliases (**Финансиране**, **Стандартни схеми**, **Промоционални схеми**, **Провери в SMART и запази**) are the wording of CloudCart's Bulgarian help article for the module, not confirmed against the screen.
