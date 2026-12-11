---
type: feature
nav_path: "Profile → Billing → Payment method → HTTPS & throttle"
route_name: admin.billing.card
route_path: /admin/billing/card
aliases: ["HTTPS prerequisite", "Insecure domain warning", "Card-add throttle", "AJAX-only", "Service temporary disabled", "Too many card validations"]
tags: [billing, payment-method, https, ssl, throttle, rate-limit, prerequisites]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[billing-cards]]. See the hub for the other aspects (Stripe flow, Braintree flow, 3DS + security, replacement, renewal, display summary).

# Payment cards — HTTPS, throttle & access prerequisites

## Purpose

Before the merchant can open the gateway module at all, the **Payment method** panel enforces three gate conditions:

1. The store's primary domain must use **HTTPS** — otherwise the panel shows a warning and the module is never loaded.
2. The account must not have saved too many cards in a short time — otherwise the save is refused before the gateway is called.
3. The request must come in via AJAX from inside the admin — direct URL access returns 404.

This aspect documents all three gates and the merchant-visible messages each one produces.

## Where to find it

- The HTTPS warning is shown inside the `/admin/billing/card` panel itself, in place of the gateway module, via the `card/add_modal_warn.blade.php` template.
- The throttle error surfaces inline in the panel on save attempts.
- The AJAX-only behaviour is invisible — direct navigation to `/admin/billing/card` returns 404.

## What the merchant can do here

- Fix the HTTPS prerequisite by either switching the primary domain to the store's main CloudCart address named in the warning (`<handle>.cloudcart.net`, always HTTPS — [[settings-domains]]), or installing an SSL certificate via [[settings-domains]] / [[apps-lets-encrypt]] and then re-setting their custom domain as primary.
- Wait and try again later when the too-many-validations message appears — the block lifts by itself.
- Re-open the panel from inside the admin (the **Payment method** button, [[billing-cards]]) rather than via direct URL.

What the merchant **cannot** do here: bypass the HTTPS check, ask support to lift the throttle (it's a self-healing counter), or open the panel via direct URL (the AJAX guard blocks it).

## Settings & fields

There are no editable settings on this screen — the three gates are enforced unconditionally by the backend.

Verbatim insecure-domain warning text shown inside the panel when the primary domain is `http://`:

> *"Your primary domain `<primary_host>` uses insecure (http) connection! To manage your payment method the primary domain should use a secure (https) connection. You can switch to domain `<main_host>` or add SSL certificate from: Settings -> Domains"*

Verbatim error shown when too many cards were saved in a short time:

> *"Service temporary disabled. Too many card validations."*

## Business rules

### HTTPS on the primary domain is a hard block

When the merchant's store primary domain is `http://` (no SSL certificate), the panel refuses to load the gateway module entirely. Instead the `card/add_modal_warn.blade.php` template renders:

- Header — same localised *Payment provider* label as the gateway variants, but **no Save button**.
- Body — yellow `.alert-warning` box with the warning text quoted above. No `<div id="payment-element">`, no `<div id="dropin-container">`, no JS includes for either gateway.

The merchant cannot proceed — must fix HTTPS first. The same warning is also shown on the [[settings-domains]] / [[settings-general]] screens when the merchant tries to open the panel from there.

The backend route handler (`addCard`) picks `add_modal_warn.blade.php` based on the primary-domain HTTPS check — independent of which gateway the merchant is on (Stripe or Braintree) — see [[billing-cards-stripe-flow]] and [[billing-cards-braintree-flow]].

### Too many card saves in a short time

After several card saves on one merchant account in a short period, further saves are refused with *"Service temporary disabled. Too many card validations."* until the period has passed; the block then lifts by itself, and support has no override. A successful save can count toward it as well as a refused one, so replacing the card several times in a row can reach it.

### AJAX-only route access

If the merchant types `/admin/billing/card` directly into the browser address bar (a GET that is not an AJAX request), the platform returns **404**. The card panel is only reachable through the in-app entry points described in [[billing-cards]] — the **Payment method** button in the header of the Billing / Subscriptions section, the **Payment methods** card on Merchant profile, or a Checkout panel ([[services]]). A bookmarked or shared link to it opens nothing.

### HTTPS prerequisite holds for the Vue Checkout variant too

The card form inside Checkout (see [[plans-purchase]]) and on Merchant profile is the same form with the same checks: on an `http://` primary domain it shows the same warning, and the too-many-validations message applies there too.

## Related

- [[billing-cards]] — hub.
- [[settings-domains]] — where the merchant installs SSL and switches the primary domain.
- [[apps-lets-encrypt]] — the free SSL app most merchants use to unblock HTTPS.
- [[billing-cards-stripe-flow]] — gateway loaded when HTTPS is OK.
- [[billing-cards-braintree-flow]] — gateway loaded when HTTPS is OK.
- [[billing-cards-replacement-and-deletion]] — context for why merchants often hit the throttle (replace, replace, replace).

## Open questions

None.
