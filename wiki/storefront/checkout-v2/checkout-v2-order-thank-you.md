---
type: storefront-page
nav_path: "Storefront → New checkout → Placing the order and Thank you"
route_name: "— (new checkout, no platform route name)"
route_path: /checkout/v2/c/{id}/thank-you
themes_using: []
aliases: ["New checkout thank you page", "Checkout v2 order", "Checkout v2 thank you", "Завършване на поръчката", "Плати сега", "Благодарим ви!", "Поръчката ви е приета", "Изпратихме потвърждение на", "Продължете пазаруването", "Изчерпано количество", "Актуализиране на количеството", "Продължете с наличното", "Обратно към количката", "Някои продукти вече не са налични", "Продължете без тях", "Обработваме плащането…", "Потвърдете имейла си, за да поръчате."]
tags: [storefront, checkout, checkout-v2, order, thank-you, stock, emails, payment-return]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 3
---

# New checkout — Placing the order and the Thank you page

## Purpose

What happens in the [[checkout-v2|new checkout]] when the buyer presses the order button: the checks for changed lines, creating and paying the order, the e-mails and order events, the return from a provider, and the **Thank you** page.

> Part of [[checkout-v2]]. See the hub for the other parts of the new checkout.

## URL & route

- The order button is on the checkout page, `/checkout/v2/c/{id}`.
- A buyer back from a provider's page comes to `/checkout/v2/c/{id}/returned`, which forwards at once.
- The Thank you page is `/checkout/v2/c/{id}/thank-you`.

## How it loads

### The order button

The button reads **Complete order** (Завършване на поръчката), or **Pay now** (Плати сега) with CloudCart Pay's card form ([[checkout-v2-cloudcart-pay]]). Until a delivery and a payment method are chosen it looks pale, and a press points to what is missing. The consents the store asks for (terms, GDPR policies) sit above it, and a required one must be ticked: *"Accept the terms to continue"*.

One press makes one order. A second press, or a retry after the connection dropped, gets the same order rather than a second one.

### Lines that changed before the order

**Removed lines.** When a product in the cart was deleted, hidden or made a draft, or its variant is gone, the platform drops that line. Nothing is ordered for less than the page showed: a window *"Some items are no longer available"* (Някои продукти вече не са налични) says the lines were removed and nothing was ordered, with **Continue without them** and **Return to cart**.

**Stock window.** When the stock moved under the cart, or a line is above its maximum or below its minimum quantity, the order is refused and a window lists the lines:

| Case | Title | Buttons |
|---|---|---|
| A line has none left | *"Out of stock"* (Изчерпано количество), the line marked *"Sold out"* | **Continue with what's available**, **Return to cart** |
| A line has fewer left | *"Quantity updated"* (Актуализиране на количеството), the old quantity struck over the one there is | **Continue with what's available**, **Return to cart** |
| Nothing left at all | *"The items in your cart are no longer available."* | **Return to cart** only |

**Continue with what's available** lowers the short lines and removes the sold-out ones; the buyer then orders again. A line over its limit or under its minimum shows the store's own message and is changed in the cart, as in the old checkout ([[settings-cart-limits-enforcement]]).

A members-only store refuses a guest here: *"Sign in to your account to order."*; a store that requires confirmed accounts refuses an unconfirmed one: *"Confirm your e-mail to order."* ([[checkout-v2-contact-sign-in]]).

### Creating the order

The order is built by the same process as in the old checkout ([[checkout-flow-submit-order-creation]]): guest conversion, the marketing opt-in, the recorded consents, the Bumper Offer link, and with the Locations app the stock of the buyer's zone.

It is then announced as in the old checkout: the merchant's **new order** e-mail, the `order.created` webhook and the customer's order statistics ([[checkout-flow-events-and-webhooks]]).

### Paying it

| Method | What happens |
|---|---|
| Paid on the server (cash on delivery, bank transfer, pay in store) | The order is complete; the buyer's e-mails go out at once and the buyer lands on Thank you. |
| CloudCart Pay card form or express wallets | The order is created first, then paid in the form or the wallet's sheet; Thank you once the payment is through. The buyer's e-mails go out when it completes, also if the page was closed ([[checkout-v2-cloudcart-pay]]). |
| Provider's page (other card gateways, online banking, credit) | The buyer is sent to the provider through the store's main address. |

### Back from a provider's page

The provider returns the buyer to the store's usual return address, which sends the buyer's e-mails and forwards a new-checkout order back to it:

- **Paid** — Thank you.
- **Payment on its way** — Thank you with *"Processing the payment…"* (Обработваме плащането…). The page checks again for a few minutes and removes the note once the money is there; the order stands either way.
- **Not paid or cancelled** — back to the checkout, with *"The payment was not completed. Try again or choose another method."* above the payment methods.

For **CIB Bank** and **SimplePay** a failed or cancelled payment shows their own result page of the old checkout, as their certification requires ([[checkout-return-load-flow]]).

## What the customer sees

The **Thank you** page, in the look of the [[settings-cart-checkout-appearance|appearance editor]], with the order summary beside it:

- *"Order {number}"* and *"Thank you, {name}!"* (Благодарим ви!).
- *"Your order is confirmed"* (Поръчката ви е приета) and *"We sent a confirmation to {email}."*
- **Subscription** — for a subscription order, that the next deliveries come on their own and are managed from the account.
- **Digital products** — that the files and content are in the account, or will be once the order is paid.
- **How to pay** — the merchant's payment instructions, for example bank details for a bank transfer.
- **Order details** — order date, contact, shipping address, shipping method, requested delivery date, payment method, and the billing company when there is one.
- The **invoice** and **proforma**, with **View** and **Download**, while the store issues them ([[orders-invoice]]).
- **Continue shopping** (Продължете пазаруването), back to the store's home page.

## Storefront behaviour

- **The same buyer e-mails as the old checkout**, sent once per order: "order received"; when paid, "paid" plus the download link for digital products; when the online payment did not go through, "payment failed" (not for cash on delivery, bank transfer, pay in store or credit). See [[checkout-return-emails-tracking]].
- **Carts are cleared** once the order needs no more payment: its own cart, and a signed-in customer's other carts, so the store shows an empty cart.
- **Two days.** The Thank you page opens for two days after the order. After that its address leads to the store's cart, so a shared computer does not show the order later.
- **The merchant's custom Thank you page is not used.** A Page Builder page set as the "Thank you" system page replaces the old checkout's result page only.
- A reload of Thank you does not report the purchase again ([[checkout-v2-tracking]]).

## JavaScript behaviour

The page is part of the new checkout's single-page app; there are no theme hooks or `cc.*` events. A merchant checkout block with the placement `thank_you` shows under the order details ([[checkout-v2-summary-offers]]).

## Customisations available to the merchant

The page's look: [[settings-cart-checkout-appearance]]. Payment instructions: the method's settings in [[settings-payment-providers]]. E-mail texts: the store's usual notification templates.

## Theme variations

None. The new checkout does not use the store's theme.

## Known issues / by-design vs bug

- No order when a line was removed, and an old Thank you link opening the cart, are by design.

## Related

- [[checkout-v2]] — hub.
- [[checkout-return]] — the old checkout's return page, which forwards provider returns here.
- [[checkout-flow-submit-order-creation]] — how an order is built.
- [[checkout-flow-events-and-webhooks]] — order events.

## Open questions

_None._
