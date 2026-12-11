---
type: storefront-page
nav_path: "Storefront → New checkout → Payment"
route_name: "— (new checkout, no platform route name)"
route_path: /checkout/v2/c/{id}
themes_using: []
aliases: ["New checkout payment", "Checkout v2 payment", "Плащане", "Всички транзакции са защитени и шифровани.", "Изберете план за изплащане", "Брой вноски", "Месечна вноска", "ГПР", "Общо за плащане", "Използване на", "Искам фактура", "Данни за фактура", "ЕИК/Булстат или ЕГН", "МОЛ", "ДДС номер", "Плати сега"]
tags: [storefront, checkout, checkout-v2, payment, cloudcart-pay, express-checkout, credit, wallet, invoice]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 3
---

# New checkout — Payment

## Purpose

The **Payment** section of the [[checkout-v2|new checkout]]: which payment methods the buyer sees and when, the CloudCart Pay card form and express buttons (in brief), methods paid on a provider's page, instalment credit, the customer's wallet, and the invoice request at the end of the section.

> Part of [[checkout-v2]]. See the hub for the other parts of the new checkout (entry, contact, delivery, summary, order and Thank you, tracking).

## URL & route

The section is part of the one checkout page, `/checkout/v2/c/{id}`. It has no address of its own. The order button and what follows it are on [[checkout-v2-order-thank-you]].

## How it loads

The section is titled **Payment** (Плащане), with the line *"All transactions are secure and encrypted."* (Всички транзакции са защитени и шифровани.) under it.

The methods appear only once the platform can tell which ones the cart may use:

| Situation | What the section says |
|---|---|
| No delivery chosen yet | *"Choose a shipping method to view the payment methods."* |
| Delivery chosen, no e-mail yet | *"Enter your email to view the payment methods."* |
| No delivery and no e-mail yet | *"Enter your email and choose a shipping method to view the payment methods."* |
| A cart with nothing to deliver, no billing address yet | *"Enter your billing address to view the payment methods."* |
| No method fits the order | *"No payment method is available for this order."* |

The list is the platform's own filtered list: the order total, each method's amount limits, category restrictions, whether the chosen courier collects cash, and the courier's own allowed methods. A subscription cart gets only the methods enabled for subscriptions; credit is offered for a cart that is delivered, in a store that does not hide the billing address. When the buyer changes the destination, the rows stand as placeholders until the new delivery is priced, so methods of the old destination are never offered. The merchant's **default** payment method is chosen in advance when the cart is offered it, otherwise the first method in the list. A default that is a credit method is passed over for the first method, since credit needs a plan ([[settings-cart-payment-shipping-defaults]]).

## What the customer sees

### Each method's row

- The method's name and logo, as set in [[settings-payment-providers]].
- A small badge when the merchant attached something to the method: *"Free delivery"* (Безплатна доставка), *"Discount 5%"* (Отстъпка) or *"Surcharge …"* (Надбавка).
- When chosen, the merchant's description of the method under it, unless the store hides payment descriptions.
- A method paid on the provider's page says *"After you complete your order, you'll be taken to the payment page."*

### CloudCart Pay and express wallets

Choosing **CloudCart Pay** opens the card form inside its row, and the order button then reads **Pay now** (Плати сега). CloudCart Pay's Apple Pay and Google Pay buttons can also sit at the top of the page under *"Express checkout"* (Експресно плащане). Both are on [[checkout-v2-cloudcart-pay]].

### Methods paid on the provider's page

Card gateways other than CloudCart Pay, and other online methods, are paid after the order: the buyer is sent to the provider's page and then comes back to the new checkout. Where the buyer lands afterwards is on [[checkout-v2-order-thank-you]].

### Instalment credit

A credit or leasing method opens the creditor's own plans in its row:

- **Number of instalments** (Брой вноски) — options read *"{months} instalments of {amount} (APR {rate}%)"*.
- Under the chosen plan: **Monthly instalment** (Месечна вноска), **APR** (ГПР) and **Total to pay** (Общо за плащане), every figure from the creditor.
- *"No instalment plan for this amount."* when the creditor has none for the cart.
- Ordering without a plan: *"Choose an instalment plan."*

No down payment is asked. The credit application carries the buyer's names, phone and e-mail from the checkout. After the order the buyer goes to the creditor. Creditors and their plans are set up per provider (see [[payment-providers]]).

### The customer's wallet

A signed-in customer with money in the store's wallet sees one box above the methods: *"Use {wallet}"* (Използване на …) with the balance at its end. Ticked, the wallet pays all it can and the summary shows how much. When it covers the whole order, no method is asked: *"Your order is covered in full by {wallet}."*. Wallet top-up and gift-card carts never reach the new checkout, and subscription carts get no wallet box. See [[virtual-wallet-checkout]].

### Invoice and company

At the end of the section, for a cart that is delivered, the buyer can tick **I need an invoice** (Искам фактура), *"To a company or a person, with its registration number"*. Where the store requires a billing address the block is always open, titled **Invoice details** (Данни за фактура).

- Company fields, each hidden, optional or required as set in [[settings-cart-checkout-fields]]: **Company** (Фирма), **Company ID (EIK/Bulstat) or personal ID** (ЕИК/Булстат или ЕГН), **Accountable person** (МОЛ), **VAT number** (ДДС номер).
- With **Validate VAT number from VIES service** on, the VAT number is checked in VIES and a number VIES does not confirm is refused.
- The billing address: **Same as the delivery address** or **Use a different billing address**. A delivery to an office, a locker or a store has no address to share, so the buyer types one.

## Storefront behaviour

- The section waits for the delivery: when the buyer changes the address or courier, the payment rows are replaced together with the courier rows and come back for the new destination.
- A buyer back from a provider's page without paying sees *"The payment was not completed. Try again or choose another method."* above the methods.
- The checkout reports the chosen method to Google Analytics as `add_payment_info` ([[checkout-v2-tracking]]).

## JavaScript behaviour

The page is a single-page app; there are no theme hooks or `cc.*` events here. A merchant checkout block with the placement `payment` shows at the end of this section, after the invoice block ([[checkout-v2-summary-offers]]).

## Customisations available to the merchant

- Methods, their names, logos, descriptions, amount limits and discounts: [[settings-payment-providers]].
- Company fields and VIES: [[settings-cart-checkout-fields]]. Colours and corners: [[settings-cart-checkout-appearance]].

## Theme variations

None. The new checkout does not use the store's theme; its look comes from the appearance editor.

## Known issues / by-design vs bug

- No payment methods before a courier is chosen is by design: the platform's list depends on the courier.

## Related

- [[checkout-v2]] — hub.
- [[virtual-wallet-checkout]] — the wallet.
- [[settings-cart-checkout-fields]] — company fields and VIES.
- [[checkout-step-payment]] — the old checkout's payment step.

## Open questions

_None._
