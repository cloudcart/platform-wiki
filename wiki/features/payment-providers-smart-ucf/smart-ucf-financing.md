---
type: feature
nav_path: "Settings → Payment methods → Smart UCF → Financing"
route_name: apps.smart_ucf.financing
route_path: /admin/payment-providers/smart_ucf/financing
aliases: ["UCFin Financing tab", "Smart UCF financing settings", "Default online product code", "Promotional online product code", "Product page buttons", "UCF buttons on product page", "Show a 0% label on product images", "UCF calculator layout", "UCF banner", "Quick application", "Финансиране", "Бутони на продуктовата страница", "Купи на изплащане", "Купи на изплащане 0%", "Етикет 0% лихва", "КОП по подразбиране", "Провери в SMART и запази"]
tags: [paymentproviders, payment-providers, smart-ucf, ucfin, credit, installments, unicredit, bulgaria, storefront]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 1
---

> Part of [[payment-providers-smart-ucf]]. See the hub for the other tabs.

# Smart UCF — Financing tab

## Purpose

The **Financing** tab decides how the store finances its products with UniCredit Consumer Financing: which online product code (КОП) applies, whether promotional (0%) financing is offered, how the customer applies, what the product page and the credit calculator show, and whether a down payment can be entered. Every save is checked against what UCF holds for the store in SMART (UCF's system) before anything is stored.

### Aspect pages

- [[smart-ucf-financing-smart-check]] — what a save checks with SMART and the warnings for dropped codes and terms.

## Where to find it

Settings → **Payment methods** → **Smart UCF** → **Financing** tab (`/admin/payment-providers/smart_ucf/financing`). The tabs are Overview, Settings, **Financing**, **Online product codes**, **Standard schemes**, **Promotional schemes**.

A store still on the old category mapping and promotions sees a **Convert the current setup first** notice instead of the form, with a **Convert to schemes** button. Customers keep seeing the same offers after the conversion, and the old **Category mapping** and **Promotions** tabs stay only until it is done.

## What the merchant can do here

- Choose the **working mode**: one default code for every product, or schemes by category and product.
- Set the **default code**, its terms and its amount range.
- Switch **promotional financing** on, set its code (default mode), and switch on the **0% label on product images**.
- Choose **how customers apply** from the calculator.
- Show or hide **UCF's buttons on product pages**.
- Choose the **calculator layout** and **UCF banner**.
- Allow or forbid a **down payment**.
- See which saved settings SMART no longer accepts, and jump to the schemes that need fixing.

## Settings & fields

| Card → field | What it does | Notes |
|---|---|---|
| **Working mode** → **How the store chooses the online product code** | **Default code for every product**, or **Schemes by category and product** (a product's own scheme first, then its category's). | In scheme mode a switch **Use the default code for products no scheme covers** appears. |
| **Default online product code** → **Code**, **Terms (months)**, **Amount from**, **Amount to** | The code that finances products in default mode (and the fallback in scheme mode). | Required in default mode. Terms left empty = every term SMART offers for the code. Empty "Amount to" = up to the maximum financed amount. |
| **Promotional online product code** → **Offer promotional financing** | Shows a separate **Купи на изплащане 0%** button wherever a promotional code applies. | Until the store saves this tab, it follows CloudCart's platform setting, which is off by default (CloudCart can change it for every store at once). |
| … → **Code**, **Terms (months)**, **Amount from/to**, **Mandatory down payment** | The promotional code in default mode. With mandatory down payment the customer pays the price divided by the number of months up front and cannot change it. | In scheme mode the promotional codes come from the [[smart-ucf-schemes\|Promotional schemes]] tab. |
| … → **Show a 0% label on product images** | Puts a red **0% лихва** ribbon on the product image wherever a promotional offer with an interest-free term applies at the product's price. | Shown only while promotional financing is on. See [[smart-ucf-storefront]]. |
| **How customers apply** → **From the credit calculator** | **Add to cart and continue in the checkout**, **Quick application for the one product**, or **Both, the customer chooses**. | With the quick application the customer applies for that one product from the product page: delivery and contact details on the checkout page, then UCF's site. The cart's other contents stay in the cart. |
| **Product page buttons** → **Show UCF's buttons with the monthly installment on product pages** | A standard button, and a separate 0% button wherever a promotional offer applies. Each opens the credit calculator. | Shown only in themes with a place for a credit button on the product page. Until the store saves this tab, it follows CloudCart's platform default, which is on. |
| **Storefront calculator** → **Layout** | **Table with every term**, or **UCF's layout, one term at a time** (a dropdown of terms, standard and promotional offers as two tabs). | |
| … → **UCF banner** | A banner on top of the calculator: none, standard, or one per trade (air conditioning and heating, ATVs, bicycles, furniture, garden, motorcycles, tyres). | |
| **Down payment** → **Let customers enter a down payment** | Whether the customer may pay part up front. | A promotional offer with a mandatory down payment always asks for one. |
| **Check with SMART and save** | Saves the tab. | Success: *"Saved. SMART confirmed the configuration."* |

## Business rules

### The SMART check and dropped codes

Every save is checked against SMART, and nothing is saved when a code or term does not match; every time the tab opens, the saved settings and all scheme rows are checked again and SMART's dropped codes and terms are flagged. The messages and warnings are on [[smart-ucf-financing-smart-check]].

### When the defaults apply

In default mode every product is financed with the default code, and with the promotional code when one is set. In scheme mode the defaults are used only for products no scheme covers, and only when **Use the default code for products no scheme covers** is on. The scheme tabs warn when their rows are not used: see [[smart-ucf-schemes]].

### Platform limits

Amounts and terms can only narrow CloudCart's platform limits for the module: by default 75 to 25,000 EUR and 3 to 36 months, with 12 months as the default term. These are the code's defaults (the amount limits are UCF's own limits for goods credit, in the code since 26 October 2026); CloudCart can change them for every store at once.

## Related

- [[payment-providers-smart-ucf]] — hub.
- [[smart-ucf-financing-smart-check]] — the SMART check on save and the dropped-code warnings.
- [[smart-ucf-codes]] — the codes that can be chosen here.
- [[smart-ucf-schemes]] — standard and promotional schemes, import and export.
- [[smart-ucf-storefront]] — the buttons, calculator and 0% ribbon this tab controls.
- [[product-detail-layout]] — where the credit buttons sit on the product page.

## Open questions

- The Bulgarian admin labels of this tab: not in the code or any translation seed; the admin reads them from its production translation table. The Bulgarian names in the aliases (**Финансиране**, **КОП по подразбиране**, **Провери в SMART и запази**) are the wording of CloudCart's Bulgarian help article for the module, not confirmed against the screen; **Бутони на продуктовата страница** and **Етикет 0% лихва** are search wordings only.
- Whether CloudCart has changed the platform defaults in production. The code's defaults are 75 to 25,000 EUR, 3 to 36 months, a 12-month default term, promotional financing off, product-page buttons on and down payment allowed; values CloudCart staff saved override them for every store and exist only in the production database (no migration or seeder sets them).
