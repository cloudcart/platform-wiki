---
type: feature
nav_path: "Settings → Payment methods → CloudCart Pay → Settings → Express checkout"
route_name: apps.cloudcart_pay.settings
route_path: /admin/payment-providers/cloudcart_pay/settings
aliases: ["CloudCart Pay express checkout", "Express checkout", "Express checkout on product pages", "Apple Pay button on product page", "Google Pay button on product page", "Apple Pay button in the cart", "Google Pay button in the cart", "Buy now with Apple Pay", "One tap checkout", "Експресно плащане", "Експресно плащане в продуктовите страници", "Експресно плащане в количката", "Плащане с един клик", "Бутон Apple Pay в продукта", "Бутон Google Pay в количката", "We don't deliver to", "Не доставяме до", "Express checkout terms and conditions", "Please accept the terms below", "Общи условия при експресно плащане"]
tags: [paymentproviders, payment-providers, cloudcart-pay, express-checkout, apple-pay, google-pay]
plan_gates: []
created: 2026-10-06
updated: 2026-12-11
source_count: 4
---

> Part of [[payment-providers-cloudcart-pay]]. See the hub for the other aspects (account model, activation gate, checkout flow, Apple Pay domain, refunds, saved card) and the six tabs.

# CloudCart Pay — express checkout

## Purpose

Express checkout puts **Apple Pay and Google Pay buttons** on the product page, in the cart, on the checkout page, and in the gift card and wallet top-up forms, so a shopper pays in one tap from the wallet sheet without filling in the checkout. What each placement pays for is on [[cloudcart-pay-express-placements]]; the switches and the look of the buttons are on [[cloudcart-pay-express-button-settings]].

### Aspect pages

- [[cloudcart-pay-express-wallet-sheet]] — what the wallet sheet asks, how couriers and the total are set, which addresses are refused.

## Where to find it

- The settings: Settings → Payment methods → CloudCart Pay → **Settings** tab → **Express checkout** box (Експресно плащане). Address: `/admin/payment-providers/cloudcart_pay/settings`.
- The buttons: the storefront pages listed on [[cloudcart-pay-express-placements]].

## What the merchant can do here

- **Turn express checkout on or off** for product pages, the cart and the checkout.
- **Choose the wallets, the look, the delivery countries and the agreements prompt** ([[cloudcart-pay-express-button-settings]]).

## Settings & fields

| Switch | Default | Placement |
|---|---|---|
| **Express checkout on product pages** (Експресно плащане в продуктовите страници) | On | Product page, quick view, gift card form, wallet top-up form. Also the master switch for the two below. |
| **Express checkout in the cart** | On | Cart page and cart side panel. |
| **Express checkout in the checkout** | Off | Checkout page. |

The other settings are on [[cloudcart-pay-express-button-settings]].

## Business rules

### When the buttons appear

All of these must hold:

- the CloudCart Pay method is **Active** and a connected account is linked;
- the placement's switch is on;
- at least one wallet is usable: **Google Pay express button** switched on, or **Apple Pay express button** switched on and usable on the store's domain ([[cloudcart-pay-apple-pay-domain]]). The card form's own wallet switches do not count; with no usable wallet the settings show a **Not shown** notice.

On the page, the buttons hide themselves when the shopper's device or browser offers no wallet; which devices and browsers offer Google Pay or Apple Pay is the wallet's decision. Google Pay has no domain registration step in CloudCart; only Apple Pay does.

### Who can buy

- **Guests** do not see the buttons when the product or cart is digital, or when the store sells to registered customers only ([[settings-cart]]).
- **A buyer who is not signed in, whose wallet e-mail belongs to an account:** the order is placed on that account. With a new e-mail it is a guest order, with the name from the wallet.
- **Selling plans:** the buttons show for a signed-in customer with a plan selected, and stay hidden from guests. Renewals are charged to the card that paid ([[cloudcart-pay-save-card]]).

### The wallet sheet, couriers and refused addresses

The sheet always asks for an e-mail and a phone number, and a shipping address when something ships. Couriers that deliver to an address are quoted live, cheapest first (no office or locker delivery), and the store works out the final amount. Addresses outside **Delivery countries**, with no courier, or with no city or postcode are refused before anything is charged. Details and messages: [[cloudcart-pay-express-wallet-sheet]].

### The checkout's agreements

With **Ask for the checkout agreements before paying** on, and the store having terms or policies the checkout asks for, the buttons take no payment until the shopper accepts them. A wallet sheet opens on the tap itself, so it cannot wait for a box to be ticked: the first tap shows, under the buttons, the checkout's own boxes (the terms pages, or the GDPR app's **Completing an order** policies, and the marketing opt-in) with *"Please accept the terms below, then tap Apple Pay or Google Pay again to pay."* (Моля, приемете условията по-долу и натиснете отново Apple Pay или Google Pay, за да платите.), and scrolls them into view. Ticking the required boxes unlocks the buttons; unticking one locks them again. The order step refuses an order without them, before anything is created or charged. What the shopper accepted is recorded as at checkout: a row in the GDPR app's acceptance log (form `submit_payment`, tied to the customer, e-mail and time, not to an order number), or the marketing opt-in on the customer ([[apps-gdpr-policy-forms]], [[settings-cart-marketing-consent]]).

With the switch off (the default), or a store with no agreements, the buttons pay at once and nothing is recorded.

### The order and the payment

When the shopper confirms in the wallet:

1. The order is created with the chosen courier option, and the address is saved on the customer. As with a checkout order, it then counts as a new order: the `order.created` webhook ([[settings-hooks]]), the merchant's new-order e-mail and the installed apps that act on new orders (invoicing, ERP, couriers) all receive it, before the charge.
2. The payment is taken on the merchant's connected account. If the card issuer asks for 3-D Secure, the check is completed there.
3. The shopper is sent to the order's confirmation page.

An express session stays payable for 2 hours, like other CloudCart Pay payments. If something fails, the wallet shows the payment as failed. A refusal by the store shows the store's own message; an error raised by the wallet itself (Google's or Apple's sheet) or by CloudCart Pay's payment component is shown with that party's own text, which CloudCart does not write. An express payment saves the card only for a selling-plan order ([[cloudcart-pay-save-card]]). The payment status then updates like any other CloudCart Pay payment ([[cloudcart-pay-refunds-webhooks]]).

### Headless storefronts

Headless storefronts show the same buttons through the Storefront API, with some rules of their own: see [[headless-cloudcart-pay]].

## Related

- [[payment-providers-cloudcart-pay]] — hub.
- [[cloudcart-pay-express-wallet-sheet]] — the wallet sheet, couriers, refused addresses.
- [[cloudcart-pay-express-placements]] — where the buttons show and what each pays for.
- [[cloudcart-pay-express-button-settings]] — the switches and the look of the buttons.
- [[payment-providers-cloudcart-pay-settings]] — the Settings tab.
- [[cloudcart-pay-checkout-flow]] — the regular checkout with CloudCart Pay.
- [[cloudcart-pay-apple-pay-domain]] — Apple Pay domain registration.
- [[cloudcart-pay-save-card]] — which payments save the card.
- [[headless-cloudcart-pay]] — express and wallets on headless storefronts.

## Open questions

- Bulgarian labels of the newer switches and look settings (production translation table).
