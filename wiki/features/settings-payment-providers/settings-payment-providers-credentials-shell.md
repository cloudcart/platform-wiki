---
type: feature
nav_path: "Settings → Payment methods → Per-gateway credentials (shared shell)"
route_name: admin.payments
route_path: /admin/settings/payment_providers
aliases: ["Payment provider credentials index", "Per-gateway credentials map", "Shared payment-provider settings layout", "Какво трябва да въведа за платежен метод"]
tags: [settings, payments, providers, credentials, downstream-pages]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[settings-payment-providers]]. See the hub for related aspects (list, Add modal, filtering, activation, uninstall, record fields).

# Payment methods — Per-gateway credentials (shared shell)

## Purpose

When the merchant clicks an installed row in the Payment methods list, the destination is the provider's own `apps.<provider>.settings` page. Most providers share a **common settings shell** — same outer chrome — but the specific credential fields vary wildly per gateway. This aspect catalogues the boxes the shared shell exposes and the **per-gateway credentials index** (Stripe, myPOS, Borica Way4, CloudCart Pay, Klear, the long tail) with pointers to each provider's deep-dive page.

## Where to find it

Sidebar → Settings → **Payment methods**. Each provider's actual credentials page is reached by clicking the provider's row (in the installed list — see [[settings-payment-providers-list]]) or clicking the provider's card in the Add modal (see [[settings-payment-providers-add-modal]]). The destination route is `apps.<provider>.settings`.

## What the merchant can do here

This aspect itself is a **catalogue**, not a screen. From the per-provider settings pages (reached by click-through from this hub), the merchant can: enter API credentials (varies — see the per-gateway table); switch Test ↔ Live mode (most providers; CloudCart Pay is platform-wide); configure the shared boxes (name and logo, order-amount range, discount, descriptions, capture mode); toggle Save Customer Card (where supported); trigger onboarding flows (e.g., **Manage Onboarding** for CloudCart Pay — see [[payment-providers-cloudcart-pay-onboarding]]).

## Settings & fields

### Shared shell — the reusable boxes

Most provider settings pages reuse a common shell; each provider shows the boxes it needs, and its credential fields sit in boxes of its own.

| Box | What it holds |
|-----|---------------|
| Logo | **Name**, **Payment method logo** and **Payment method description** — the text the customer sees on picking the method. |
| **Environment mode** | Test / Live. |
| **Checkout settings** | A description shown on the checkout page. |
| **Interest free lease** | Credit providers only. |
| **Authorize payment** | Automatic capture (the customer is charged once the order is marked shipped) or manual capture. |
| **Acceptance of payments based on the amount of the order** | **Amount from** / **Amount to**: the method is offered only for order amounts between them; **Amount to** must be greater than **Amount from**. |
| **Discounts** | **Discount type**: a flat amount in the store currency (up to 100 000), a percent (up to 99) or free shipping (no amount). **Amount** is entered as a positive number; 0 or empty saves no discount. Applied as an order discount when the customer picks the method ([[order-pipeline-recalculation-payment-method]]). |

The method has no fee field and no shipping-payer setting. A surcharge for a payment method is a fee row on Taxes, targeted at that provider ([[settings-taxes-fees]]). Who pays the courier follows from the kind of method: online payments and bank transfer count as seller-paid shipping.

### Per-gateway credentials index

