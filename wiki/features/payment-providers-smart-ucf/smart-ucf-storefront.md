---
type: feature
nav_path: "Storefront → product page and listings (set on Settings → Payment methods → Smart UCF → Financing)"
route_name: apps.smart_ucf.financing
route_path: /admin/payment-providers/smart_ucf/financing
aliases: ["UCF buttons on product page", "UCF credit calculator", "UCF 0% ribbon", "0% interest label on product image", "UCF calculator add to cart", "UCF mixed cart", "UCF button opens wrong term", "Купи на изплащане", "Купи на изплащане 0%", "0% лихва", "Калкулатор за кредит", "Кредитен калкулатор УКФ", "Добавете в количката", "Кандидатствай сега", "Разделете поръчката"]
tags: [paymentproviders, payment-providers, smart-ucf, ucfin, credit, installments, unicredit, bulgaria, storefront, product-page, calculator]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 1
---

> Part of [[payment-providers-smart-ucf]]. See the hub for the admin tabs.

# Smart UCF — on the storefront

## Purpose

What the shopper sees from UniCredit Consumer Financing on the storefront: the buttons on the product page, the credit calculator, the **0% лихва** ribbon on product images, and the rules for a cart of several products. It is the page for "why is the 0% label missing?", "why does the button open another term?" and "why can't this cart be bought on installments?".

## Where to find it

On the storefront: the product page (buttons, calculator, ribbon), product listings (ribbon) and the checkout (**Buy on credit**, see [[checkout-step-payment]]). The settings are on Settings → **Payment methods** → **Smart UCF** → [[smart-ucf-financing|Financing]].

## What the merchant can do here

- Show or hide the product-page buttons (**Product page buttons** card).
- Show or hide the **0% лихва** ribbon (**Show a 0% label on product images**, with promotional financing on).
- Pick the calculator layout and UCF banner, and how customers apply.
- Decide which products get which offer through the [[smart-ucf-schemes|schemes]] or the default codes.

## Settings & fields

| What the shopper sees | Controlled by | Notes |
|---|---|---|
| Standard button: a white pill with UCF's logo, "N вноски" and the monthly installment (tooltip **Купи на изплащане**) | **Product page buttons** switch | Shows the platform's default term (12 months) when the offer has it, else its longest term. |
| 0% button: a red pill with "N вноски", the installment and a **0% лихва** mark when the offer has an interest-free term (tooltip **Купи на изплащане 0%**) | Same switch, plus a promotional offer for the product | Shows the longest 0% term, else the longest term. A mandatory down payment is shown on the button. |
| **0% лихва** ribbon on the product image | **Show a 0% label on product images** | Product page and product tiles, in every theme. |
| Calculator layout and banner | **Storefront calculator** card | Table of every term, or UCF's one-term layout. |
| **Кандидатствай сега** (one-term layout: **Кандидатствай**), **Добави в количката и плати на изплащане** (one-term layout: **Добавете в количката**), or the plain buy button | **How customers apply** | Which buttons the calculator offers. |

## Business rules

### How the installment figure is worked out

The store works out the figures itself from the coefficients and interest rate UniCredit returns for the product's credit scheme, per term: credit = price − down payment; monthly installment = credit × the term's coefficient, rounded to the cent; total = down payment + installment × months (on a 0% term, exactly the price). On the buttons the down payment is zero, unless the offer has a mandatory down payment: then it is the price divided by the number of months, rounded to the cent, and the installment is worked out on the rest. The calculator's figures are indicative; UniCredit's application form gives the exact one.

### Product-page buttons

Each button opens the credit calculator **on the term the button shows**, even when the shopper already has a credit plan saved in the cart from an earlier product. (Before, every button reopened the calculator on the cart's earlier term.) The same applies to the credit buttons of Fusion Pay and Klear. The amounts follow the price of the chosen variant or options.

The buttons need a place for a credit button on the theme's product page; a theme without one shows none. With the switch off, the buttons are hidden but the method still works at checkout, and the store's generic **Кредитен калкулатор** link stays ([[product-detail-layout]]). A store that never saved the Financing tab follows CloudCart's platform default, which is on.

### The credit calculator

- **Table layout:** when a promotional offer applies, the **0% table comes first** and the standard table follows (also on the Zora mobile layout), with space between the tables. The single-term layout and the checkout keep the standard offer first.
- In the table layout each interest-free term is marked "· 0%", except when a separate promotional table is shown: its heading already says 0%. UCF's one-term layout marks such terms "· 0%" in its term list too.
- At checkout, the chosen plan's summary shows only the number of months, without the mark; changing the plan there opens the same calculator, with the same "· 0%" marks.
- Both layouts end with a note that the calculator is indicative: *"Калкулаторът е ориентировъчен. Точният размер на вноската зависи от първата падежна дата, която ще изберете във формата за кандидатстване на УниКредит Кънсюмър Файненсинг, затова са възможни отклонения."* The installment in UCF's form can differ slightly.
- **Добавете в количката** in UCF's one-term layout keeps the shopper on the product page: the product goes to the cart with the chosen plan saved for the checkout, and the store's normal "after add to cart" behaviour follows. When the store forwards to the cart shown as a side panel, the calculator closes and the cart panel opens ([[settings-cart-ui-behavior]]). The other add buttons (**Добави в количката и плати на изплащане**, and the table layout's buy button) go straight to the checkout.
- **Кандидатствай сега** / **Кандидатствай** (quick application) applies for that one product: delivery and contact details on the checkout page, then UCF's site. The rest of the cart stays.

### The 0% лихва ribbon

The ribbon shows, in UCF red, on the product image (product page) and on product tiles in every theme when all hold:

1. Smart UCF is active and **Show a 0% label on product images** is on.
2. At the product's price today, a promotional offer applies (a promotional scheme row, or the promotional code in default mode).
3. That offer has at least one term SMART offers at 0% interest.

If SMART cannot be reached, no ribbon is shown. Stores without the switch see no change. Since 10 November 2026 the ribbon shows in every theme; before that only a few themes, such as Zora, showed it.

### A cart of several products

The whole cart is financed under one code. Each product is matched at the cart total, and the cart gets an offer only when every product agrees. Codes that differ only by product group (same terms and interest in SMART, same down-payment rule, e.g. *POS WHT 103* and *POS TV 103*) now count as agreeing: the application goes under the code and terms of the most valuable product. When products still disagree the shopper sees *"Кандидатстването за кредит не може да бъде извършено с тези продукти заедно. Моля, разделете поръчката."*; when no code covers the cart, *"Няма налична оферта за изплащане за тази сума."*

## Related

- [[payment-providers-smart-ucf]] — hub.
- [[smart-ucf-financing]] — the switches behind everything on this page.
- [[smart-ucf-schemes]] — which products get which offer.
- [[smart-ucf-codes]] — codes SMART stopped offering give no offer and no ribbon.
- [[product-detail-layout]] — the product page regions.
- [[checkout-step-payment]] — the **Buy on credit** group at checkout.
- [[payment-providers-fusion-pay]] — its product-page buttons open the calculator the same way.

## Open questions

- None.
