---
type: feature
nav_path: "Settings → Payment methods → CloudCart Pay → Settings → Apple Pay domain"
route_name: apps.cloudcart_pay.settings
route_path: /admin/payment-providers/cloudcart_pay/settings
aliases: ["CloudCart Pay Apple Pay domain", "Apple Pay not showing", "Apple Pay domain registration", "Register domain Apple Pay", "Apple could not verify the domain", "Домейн за Apple Pay", "Apple Pay не се показва", "Регистриране на домейн", "Apple Pay on cloudcart.net domain", "Apple Pay verification file could not be read", "apple-developer-merchantid-domain-association"]
tags: [paymentproviders, payment-providers, cloudcart-pay, apple-pay, domains]
plan_gates: []
created: 2026-10-06
updated: 2026-12-11
source_count: 3
---

> Part of [[payment-providers-cloudcart-pay]]. See the hub for the other aspects (account model, activation gate, checkout flow, express checkout, refunds, saved card) and the six tabs.

# CloudCart Pay — Apple Pay domain

## Purpose

Apple Pay appears on the store only on a domain that Apple has **verified**. This page covers the **Apple Pay domain** card, its status, automatic and manual registration, the lock on the two **Apple Pay** switches, and why another provider's Apple Pay can block it.

## Where to find it

Settings → Payment methods → CloudCart Pay → **Settings** tab → the **Apple Pay domain** card (Домейн за Apple Pay), below the connected account. The card appears once the store has a connected account.

## What the merchant can do here

- **See the domain's Apple Pay status** and Apple's reason for a rejection.
- **Register the domain**, or **register it again**.

## Settings & fields

| Element | What it shows or does | Notes |
|---|---|---|
| Domain | The store's primary domain. | Taken from the store's domains — see [[settings-domains]]. |
| Status badge | **Registered** (Регистриран) or **Not registered** (Не е регистриран). | Read live each time the tab opens. |
| Message when not registered | *"Apple Pay will not be shown at checkout until the store domain is registered."* (Apple Pay няма да се показва при плащане, докато домейнът на магазина не бъде регистриран.) | Replaced by Apple's reason when Apple rejected the domain. |
| Apple's reason | *"Apple could not verify the domain:"* followed by Apple's explanation, for example *"The payment method domain could not be verified. Please review the domain and try again."* | Apple's verdict on a sent registration, passed on by CloudCart Pay. |
| Button | **Register domain** (Регистриране на домейн), or **Re-register** (Повторна регистрация) when already registered. | After a click the card shows the new status straight away. Disabled until the account is active. |
| Hint when the account is not active | *"The Apple Pay domain can be registered once your CloudCart Pay account is active. Complete the onboarding and wait for the account review to finish."* | Active means payments enabled on the account. |

Error messages the button can show: *"No connected account"*, *"The store has no primary domain"*, and, when the verification file cannot be read, CloudCart Pay's reason, for example *"The Apple Pay verification file could not be read from CloudCart Pay."* (nothing is then sent to Apple).

## Business rules

### "Registered" means usable by Apple Pay

The badge reads **Registered** only when the domain is switched on for the account and Apple Pay is active for it. A registration that was sent but rejected by Apple stays **Not registered**, with Apple's reason under it.

### Hidden until verified

On the inline card form, the popup and the express buttons, Apple Pay is left out while the domain is not verified. If the status cannot be read (provider unreachable), the button stays. The separate payment page does not depend on the store's domain ([[cloudcart-pay-hosted-page]]).

### The Apple Pay switches are locked while not verified

The two switches, **Apple Pay** in **Checkout display** and **Apple Pay express button** in **Express checkout** ([[payment-providers-cloudcart-pay-settings]]), cannot be turned on while the domain is not verified. A switch already on (or never saved) can still be turned off, and other settings still save; if the status cannot be read, the change goes through. The message, under the switch and on a refused save: *"Apple Pay can be turned on once Apple has verified the store domain. Register it in the Apple Pay domain section."* The lock applies whichever card form display is chosen.

### The verification file is served automatically

Apple checks a verification file on the store's domain. CloudCart serves it on every storefront domain, also while the store is in maintenance or expired; the merchant uploads nothing.

The file is the one CloudCart Pay issues for that domain and account, fetched before each registration and refreshed about every hour. If CloudCart Pay cannot be reached, the last good copy keeps being served; a domain that never had one serves nothing until it can be fetched, and Apple's check fails meanwhile. A domain without a CloudCart Pay account behind it gets CloudCart Pay's general file.

### One Apple Pay provider per domain

A domain can carry only one provider's Apple Pay verification file. When **Revolut** is active with its Apple Pay option on, its file is served; otherwise **PayPal** advanced card payments with Apple Pay on; only when neither is, CloudCart Pay's. Such a store cannot verify the same domain for CloudCart Pay at the same time. See [[payment-providers-revolut]] and [[payment-providers-paypal-acdc]].

### Which host is registered

Apple verifies each host name separately and exactly: `example.com` and `www.example.com` are two registrations. **Register domain** registers the store's primary domain, the one shown on the card. A domain with no registration is also registered automatically when a shopper reaches it (at most once an hour per domain, without holding up the page; nothing registers on a schedule), and the button comes back on its own within about an hour of Apple accepting. That is the host the shopper is on, in practice the primary domain, since every other domain is redirected to the primary before a page loads ([[settings-domains-primary]]). After the primary domain changes, the card shows the new domain; if it reads **Not registered**, click **Register domain**. The store's own CloudCart address (`*.cloudcart.net`) is registered like any other domain when it is primary.

The verification file's address is answered on every host directly, without the redirect to the primary domain or to https. CloudCart Pay's documentation requires the file to be reachable over public https. **Register domain** checks neither the domain's DNS nor its certificate: a domain whose DNS does not yet point to the store, or that has no certificate yet, is sent but fails Apple's check, and the card shows Apple's reason.

### Apple Pay also needs the wallet switched on

The **Apple Pay** switch for the place must be on (**Checkout display** for the card form, **Apple Pay express button** for the express buttons), and the shopper must use a device and browser that support Apple Pay. See [[payment-providers-cloudcart-pay-settings]].

## Related

- [[payment-providers-cloudcart-pay]] — hub.
- [[payment-providers-cloudcart-pay-settings]] — the Settings tab that holds this card.
- [[cloudcart-pay-checkout-flow]] / [[cloudcart-pay-express-checkout]] — where Apple Pay appears.
- [[cloudcart-pay-hosted-page]] — the payment page, which needs no store-domain verification.
- [[settings-domains]] — the store's domains.
- [[payment-providers-revolut]], [[payment-providers-paypal-acdc]] — their Apple Pay takes precedence on the domain.

## Open questions

- None.
