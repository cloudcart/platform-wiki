---
type: feature
nav_path: "Settings → Payment methods → CloudCart Pay → Checkout flow"
route_name: apps.cloudcart_pay.overview
route_path: /admin/payment-providers/cloudcart_pay
aliases: ["CloudCart Pay checkout flow", "CloudCart Pay inline checkout", "CloudCart Pay embedded checkout", "CloudCart Pay popup checkout", "CloudCart Pay Apple Pay Google Pay", "CloudCart Pay capture", "Secure payment by CloudCart Pay", "Card form asks for email again", "Плащане с карта в поръчката", "Сигурно плащане с CloudCart Pay", "Вградено плащане", "Изскачащ прозорец за плащане"]
tags: [paymentproviders, payment-providers, cloudcart-pay, checkout]
plan_gates: []
created: 2026-06-10
updated: 2026-11-17
source_count: 3
---

> Part of [[payment-providers-cloudcart-pay]]. See the hub for the other aspects (account model, activation gate, express checkout, Apple Pay domain, refunds, saved card) and the six tabs.

# CloudCart Pay — checkout flow

## Purpose

How a shopper pays with CloudCart Pay on the store's checkout: the ways the card form can appear (inline, the default, or a popup; the separate payment page is on [[cloudcart-pay-hosted-page]]), Apple Pay and Google Pay, what happens when the total changes or the session runs out, and why every payment is captured at once. It is the page for "does CloudCart Pay take Apple Pay?" and "why did the shopper see a message about the total?".

### Aspect pages

- [[cloudcart-pay-checkout-payment-session]] — capture, the payment session, no double charge, order reference, currency, subscriptions.

## Where to find it

The behaviour is on the **storefront checkout**, payment step (see [[checkout-flow]]). The merchant chooses the form, and turns the card form's Apple Pay and Google Pay on or off, in Settings → Payment methods → CloudCart Pay → **Settings** → **Checkout display** (Показване при плащане) — see [[payment-providers-cloudcart-pay-settings]]. The express buttons have their own wallet switches ([[cloudcart-pay-express-button-settings]]).

## What the merchant can do here

- **Show the card fields inside the checkout page** (inline, the default), **in a popup** after the complete-order button, or **on a payment page** ([[cloudcart-pay-hosted-page]]).
- **Offer Apple Pay and Google Pay** next to the card form, each on or off separately.

## Settings & fields

| Setting (Settings tab) | Options | Default | Effect at checkout |
|---|---|---|---|
| **Card form display** | **Inline card fields** / **Popup window** / **CloudCart Pay payment page** | Inline card fields | Where the card form appears. |
| **Apple Pay** (Checkout display) | On / Off | On | Apple Pay button in the card form, while the store domain is verified ([[cloudcart-pay-apple-pay-domain]]). Off hides it in the inline form, the popup and the payment page. |
| **Google Pay** (Checkout display) | On / Off | On | Google Pay button in the card form; off hides it there. |
| **Save Customer Card** | On / Off | On | Signed-in customers can save and reuse a card — see [[cloudcart-pay-save-card]]. |

## Business rules

### Inline card fields (default)

When the shopper selects CloudCart Pay on the payment step, the card form opens right inside that payment method, for guests and signed-in customers alike. It is prepared for the cart total at that moment.

When the shopper completes the order, the order is created and the card is charged in the same click. If 3-D Secure is needed, the bank's check appears inside the form. If the card fields are incomplete or wrong, the page scrolls back to the card form, so the fields marked red are in view (useful on phones, where the button sits below the payment methods).

A guest is not asked for an e-mail address in the card form: the one given in the checkout's address step is passed on.

Under the card form a line reads *"Secure payment by CloudCart Pay"* (Сигурно плащане с CloudCart Pay), with **CloudCart Pay** linking to cloudcart.com/cloudcart-pay in a new tab.

- **The total changed.** If the cart total changed after the form appeared, the shopper sees *"The order total changed — please confirm the payment again."* (Сумата на поръчката се промени — моля, потвърдете плащането отново.) and the form reloads for the new total.
- **The form expired.** It reloads itself.
- **The form cannot load** (for example the account is not set up): it is hidden, and the payment continues in the popup.
- **Wallets inline.** A tap on Apple Pay or Google Pay runs the same first step as a card: the order is created or resumed and tied to the payment session before the wallet sheet opens, so the payment notification and the background check complete it whatever the page does. A tap on the other wallet meanwhile is refused. If the order step answers with a redirect (back to shipping, or to a paid order's confirmation), the page follows it.
  - A cancelled or abandoned wallet can leave a pending order: the next attempt resumes it, or the 3-hour check closes it as `cancelled` ([[order-status-auto-transitions]]).
  - A tap stopped by checkout fields shows *"Complete the highlighted fields, then tap:wallet again."* (Попълнете отбелязаните полета и натиснете:wallet отново.), and the page scrolls back to the wallets once the last field is fixed.
  - The wallet opens, and the card is submitted, only once the store confirms an order for the attempt. With no order behind the answer, for example when the shopper signed out in another tab, nothing is charged, the tap fails and the checkout reloads.

### Popup window

With **Popup window**, the shopper completes the order first; a window then opens with the order total, the card form and the enabled wallets, and the same *"Secure payment by CloudCart Pay"* line at the bottom. On phones the window fills the whole screen. Its close button is hidden while a payment or a 3-D Secure check is in progress.

The popup is also where a payment goes when the inline form could not load.

### Look of the card form

The card form uses CloudCart Pay's own fixed styling (red buttons, rounded fields on a white card), not the store theme's colours. Card details are typed into the secure form and never reach the store.

### Capture, payment session, currency

Every payment is captured at once. A payment session stays payable for **2 hours** and an open payment is closed as timed out after **3 hours**; a retried checkout is checked first so the same cart is not charged twice. Each payment carries the order reference; the popup charges in the order's currency, the inline form is prepared in the store's main currency; a subscription always saves the card. Details: [[cloudcart-pay-checkout-payment-session]].

## Related

- [[payment-providers-cloudcart-pay]] — hub.
- [[cloudcart-pay-checkout-payment-session]] — capture, the 2-hour session, no double charge, order reference, currency, subscriptions.
- [[payment-providers-cloudcart-pay-settings]] — where the form and wallets are set.
- [[cloudcart-pay-apple-pay-domain]] — Apple Pay needs the store domain verified.
- [[cloudcart-pay-hosted-page]] — the separate payment page.
- [[cloudcart-pay-express-checkout]] — wallet buttons on product pages, the cart and the checkout.
- [[cloudcart-pay-save-card]] — saved cards at checkout.
- [[cloudcart-pay-refunds-webhooks]] — how payment statuses are updated afterwards.
- [[payment-status]] — payment statuses on orders.

## Open questions

- The multi-currency question moved with the currency rule to [[cloudcart-pay-checkout-payment-session]].
- Which card brands beyond Visa and Mastercard are accepted (the merchant help article says "Visa, Mastercard and more").
