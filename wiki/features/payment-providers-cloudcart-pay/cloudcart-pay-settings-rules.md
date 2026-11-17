---
type: feature
nav_path: "Settings → Payment methods → CloudCart Pay → Settings"
route_name: apps.cloudcart_pay.settings
route_path: /admin/payment-providers/cloudcart_pay/settings
aliases: ["CloudCart Pay settings rules", "CloudCart Pay default settings", "CloudCart Pay wallets per place", "Apple Pay express but not in card form", "CloudCart Pay no API keys", "CloudCart Pay test or live", "CloudCart Pay staff access", "Настройки CloudCart Pay", "Дигитални портфейли", "Показване при плащане"]
tags: [paymentproviders, payment-providers, cloudcart-pay]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 5
---

> Part of [[payment-providers-cloudcart-pay]]; the business rules of the [[payment-providers-cloudcart-pay-settings|Settings tab]].

# CloudCart Pay — Settings tab rules

## Purpose

How the CloudCart Pay **Settings** tab behaves: the defaults a store gets when it never saved the tab, why the card form and the express buttons have separate wallet switches, why there are no keys or test/live switch, what a save stores, and who can open the tab.

## Where to find it

Settings → Payment methods → CloudCart Pay → **Settings** tab. Address: `/admin/payment-providers/cloudcart_pay/settings`.

## What the merchant can do here

- Keep a wallet as an express button while leaving it out of the card form, or the other way round.
- Rely on the defaults until the tab is saved.

## Settings & fields

Every field, default and help text is on [[payment-providers-cloudcart-pay-settings]].

## Business rules

### Defaults, including for older stores

A store that never saved these settings gets: **Save Customer Card** on, **Apple Pay** and **Google Pay** on in both places, **Inline card fields**, express checkout on for product pages and the cart, off for the checkout, all delivery countries, no agreements step. A value the merchant switched off stays off.

### Wallets are set per place

The card form and the express buttons have separate wallet switches: **Google Pay** and **Apple Pay** in **Checkout display** for the inline card form, the popup and the payment page; **Google Pay express button** and **Apple Pay express button** in **Express checkout** for the express buttons on product pages, the cart, the checkout, the gift card and the wallet top-up. So a store can, for example, keep Apple Pay as an express button and leave it out of the card form. A wallet switched off is not shown in that place.

Until the merchant saves one of the new switches, both places follow the single **Apple Pay** / **Google Pay** switch the store had before, so nothing changed for existing stores. Apple Pay additionally needs the domain verified, for both places ([[cloudcart-pay-apple-pay-domain]]), and a device that supports it.

### No credentials, no test/live switch

The merchant enters no keys: CloudCart holds them, and the store works through its connected account ([[cloudcart-pay-account-model]]). Saving therefore never fails on a credential. Whether the store charges in the **test** or **live** environment is set by CloudCart for the whole platform and shown read-only in the page header; the [[payment-providers-cloudcart-pay-transactions|Transactions tab]] shows only payments of that environment.

### What is saved

Only the settings on this tab are saved here. The business details, people, documents and bank accounts are not part of this form; they live on the connected account and are edited on the [[payment-providers-cloudcart-pay-onboarding|Onboarding tab]]. Saving also removes leftovers of older versions of the integration (old keys and cached business data) from the store's configuration.

### Connected account shown without a reload

Connecting or disconnecting on the Onboarding tab updates the **Connected Account** card here as soon as the merchant switches tabs.

### Staff access

The CloudCart Pay tabs open only for staff whose role allows the store's payment methods settings — see [[settings-staff]].

## Related

- [[payment-providers-cloudcart-pay]] — hub.
- [[payment-providers-cloudcart-pay-settings]] — the Settings tab's fields.
- [[cloudcart-pay-apple-pay-domain]] — Apple Pay needs the domain verified.
- [[cloudcart-pay-account-model]] — why there are no keys.
- [[payment-providers-cloudcart-pay-onboarding]] — where the account's business details are edited.
- [[settings-staff]] — staff roles and permissions.

## Open questions

- None specific to this aspect; see [[payment-providers-cloudcart-pay-settings]].
