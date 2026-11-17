---
type: feature
nav_path: "Settings → Payment methods → CloudCart Pay"
route_name: apps.cloudcart_pay.overview
route_path: /admin/payment-providers/cloudcart_pay
aliases: ["CloudCart Pay", "CC Pay", "CloudCart Connect", "Cloudcart Pay Connect", "Платежен метод CloudCart Pay", "Карти CloudCart Pay", "Плащане с карта CloudCart"]
tags: [paymentproviders, payment-providers, cloudcart-pay]
plan_gates: []
created: 2026-05-21
updated: 2026-11-17
source_count: 5
---
# CloudCart Pay

## Purpose

> **⭐ RECOMMENDED payment method.** CloudCart Pay is CloudCart's **built-in payment system** and the **default / preferred choice** for merchants on the platform. When a merchant asks "which payment method should I use?", CloudCart Pay is the answer unless they have a specific reason to use a third-party provider (existing bank acquiring contract, niche local-only requirement, BNPL-specific flow, etc.).

> **Live for all merchants since 6 October 2026, with a 0% transaction fee (no fee on transactions) until 31 December 2026**; the standard prices apply from 1 January 2027. See [[cloudcart-pay-pricing]].

**CloudCart Pay** is CloudCart's own card-acceptance product. The store takes Visa and Mastercard cards, Apple Pay and Google Pay at checkout, and the money is paid out to the merchant's own bank account. There is no separate negotiation with a bank: the merchant signs up in this section of the admin panel, completes the onboarding, and accepts the agreement with ticks in step 5 of the onboarding ([[cloudcart-pay-merchant-terms]]). Once the account is approved, the **CloudCart Pay** payment method can be switched on for the store's checkout.

This page is the **hub**: the landing screen, its six tabs and the aspect pages.

## Where to find it

Settings → **Payment methods** (Настройки → Методи на плащане) → **CloudCart Pay**. The address is `/admin/payment-providers/cloudcart_pay`.

The Overview tab also shows a marketing block (what you get, features, steps, benefits). The page header holds the **Active** switch and the test/live badge (see *Settings & fields*). Below it are six tabs, in this order:

| Tab | Address | Page |
|---|---|---|
| **Overview** | `/admin/payment-providers/cloudcart_pay` | this page |
| **Settings** | `…/cloudcart_pay/settings` | [[payment-providers-cloudcart-pay-settings]] |
| **Onboarding** (Регистрация) | `…/cloudcart_pay/onboarding` | [[payment-providers-cloudcart-pay-onboarding]] |
| **Transactions** (Транзакции) | `…/cloudcart_pay/transactions` | [[payment-providers-cloudcart-pay-transactions]] |
| **Tax Invoices** | `…/cloudcart_pay/tax-invoices` | [[payment-providers-cloudcart-pay-tax-invoices]] |
| **Payouts** (Изплащания) | `…/cloudcart_pay/payouts` | [[payment-providers-cloudcart-pay-payouts]] |

## What the merchant can do here

- **Install or uninstall** the payment method with the standard buttons shared by every payment method.
- **Switch the method on** (see the **Active** row below) — [[cloudcart-pay-activation-gate]].
- **Onboard the business** in seven steps, or link an account that already exists — [[payment-providers-cloudcart-pay-onboarding]].
- **Set up checkout**: saved cards, card form display, Apple Pay and Google Pay (separately for the card form and for the express buttons), express buttons with their delivery countries and checkout agreements, the Apple Pay domain — [[payment-providers-cloudcart-pay-settings]].
- **Review every card payment and refund** with totals for payments, refunds, fees and net, see when each payment was paid out, and **export** the list to CSV — [[payment-providers-cloudcart-pay-transactions]], [[cloudcart-pay-transactions-payouts]], [[cloudcart-pay-transactions-export]].
- **Download the tax invoices** issued for the CloudCart Pay fees — [[payment-providers-cloudcart-pay-tax-invoices]].
- **See every payout** with the payments and refunds in it, to match a bank transfer to orders — [[cloudcart-pay-payouts-history]].
- **Check payout status and manage payout bank accounts** — [[payment-providers-cloudcart-pay-payouts]].

## Settings & fields

The fields live on the tabs. The overview itself has only the controls every payment method shares:

| Control | What it does | Default | Notes |
|---|---|---|---|
| **Install** | Adds CloudCart Pay to the store's payment methods at once, switched off. | Not installed | Undone with **Uninstall**. See *Installing* below. |
| **Active** switch (header) | Turns the method on or off at checkout. | Off | Refused until the connected account can take card payments; the reason is shown as a validation message. See [[cloudcart-pay-activation-gate]]. |
| **Test / live badge** (header) | Shows whether the store charges in the test or the live environment. | — | Read-only. The environment is set by CloudCart for the whole platform, not per store. |
| **Logo, title, description, min/max amount, discount** | Standard payment-method fields. | Provider defaults | Edited on the [[payment-providers-cloudcart-pay-settings|Settings tab]]. |

## Business rules

- **Installing.** Until CloudCart Pay is installed, every CloudCart Pay address shows only an install screen with **Install**: the overview, and the Settings address that the **+ Add payment method** card opens ([[settings-payment-providers-add-modal]]). Once installed, the tabs appear. Saving settings never installs it, and closing the modal or leaving the page installs nothing.
- **Activation is checked by the server** (see the **Active** row above); a broken configuration switches the method off on its own, and **Disconnect** switches it off too. See [[cloudcart-pay-activation-gate]].
- **Approval time.** A few hours to 2 business days after submission; longer for a complicated company structure (operator statement). Meanwhile uploaded documents show as "waiting for review" — see [[ccpay-onboarding-review-alerts]].
- **Refunds.** A full refund runs from the order's **Refund payment** button; a partial refund runs through an order return refunded to the card. Each refund shows on the Transactions tab as a minus line, with the payout it was taken from. See [[cloudcart-pay-refunds-webhooks]].
- **Orders do not stay "requested".** Payment notifications update the order, and a background check closes an abandoned card payment after 3 hours. See [[cloudcart-pay-refunds-webhooks]].
- **Account alerts.** Changes to the account and to its card-payment and payout status arrive as admin notifications and as an email to the store owner. See [[ccpay-onboarding-review-alerts]].
- **No plan gate** is declared for CloudCart Pay.

## Sub-pages (in this cluster)

The six tabs are sibling feature pages (see *Where to find it*). The integration's own aspects:

- [[cloudcart-pay-account-model]] — the connected account, why there are no API keys, sharing one account between stores, the storefront label.
- [[cloudcart-pay-activation-gate]] — why the **Active** switch is refused, the exact messages, automatic deactivation, Disconnect.
- [[cloudcart-pay-checkout-flow]] — inline card fields (the default) and popup card forms, wallets, automatic capture (every payment is captured at once), currency, resumed checkouts.
- [[cloudcart-pay-hosted-page]] — the separate CloudCart Pay payment page.
- [[cloudcart-pay-express-checkout]] — the express buttons (Apple Pay and Google Pay on product pages and in the cart, on by default; their wallets, delivery countries and optional agreements request set apart from the card form): when they appear, who can buy, the wallet sheet, the order.
- [[cloudcart-pay-express-placements]] — product page, cart, checkout, gift card and top-up: what each pays for.
- [[cloudcart-pay-express-button-settings]] — the switches, the express wallets, delivery countries, the checkout agreements and the look of the buttons.
- [[cloudcart-pay-apple-pay-domain]] — registering the store domain for Apple Pay (Apple Pay stays hidden until Apple verifies it), the status card, conflicts with other providers.
- [[cloudcart-pay-refunds-webhooks]] — full and partial refunds, how they are taken from payouts, payment notifications, the background check that closes abandoned payments.
- [[cloudcart-pay-save-card]] — the *Save customer card* setting (on by default for signed-in customers), managing saved cards, subscriptions.
- [[cloudcart-pay-pricing]] — 0% transaction fee until 31 December 2026, then the standard Fee Schedule.
- [[cloudcart-pay-merchant-terms]] — the agreement accepted in onboarding: chargebacks, prohibited activities, changes and termination.

## Related

- [[payment-providers]] — parent hub.
- [[settings-payment-providers]] — the payment methods list where CloudCart Pay is installed.
- [[orders-payment-refund]] — the full refund from the order page.
- [[orders-returns]] — returns, which carry partial refunds to the card.
- [[payment-provider]] — entity definition.
- [[payment-status]] — payment statuses on orders.
- [[checkout-flow]] — the storefront checkout.
- [[notifications]] — the admin notifications where CloudCart Pay alerts appear.

## Open questions

- Bulgarian label of the **Tax Invoices** tab (not in the translation files read).
