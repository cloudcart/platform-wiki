---
type: storefront-page
route_name: checkout-v2
route_path: /checkout/v2/c/:id
themes_using: [none]
aliases: ["New checkout contact", "New checkout sign-in", "Sign in with a code in the new checkout", "You have an account here", "Контакт", "Вход", "Имате профил при нас", "Изпращане на код", "Нямате профил? Създайте", "Вход с Google", "Вход с Facebook"]
tags: [storefront, checkout, checkout-v2, customers, sign-in, gdpr, custom-fields]
created: 2026-12-11
updated: 2026-12-11
source_count: 3
---

# New checkout: contact and sign-in

## Purpose

The **Contact** section of the [[checkout-v2|new checkout]]: the buyer's e-mail, signing in with a code sent by e-mail, signing in with Google or Facebook, creating an account, the merchant's custom fields and the marketing box. It also covers stores that take orders from registered customers only.

> Part of [[checkout-v2]]. See the hub for the other aspects (entry, delivery, payment, summary, Thank you, tracking).

## URL & route

A section of the checkout page `/checkout/v2/c/<id>`; it has no address of its own.

## How it loads

The section is drawn from the store's settings under Settings → Cart and checkout: who may order ([[settings-cart-accounts-registration]]), the marketing box ([[settings-cart-marketing-consent]]) and the custom fields ([[customers-custom-fields]]). A buyer who arrived signed in (from the store's pages or from a headless storefront) sees the account's e-mail in place of the field.

## What the customer sees

### A guest

- **Contact** (*Контакт*) as the heading, with **Sign in** (*Вход*) at its right when the store accepts registered customers.
- An **Email** field.
- **"Email me with news and offers"**, when the store shows the marketing box and the GDPR app is not active. With the GDPR app, consent comes from the app's policies at the order button.
- The merchant's **custom fields** (the active fields from Customers → Custom fields, in their order; the required ones are checked when the buyer presses the order button).

### A signed-in customer

The account's e-mail beside its initial, and **Sign out** behind the `⋮` menu. The contact is the account's: to change it the buyer signs out. The marketing box moves under the delivery section. Saved addresses and the wallet become available (see [[checkout-v2-delivery]] and [[checkout-v2-payment]]).

## Storefront behaviour

### Sign-in with a code

**Sign in** opens a window: the e-mail (the one typed in the contact field), **Send code** (*Изпращане на код*), then the **six-digit code** sent to that e-mail. With the right code the checkout is drawn again, signed in, and the guest's answers carry over. Messages the buyer may see: *"The code is wrong or has expired."*, *"Too many tries. Try again in a minute."*, *"This account is disabled."* A link to send the code again appears after a wait, with *"Can't see the email? Check your spam folder…"*.

### An e-mail that already has an account

When a guest leaves the e-mail field with an e-mail that belongs to a customer of the store, the checkout opens **"You have an account here"** (*Имате профил при нас*) and offers to send the code. The code is sent only when the buyer asks for it; a code sent less than ten minutes earlier is not sent again, and the window opens at the code form.

The buyer may close the window and go on, but **the order is placed with that e-mail only after its code**: when the buyer presses the order button, the window comes back (*"There is already an account with … To order with this email, sign in to the account"*). The ways out are the code, a new code, or another e-mail.

### One sign-in with the store

Signing in or out in the checkout does the same on the store's own pages, and on a Nitrogen storefront when the checkout runs on its domain. A buyer who signs out on the storefront is signed out of the checkout too.

### Google and Facebook

When the store has the Google sign-in app ([[apps-google-connect]]) or the Facebook sign-in app installed, the sign-in window offers **Sign in with Google** / **Sign in with Facebook** under the e-mail form. They use the store's own sign-in; back from it, the store sends a buyer with products in the cart to the checkout, signed in.

### Creating an account

**No account? Create one** (*Нямате профил? Създайте*) opens **Create an account**: first name, last name, the store's registration policies, an optional *"Send me news and offers"*, then the same code. The account needs no password.

### When an account is required

A guest cannot order, and sees a notice with a **Sign in** button in place of the e-mail field, when:

- the store takes orders from **registered customers only** (**Customer profiles** set to registered only): *"This store takes orders from registered customers only. Sign in to go on."*;
- the cart holds a **digital product**, delivered to the account;
- the cart holds a **subscription**, managed from the account ([[apps-subscriptions]]).

On a store that takes **guests only**, the **Sign in** link is not shown.

### Unconfirmed accounts

When the store does not take orders from accounts with an unconfirmed e-mail (**Customer accounts verification** in [[settings-cart-accounts-registration]]), such a customer sees *"Confirm your e-mail to order. The link is in your inbox."* and **Send the link again**.

## JavaScript behaviour

None of the store's scripts run here; see [[checkout-v2]].

## Customisations available to the merchant

- Who may order, guest-to-customer conversion, unconfirmed accounts: [[settings-cart-accounts-registration]].
- The marketing box: [[settings-cart-marketing-consent]].
- Custom fields: [[customers-custom-fields]].
- The policies asked at sign-up and at the order: [[apps-gdpr-overview]].
- Content blocks in the contact place (`contact`): [[checkout-v2-summary-offers]].

## Theme variations

None.

## Known issues / by-design vs bug

- A guest's e-mail that has an account is ordered with its code only, by design. The old checkout asks the same e-mail for a code in its own popup ([[checkout-code-popup]]).
- Custom-field answers are kept on the customer, as in the old checkout.

## Related

- [[checkout-v2]]: hub.
- [[checkout-step-customer]]: the old checkout's sign-in step.
- [[customer-login]]: the store's sign-in page.
- [[checkout-flow-guest-vs-registered]]: guests and registered customers.
- [[settings-cart-accounts-registration]]: the account settings.

## Open questions

- None.
