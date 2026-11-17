---
type: feature
nav_path: "Settings → Payment methods → CloudCart Pay → Settings → Express checkout"
route_name: apps.cloudcart_pay.settings
route_path: /admin/payment-providers/cloudcart_pay/settings
aliases: ["Express checkout settings", "Express button look", "Google Pay express button", "Apple Pay express button", "Express buttons Not shown", "Delivery countries express", "Chosen countries", "By shipping zones", "Ask for the checkout agreements before paying", "Wallet order", "Button layout", "Button height", "Button corner radius", "Button theme", "Google Pay first", "Apple Pay first", "Настройки на експресното плащане", "Държави за доставка при експресно плащане", "Вид на бутоните Apple Pay", "Цвят на бутона Google Pay"]
tags: [paymentproviders, payment-providers, cloudcart-pay, express-checkout, apple-pay, google-pay]
plan_gates: []
created: 2026-11-03
updated: 2026-11-17
source_count: 2
---

> Part of [[payment-providers-cloudcart-pay]]. See the hub for the other aspects; the general rules of the buttons are on [[cloudcart-pay-express-checkout]].

# CloudCart Pay — express checkout settings

## Purpose

The **Express checkout** box on the CloudCart Pay Settings tab turns the Apple Pay and Google Pay express buttons on for each placement, chooses which wallets they show, limits the delivery countries and can make them ask for the checkout's agreements first; the **Digital wallets** box under it sets how they look. This page lists every field, its values and its default. The Express checkout box's help text: *"Show Apple Pay / Google Pay express checkout buttons on product pages, and optionally in the cart and the checkout, so shoppers can pay in one tap without filling in the checkout. Choose which wallets show as express buttons, apart from the ones in the card payment form. You can also limit the countries shoppers can choose a delivery address in."*

### Aspect pages

- [[cloudcart-pay-express-countries-agreements]] — how delivery countries are limited and refused, and which agreements the buttons ask for.

## Where to find it

Settings → Payment methods → CloudCart Pay → **Settings** tab → **Express checkout** box (Експресно плащане), and the **Digital wallets** box (Дигитални портфейли) below it for the look. Address: `/admin/payment-providers/cloudcart_pay/settings`.

## What the merchant can do here

- **Turn each placement on or off.**
- **Choose the wallets** of the express buttons, apart from the card form's.
- **Limit the delivery countries** of the wallet sheet.
- **Ask for the checkout's agreements** before the buttons pay.
- **Set the order of the wallets** and whether the buttons sit side by side or stacked.
- **Set the height, the corner radius and the theme** of the buttons.

## Settings & fields

### Express checkout box

| Label | Values | Default |
|---|---|---|
| **Express checkout on product pages** (Експресно плащане в продуктовите страници) | On / Off | On |
| **Express checkout in the cart** | On / Off | On |
| **Express checkout in the checkout** | On / Off | Off |
| **Google Pay express button** | On / Off | The store's earlier **Google Pay** switch; on if never saved |
| **Apple Pay express button** | On / Off | The store's earlier **Apple Pay** switch; on if never saved |
| **Delivery countries** | **All countries**, **Chosen countries**, **By shipping zones** | All countries |
| **Countries** | A list of countries; shown with **Chosen countries** | Empty |
| **Ask for the checkout agreements before paying** | On / Off | Off |

Help texts, verbatim:

- **Delivery countries** — *"The countries a customer can pick a delivery address in when paying with the express buttons. An address in any other country is refused."*
- **Ask for the checkout agreements before paying** — *"On the first tap of an express button, shoppers see under the buttons the same terms and policies the checkout asks for when the order is placed. The wallet opens once they accept them. Nothing is shown when the store has none."*

When express checkout is on but no wallet can show as an express button, a **Not shown** badge appears with *"The express buttons are not shown: turn on Google Pay or Apple Pay for them."*, or, when only Apple Pay is on and the domain is not verified, *"The express buttons are not shown: Google Pay is off and Apple Pay waits for Apple to verify the store domain."*

With **By shipping zones**, the box lists the countries under *"Countries from the geo zones of your couriers:"*, or says why every country stays allowed (see [[cloudcart-pay-express-countries-agreements]]).

### Digital wallets box

Help text: *"The look of the Apple Pay / Google Pay express checkout buttons: which wallet comes first, the button layout, height, corner radius and theme."*

| Label | Values | Default |
|---|---|---|
| **Wallet order** | Google Pay first, Apple Pay first | Google Pay first |
| **Button layout** | Side by side, Stacked | Side by side |
| **Button height** | Default, 40 px, 44 px, 48 px, 56 px | Default |
| **Button corner radius** | Default, 0 px, 4 px, 8 px, 12 px, 24 px | Default |
| **Button theme** | Black, White, White with outline | Black |

The **Google Pay** and **Apple Pay** switches in **Checkout display** are for the card form only; they do not affect the express buttons ([[payment-providers-cloudcart-pay-settings]]).

## Business rules

- **The first switch rules the rest.** Every other field of the box shows only while **Express checkout on product pages** is on. With it off, no express button appears anywhere, including the gift card and wallet top-up forms.
- **Defaults apply to stores that never chose.** A store that never saved these settings gets the defaults above, so the product and cart buttons are on. A value the merchant switched off stays off. The two express wallet switches start from the single **Apple Pay** / **Google Pay** switch the store had before they were split, so existing stores kept their buttons.
- **Apple Pay express button** has the same lock as the card form's **Apple Pay**: while the store domain is not verified, it cannot be turned on ([[cloudcart-pay-apple-pay-domain]]).

### Delivery countries and checkout agreements

**Chosen countries** needs at least one country; **By shipping zones** takes the countries of the active couriers' geo zones, and every country stays allowed in the cases listed on the aspect page. An address in another country is refused before anything is charged. With the agreements switch on, the buttons ask for the checkout's own agreements before the wallet opens. Details: [[cloudcart-pay-express-countries-agreements]].

### Look

- **Button theme.** Google Pay has no outline style, so **White with outline** gives plain white on Google Pay and white with an outline on Apple Pay.
- **Default height and radius** are the payment form's own.
- **Saving** needs no key and no check with a provider, as with the rest of this tab ([[payment-providers-cloudcart-pay-settings]]).

## Related

- [[cloudcart-pay-express-checkout]] — when the buttons appear, the wallet sheet, the order.
- [[payment-providers-cloudcart-pay]] — hub.
- [[cloudcart-pay-express-countries-agreements]] — delivery countries and checkout agreements in detail.
- [[cloudcart-pay-express-placements]] — where each switch puts the buttons.
- [[payment-providers-cloudcart-pay-settings]] — the rest of the Settings tab.
- [[cloudcart-pay-apple-pay-domain]] — the Apple Pay lock.
- [[settings-geo-zones]] — the geo zones behind **By shipping zones**.
- [[settings-cart-marketing-consent]] — the checkout's terms pages.
- [[apps-gdpr-policy-forms]] — the GDPR app's **Completing an order** policies.

## Open questions

- Bulgarian labels of the fields other than **Express checkout** (Експресно плащане), **Express checkout on product pages** (Експресно плащане в продуктовите страници) and **Digital wallets** (Дигитални портфейли): these three are in CloudCart Pay's translation seed; the rest are not in the code or any seed, so they live only in the admin's production translation table.