| Provider | Mode toggle | Credential fields the merchant fills | Deep-dive page |
|----------|-------------|--------------------------------------|----------------|
| **Stripe** | Test / Live | Per-mode pair: **Secret Key**, **Publishable Key**, **Save Customer Card**; a **Webhook** card. | [[payment-providers-stripe]] |
| **myPOS** | Test / Live | Per-mode **Configuration package** (pasted from `www.mypos.eu → menu eCommerce → Online stores`). The test pack is pre-populated and shown read-only. Plus **Save Customer Card** per mode. | _(no dedicated page yet)_ |
| **Borica Way4** | Test / Live | **Step 1:** enter **Terminal ID** (TID), **Generate CSR** for exchange with Borica. **Step 2:** upload Borica certificate `.zip` per mode; set **MID**, **EGW_SECURITY**, **Currency** per mode. Plus **Save Customer Card**, **Google Pay / Apple Pay**, **EGW_MERCH_BACKREF**. | [[payment-providers-borica-way4]], [[borica-way4-setup-csr]], [[borica-way4-settings-fields]], [[borica-way4-save-card-wallets]] |
| **CloudCart Pay** | Platform-wide | Connected-account flow — no API keys. Shows **Connected Account**, **Manage Onboarding** and an **Apple Pay domain** card. On-page settings: **Save Customer Card**, **Express checkout** (switches and button look), **Apple Pay** / **Google Pay**, **Card form display** (inline, popup or payment page). | [[payment-providers-cloudcart-pay]], [[payment-providers-cloudcart-pay-settings]], [[payment-providers-cloudcart-pay-onboarding]] |
| **Revolut** | Test / Live | Per-mode **Secret Key**, **Public Key**, **Webhook Secret**; webhook and Apple Pay domain cards. | [[payment-providers-revolut]] |
| **SimplePay** | Test / Live | Per-mode **Account Currency**, **Merchant ID**, **Secret key**; **IPN URL**; declaration details. | [[payment-providers-simple-pay]] |
| **tbi bank Romania** | Test / Live | Per-mode **Reseller code**, **Reseller key**, **Encryption Key**. | [[payment-providers-fusion-pay-ro]] |
| **Klear** | Test / Live | Per-mode **Public Api Key** + **Private Api Key**. Plus **Manually confirm a payment**, **Financing program ID**, **Financing program checkout rule**. | [[payment-providers-klear]] |
| **PayPal / EasyPay / ePay / FusionPay / DSK BNPL / FiBank BNPL / TBI Bank / Iute / Cardlink / EuPlatesc / Paysera / Paynetics / Raiffeisen / NestPay / Sofort / Settle / Braintree / Libra Pay / Mokka / CPay** | Test / Live (most) | Same shared shell. Credentials vary — most use API key + Merchant ID pair; BNPL providers expose schemes as a sub-tab (e.g., [[payment-providers-dsk-bnpl-promotions]]). | [[payment-providers-fusion-pay]], [[payment-providers-iute]], [[payment-providers-dsk-bnpl]], [[payment-providers-fibank-bnpl]] |

## Business rules

### The shared shell is the chrome; credentials are the variability

The shared boxes are the consistent outer chrome. The credential fields vary per gateway: Stripe wants two keys per mode, Borica wants a CSR exchange + certificate upload, CloudCart Pay wants a KYC flow with no on-page keys at all, myPOS wants a single base64 paste. For full mechanics navigate to the provider's deep-dive page.

### Per-mode credentials are isolated

For providers with Test / Live mode, the two modes carry **separate** credential pairs — flipping to Test does not erase the Live credentials and vice versa. CloudCart Pay is the major exception — it's platform-wide (no per-merchant Test / Live toggle); see [[payment-providers-cloudcart-pay-settings]].

### Credentials live on the provider record, not the platform Settings table

Credentials and per-provider settings are stored on the provider's configuration row — see [[settings-payment-providers-record-fields]] for the field shape. Uninstalling removes all of them at once ([[settings-payment-providers-uninstall]]).

### Saving credentials is not the same as activating

Saving valid credentials does NOT automatically activate the provider — the merchant must still flip Status to Active on [[settings-payment-providers-list]], and that toggle can run the activation guard which may ping the gateway to verify the credentials.

## Related

- [[settings-payment-providers]] — hub.
- [[settings-payment-providers-list]] — where the click-through to per-provider pages starts.
- [[settings-payment-providers-activation]] — credentials may be verified by the activation guard.
- [[settings-payment-providers-record-fields]] — where credentials are stored on the provider configuration row.
- [[payment-providers-cloudcart-pay]] — CloudCart Pay hub.
- [[payment-providers-cloudcart-pay-settings]] — connected-account, Save Customer Card.
- [[payment-providers-cloudcart-pay-onboarding]] — KYC onboarding flow.
- [[payment-providers-borica-way4]] — Borica Way4 hub.
- [[borica-way4-setup-csr]] — Borica CSR + certificate exchange.
- [[borica-way4-settings-fields]] — Borica MID, security, currency, BACKREF.
- [[payment-providers-klear]] — Klear API keys + financing program settings.
- [[payment-providers-dsk-bnpl]] — DSK BNPL.
- [[payment-providers-dsk-bnpl-promotions]] — DSK BNPL Schemes (sub-tab).

## Open questions

_None._
