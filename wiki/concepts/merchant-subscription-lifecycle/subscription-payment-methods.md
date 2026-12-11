---
type: concept
nav_path: "Concept → Merchant subscription lifecycle → Payment methods (card / bank transfer)"
aliases: ["Subscription payment methods", "Saved card on file", "Stripe vs Braintree billing", "Card vault", "3D Secure card registration", "Pay subscription by bank transfer", "Pay without card", "Manual bank transfer invoicing", "Card validation throttle", "HTTPS required for card", "Delete card support only"]
tags: [billing, subscription, payment, card, stripe, braintree, bank-transfer, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[merchant-subscription-lifecycle]]. See the hub for the other aspects (states, renewal-retry, expiration, cancellation, feature packs, invoices, support flow).

# Subscription payment methods

## Definition

CloudCart charges the merchant for every paid recurring item (plan, feature pack, paid app, expert service, paid theme) via a **single saved card on file** stored in the merchant's billing-side gateway. There is exactly ONE card on file at a time — adding a new card REPLACES the previous one. There is no card-picker, no primary / backup card. The actual saved-card management UI is the side panel documented on [[billing-cards]], opened from the *Payment method* button in the Details area's header OR from the *pencil icon* on [[billing-invoicing]] OR inline in the Checkout panel during any purchase.

The only other instrument is **bank transfer**, used for long-term contract invoices and renewals that CloudCart's team records as paid by bank; the admin itself offers no way to pay other than the card.

## Scope

What this page covers: the saved card on file (one per account, replacement-only, masked view); the Stripe vs Braintree gateway split + 3DS rules; the card-validation throttle; the HTTPS-required rule; the lack of a Delete-card UI; paying without the card (bank transfer for contracts); card holder vs invoiced company.

What it does NOT cover: the retry pipeline that charges the card — see [[subscription-renewal-retry]]; the invoice details printed on each invoice — see [[subscription-invoices]] + [[billing-invoicing]]; the transaction history — see [[details-billing]].

## Contrasts

- **Saved card on file vs storefront payment providers** — the card on file charges the MERCHANT for the platform subscription. The storefront [[payment-providers|payment providers]] accept payments from CUSTOMERS. Two entirely separate gateway integrations.
- **Stripe vs Braintree** — gateway assigned at account provisioning; merchant cannot switch from the UI. Behaviour differs at 3DS (see below).
- **Add a card vs Replace a card** — no difference; saving a new card always replaces. No "primary / backup" concept.
- **No CloudCart delete button** — the gateway's card form inside the panel has its own remove action ([[billing-cards-replacement-and-deletion]]).
- **Card-on-file vs manual bank transfer** — manual bank transfer is used by LTA-contract / invoiced enterprise accounts (`lta_contract_id` set). A contract cycle has its own step in the daily run; an invoice paid by bank transfer is marked paid by the account manager.

## Where it applies

### The saved card on file — key rules

- **Exactly ONE card on file at a time.** Adding a new card REPLACES the previous one. No card-picker, no primary / backup.
- **The merchant cannot view full card numbers** — only brand, masked last 4, expiry month/year, country of issuance.
- **Two gateways**, set at account provisioning: **Stripe** or **Braintree**. Merchant cannot switch from the UI.
- **3D Secure mandatory at card-registration.** Braintree rejects nonces that aren't 3DS-verified; Stripe runs SetupIntent 3DS as part of the card-add.
- **Too many card saves in a short time** are refused with *"Service temporary disabled. Too many card validations."* until the period passes; successful saves can count too.
- **HTTPS required on primary domain** to add a card — `http://` primary domains see *"Your primary domain `<host>` uses insecure (http) connection!..."* and the gateway module is not loaded at all.
- **Replacement** — CloudCart's screens change the card only by replacing it.

### Where the card is opened

The card-management side panel is reached from three places: (1) Profile dropdown → **Billing / Cards** (owner-only) → `/admin/details/billing` → *Payment method* button in the header; (2) pencil icon on [[billing-invoicing]]; (3) inline within any Checkout side panel. Direct browser navigation to `/admin/billing/card` returns 404 — the panel is always opened via in-app links.

### 3D Secure (3DS) — gateway differences

- **Both gateways** — 3DS runs at card registration on [[billing-cards]]. Renewal charges, and the **Renew** button, charge the saved card in the background with no challenge; a charge the issuer wants authenticated fails with *"Authentication required"* and is cleared by re-saving the card ([[billing-cards-renewal-charging]]).
- **Braintree path** — a purchase in the admin that asks for 3DS (for example a domain purchase) can open the issuer's challenge before paying ([[billing-cards-braintree-flow]]).

### Paying without the card on file

The admin's own payment paths are card-only: the checkout at `/admin/checkout` (first purchase, plan change, packs, apps, themes) and the **Renew** button on the subscriptions list both charge the saved card. There is no bank-transfer, SEPA, iDEAL or payment-link option in them, also for a new self-serve store's first plan. A Past due plan is cleared by Renew (or by the next automatic retry) after the card is replaced on [[billing-cards]].

Bank transfer exists on CloudCart's side only:

- **Long-term contracts** (`lta_contract_id` set). Their subscriptions are left out of the standard renewal list; the same daily run bills each contract cycle at its instalment price, as an invoice payable by bank transfer (IBAN on the invoice), which the account manager marks paid. A contract with a fully paid term completes and returns to regular billing, with no penalty. A contract left unpaid is handled by the daily `expire:subscriptions` sweep, and any penalty invoice covers only what is still unpaid — see [[contracts]].
- **A renewal recorded as paid by bank transfer** by CloudCart's team for a subscription.

### Card holder and invoiced company

The card on file belongs to the merchant account; the invoice details are kept per store ([[billing-invoicing]]). The platform does not compare the card holder's name with the invoiced company: changing the invoice details leaves the card as it is, and replacing the card leaves the invoice details as they are. Who the Terms of Use treat as the store's owner is on [[terms-of-use-account-support]].

### The card on file across the lifecycle

- **At first plan purchase** — adding the card is part of the Checkout flow. Without a card, the **Pay now** button is disabled.
- **During [[subscription-renewal-retry|the daily retry loop]]** — the next auto-retry uses whatever card is on file at the time. Updating the card mid-loop can rescue a Past due subscription without merchant action.
- **During [[subscription-expiration|the takeover]]** — [[billing-cards]] stays in the allowlist; the merchant can update the card to unblock Renew.
- **Card expired** — the card is NOT auto-replaced. The merchant must manually replace it on [[billing-cards]] before the next retry can succeed.

## Related

- [[merchant-subscription-lifecycle]] — hub.
- [[billing-cards]] — the saved-card management side panel.
- [[billing-invoicing]] — the invoice details printed on each invoice (the OTHER prerequisite at checkout).
- [[details-billing]] — transaction history (charge-by-charge view of attempts against the card).
- [[subscription-renewal-retry]] — the pipeline that charges the card on file.
- [[contracts]] — end of a contract's term and the penalty invoice.
- [[expired-subscription]] — [[billing-cards]] stays accessible during the takeover.
- [[payment-providers]] — storefront payment providers (NOT the same gateway as the saved card on file).

## Open Questions

- ⏸️ **Mid-flight 3DS on the Braintree path** — verify the exact `liabilityShifted` resubmit handshake under the modern Vue Checkout panel (the legacy Smarty flow is documented; modern Vue path may differ).
