---
type: storefront-page
nav_path: "Storefront → New checkout → Payment → CloudCart Pay card form and express wallets"
route_name: "— (new checkout, no platform route name)"
route_path: /checkout/v2/c/{id}
themes_using: []
aliases: ["New checkout card form", "Checkout v2 CloudCart Pay", "New checkout Apple Pay", "New checkout Google Pay", "Експресно плащане", "Плати сега", "Плащането с карта не е достъпно в момента", "Плащането не беше прието", "Сумата се промени. Потвърдете плащането отново."]
tags: [storefront, checkout, checkout-v2, payment, cloudcart-pay, apple-pay, google-pay, express-checkout]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 3
---

# New checkout — CloudCart Pay card form and express wallets

## Purpose

How CloudCart Pay works in the [[checkout-v2|new checkout]]: the card form that opens inside the CloudCart Pay row of the payment section, and the Apple Pay and Google Pay buttons at the top of the page that place and pay the order in one step.

> Part of [[checkout-v2]]. The rest of the payment section (the method list, redirect providers, credit, the wallet, the invoice) is on [[checkout-v2-payment]].

## URL & route

Both live on the checkout page, `/checkout/v2/c/{id}`. They have no address of their own.

## How it loads

- **The card form** opens when the buyer chooses CloudCart Pay. The payment methods appear only after a delivery is chosen and the checkout has the buyer's e-mail ([[checkout-v2-payment]]), so the form is never opened without them.
- **The express buttons** are drawn with the page. Each button appears once the device confirms it has that wallet; a wallet the browser does not have (Apple Pay outside Safari, for example) never shows.

## What the customer sees

### The card form

Inside the CloudCart Pay row, for guests and signed-in customers alike: the card details and the cardholder's name. It does not ask for an e-mail. With **Save Customer Card** on, a signed-in customer is offered the cards saved before and can save the new one; for a subscription cart the card is kept whatever the switch says, so it can be charged again ([[cloudcart-pay-save-card]]). The form takes the checkout's accent colour, font and corners from the [[settings-cart-checkout-appearance|appearance editor]]. The merchant's description of the method shows under the form.

- The order button reads **Pay now** (Плати сега) instead of **Complete order**.
- If the form cannot be opened: *"Card payment is not available right now. Choose another method."* (Плащането с карта не е достъпно в момента. Изберете друг метод.)
- A refused card: *"The payment was not accepted. Check the card details or try another card."*
- If the order found the total changed after the form was prepared: *"The total changed. Confirm the payment again."*
- Apple Pay or Google Pay inside the form: the order is placed first, then the wallet's sheet opens. A tap with checkout fields still missing shows *"Fill in the marked fields and press {wallet} again."*. Wallets that already have their own buttons at the top of the page are not repeated in the form.

### The express buttons

At the top of the page, under the heading *"Express checkout"* (Експресно плащане), with *"or"* (или) under them. They show when all of these hold:

- CloudCart Pay is active and the merchant has **Express checkout in the cart** on. That one switch covers the cart page, the cart side panel and the new checkout ([[cloudcart-pay-express-placements]]);
- the cart is not empty, holds no subscription and is above the store's minimum order;
- for a guest: the cart holds no digital product and the store does not sell to registered customers only;
- the device has the wallet.

The buttons follow the merchant's choice of wallets, their order, layout, colour, height and corners ([[cloudcart-pay-express-button-settings]]).

The wallet's sheet asks for the e-mail and phone, and for the delivery address (when nothing is shipped, the billing address, unless the store hides it). The store prices its couriers for that address, and the order is placed and paid in one step; the buyer then lands on Thank you ([[checkout-v2-order-thank-you]]).

- Where the store asks for consents before a wallet pays, an unticked consent shows *"Accept the terms below and press {wallet} again."*
- A failure shows *"The payment did not go through. Try again or pay below."*

More on the sheet itself: [[cloudcart-pay-express-wallet-sheet]].

## Storefront behaviour

- **Nothing is charged before the order exists.** On **Pay now** the order is created and tied to the payment first, then the card is charged in the form. The order completes when the payment does, also if the buyer's page closes; the buyer's e-mails go out then ([[cloudcart-pay-checkout-payment-session]]).
- **The total moves, the form follows.** The form is prepared for the total as it stands and prepared again when the total changes (a courier or a discount code). A charge already under way is not interrupted. While a new destination is being priced the form waits, so it is not prepared for a total without delivery.
- **A refused charge keeps the order.** Pressing **Pay now** again pays the same order.
- **One wallet at a time.** While one wallet's order is being placed, a tap on the other is refused, so no second order is made.
- **The amounts come from the store.** The wallet's sheet shows the subtotal, the delivery for the chosen courier and the total as the store prices them.

## JavaScript behaviour

The card form and the buttons are CloudCart Pay's own secure frames inside the page. Card details are typed into them and never reach the store. There are no theme hooks or `cc.*` events.

## Customisations available to the merchant

- CloudCart Pay itself and the express buttons: [[payment-providers-cloudcart-pay-settings]] and [[cloudcart-pay-express-checkout]].
- The form's colours and corners: [[settings-cart-checkout-appearance]].

## Theme variations

None. The new checkout does not use the store's theme.

## Known issues / by-design vs bug

- The card form always opens inside its row in the new checkout. The CloudCart Pay **Popup window** option applies to the old checkout ([[cloudcart-pay-checkout-flow]]).
- No button for a wallet the buyer's device or browser does not offer is by design: the device decides which wallets exist.

## Related

- [[checkout-v2]] — hub.
- [[payment-providers-cloudcart-pay]] — CloudCart Pay.
- [[cloudcart-pay-checkout-flow]] — the card form in the old checkout.
- [[cloudcart-pay-express-checkout]] — express buttons on the storefront.
- [[cloudcart-pay-apple-pay-domain]] — Apple Pay on the store's domain.

## Open questions

_None._
