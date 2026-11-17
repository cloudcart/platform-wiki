---
type: feature
nav_path: "Settings → Payment methods → CloudCart Pay → Settings"
route_name: apps.cloudcart_pay.settings
route_path: /admin/payment-providers/cloudcart_pay/settings
aliases: ["CloudCart Pay settings", "CloudCart Pay configuration", "Save customer card CloudCart Pay", "CloudCart Pay inline or popup", "CloudCart Pay payment page", "CloudCart Pay digital wallets", "Turn off Apple Pay CloudCart Pay", "Turn off Google Pay in card form", "Настройки CloudCart Pay", "Показване при плащане", "Дигитални портфейли"]
tags: [paymentproviders, payment-providers, cloudcart-pay]
plan_gates: []
created: 2026-05-21
updated: 2026-11-17
source_count: 5
---
# CloudCart Pay — Settings

## Purpose

The **Settings** tab of CloudCart Pay is where the merchant decides how the method behaves at checkout: whether customers can save cards, whether the card fields sit inline on the checkout page, open in a popup or on a separate payment page, whether Apple Pay and Google Pay are offered in the card form, and where the express buttons appear, with which wallets, to which delivery countries and whether they first ask for the checkout's agreements. It also shows which CloudCart Pay account the store is linked to and whether the store domain is registered for Apple Pay. There are no API keys or test/live switches here.

### Aspect pages

- [[cloudcart-pay-settings-rules]] — defaults for older stores, wallets per place, no credentials, what is saved, staff access.

## Where to find it

Settings → Payment methods → CloudCart Pay → **Settings** tab. Address: `/admin/payment-providers/cloudcart_pay/settings`.

## What the merchant can do here

- **See the connected account** and open the onboarding with **Manage Onboarding**, or start it with **Start Onboarding**.
- **Check and register the Apple Pay domain** — [[cloudcart-pay-apple-pay-domain]].
- **Turn Save Customer Card on or off** — [[cloudcart-pay-save-card]].
- **Set up express checkout**: on or off for product pages, the cart and the checkout, its own Apple Pay and Google Pay switches, delivery countries, the checkout agreements, and the look of the buttons — [[cloudcart-pay-express-button-settings]].
- **Turn Apple Pay and Google Pay on or off in the card form** (inline, popup, payment page), apart from the express buttons.
- **Choose the card form display**: inline, popup ([[cloudcart-pay-checkout-flow]]) or a payment page ([[cloudcart-pay-hosted-page]]).
- **Edit the standard fields** every payment method has: logo, title and description, minimum and maximum order amount, discount.

## Settings & fields

| Field / box | What it does | Default | Notes |
|---|---|---|---|
| **Connected Account** (Свързан акаунт) | The ID of the CloudCart Pay account the store is linked to, with **Manage Onboarding** (Управление на регистрацията). | — | Without an account the card reads **No connected account yet.** (Все още няма свързан акаунт.) with **Start Onboarding** (Започване на регистрацията). |
| **Apple Pay domain** (Домейн за Apple Pay) | The store domain, **Registered** / **Not registered**, and **Register domain** / **Re-register**. | — | Shown once an account is connected. See [[cloudcart-pay-apple-pay-domain]]. |
| **Save customer card** box → **Save Customer Card** | Signed-in customers can save their card and reuse it. | **On** | See [[cloudcart-pay-save-card]]. |
| **Express checkout** box (Експресно плащане) | Three switches for the placements, **Google Pay express button** and **Apple Pay express button**, **Delivery countries**, **Ask for the checkout agreements before paying**. | Product pages on, cart on, checkout off; both wallets on; all countries; agreements off | See [[cloudcart-pay-express-button-settings]]. |
| **Digital wallets** box (Дигитални портфейли) | The look of the express buttons: wallet order, layout, height, corner radius, theme. | Google Pay first, side by side, default size, black | See [[cloudcart-pay-express-button-settings]]. |
| **Checkout display** box (Показване при плащане) → **Card form display** | **Inline card fields** (Вградено) — the card fields inside the checkout page; **Popup window** (Изскачащ прозорец) — the card form opens after the complete-order button; **CloudCart Pay payment page** — the shopper is sent to a separate page ([[cloudcart-pay-hosted-page]]). | **Inline card fields** | Required; an empty value shows *"Card form display is required"*. |
| **Checkout display** box → **Google Pay**, **Apple Pay** | Offers each wallet in the card form: inline, popup and payment page. | On, On | The express buttons have their own switches. While the store domain is not verified, Apple Pay is left out of the store and the switch cannot be turned on. See [[cloudcart-pay-apple-pay-domain]]. |
| **Logo / Title / Description** | The method's label at checkout. | Provider defaults | Free to change. |
| **Amount (min / max)** | Order totals for which CloudCart Pay is offered. | Empty | Standard field. |
| **Discount** | A discount when the customer pays with CloudCart Pay. | None | Standard field. |
| **Active** (page header) | Turns the method on or off at checkout. | Off | Checked on every switch-on — see [[cloudcart-pay-activation-gate]]. |

Box help texts, verbatim:

- Save customer card — *"Enable saving customer cards for future purchases"*.
- Express checkout — *"Show Apple Pay / Google Pay express checkout buttons on product pages, and optionally in the cart and the checkout, so shoppers can pay in one tap without filling in the checkout. Choose which wallets show as express buttons, apart from the ones in the card payment form. You can also limit the countries shoppers can choose a delivery address in."*
- Digital wallets — *"The look of the Apple Pay / Google Pay express checkout buttons: which wallet comes first, the button layout, height, corner radius and theme."*
- Checkout display — *"Choose whether the card fields render directly in the checkout page, in a popup after clicking the complete order button, or on a CloudCart Pay payment page the customer is sent to, and whether Apple Pay and Google Pay show in the card form. The payment page needs no Apple Pay verification of your store domain. The express checkout buttons have their own wallet settings."*

## Business rules

### Defaults, wallets per place, saving and access

A store that never saved the tab gets the defaults in the table above (a value the merchant switched off stays off). The card form and the express buttons have **separate wallet switches**, so Apple Pay can stay an express button and be left out of the card form. There are no keys and no test/live switch, a save stores only this tab's settings, and the tabs open only for staff whose role allows the payment methods settings. The rules in full: [[cloudcart-pay-settings-rules]].

### Plan

No plan gate is declared for CloudCart Pay.

## Related

- [[payment-providers-cloudcart-pay]] — hub.
- [[cloudcart-pay-settings-rules]] — defaults, wallets per place, saving and staff access.
- [[payment-providers-cloudcart-pay-onboarding]] — where the connected account is created or linked.
- [[cloudcart-pay-checkout-flow]] — inline and popup card forms at checkout.
- [[cloudcart-pay-hosted-page]] — the payment page.
- [[cloudcart-pay-save-card]] — saved cards.
- [[cloudcart-pay-express-checkout]] — express checkout.
- [[cloudcart-pay-express-button-settings]] — every field of the Express checkout and Digital wallets boxes.
- [[cloudcart-pay-apple-pay-domain]] — the Apple Pay domain card.
- [[cloudcart-pay-activation-gate]] — the Active switch.
- [[payment-providers-cloudcart-pay-transactions]] — the resulting card payments.
- [[settings-payment-providers]] — the payment methods list.
- [[settings-staff]] — staff roles and permissions.

## Open questions

- Bulgarian labels of the **Save Customer Card** switch and of the **Card form display** options as shown on screen (the Bulgarian names above come from the merchant help article).
