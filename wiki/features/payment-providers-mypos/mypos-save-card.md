---
type: feature
nav_path: "Payment Providers → myPOS → Save customer card"
route_name: apps.mypos.overview
route_path: /admin/payment-providers/mypos
aliases: ["myPOS save card", "myPOS CardToken", "myPOS tokenisation", "myPOS saved cards", "myPOS IAPurchase", "myPOS per-environment save switches", "Запазена карта myPOS"]
tags: [paymentproviders, payment-providers, mypos, save-card, tokenisation, cardtoken]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[payment-providers-mypos]]. See the hub for related aspects (setup & config pack, payment lifecycle, refund & sync).

# myPOS — Save customer card

## Purpose

This aspect documents myPOS's **CardToken-based tokenisation** — the "Save customer card" feature that lets signed-in (non-guest) customers store a card on their first myPOS purchase and re-use it on later checkouts without re-entering the number. myPOS has separate save-card switches for Test and Live, so a merchant can test the saved-card flow without touching live behaviour.

## Where to find it

The two switches live on the myPOS Settings page — **Test Save customer card** (visible when Mode = Test) and **Live Save customer card** (visible when Mode = Live). Both are documented field-by-field on [[mypos-setup-config-pack]]. The signed-in customer sees and removes the stored card at the checkout's payment step, under the myPOS method ([[checkout-step-payment]]); the admin shows no saved cards ([[customers-details-payments]]).

## What the merchant can do here

- **Enable Save customer card per environment** — turn on CardToken-based tokenisation independently for test and live.
- Saved cards are not shown in the admin: the customer sees them at the checkout's payment step ([[checkout-step-payment]]); the customer details Payments tab ([[customers-details-payments]]) lists payment transactions.
- **Understand the saved-card failure message** the customer sees so support can guide them to remove a stale token.

## Settings & fields

Two independent boolean switches (no other fields specific to this aspect):

| Switch | Stored key | Default | Notes |
|--------|-----------|---------|-------|
| **Test Save customer card** | `test_save_card` | `no` | Visible when Mode = Test. Independent of the live switch. |
| **Live Save customer card** | `save_card` | `no` | Visible when Mode = Live. Independent of the test switch. |

Full field layout and the card-rendering mechanics are on [[mypos-setup-config-pack]].

## Business rules

### Save customer card flow (CardToken)

When **Save customer card** is ON AND the buyer is signed in (non-guest), the platform:

1. **First purchase** — the platform sends `CardTokenRequest = CARD_TOKEN_REQUEST_PAY_AND_STORE` on the purchase. The customer enters their card on myPOS's page, completes 3DS, and on success myPOS returns `CardToken`, `PAN` (masked), `ExpDate`, and `CardType`. The platform stores these on the customer's `CustomerCard` record.
2. **Subsequent purchases** — when the customer picks myPOS again **and the Save customer card switch of the current Mode is still on**, the platform calls `IAPurchase` (Initial-Auth Purchase) directly with the stored `CardToken` — myPOS processes the charge server-to-server, without showing the hosted page and without any step from the customer. With the switch off, the stored card is left unused: the checkout opens myPOS's hosted page as for any card payment and no new token is requested. The stored card itself stays on the customer until it is removed.
3. If a saved-card charge fails, the shopper sees *"Payment failed. Please remove the saved card and try again."* as the error message on the checkout, at the moment the order is placed. This is CloudCart's fixed English text for **any** unsuccessful answer from myPOS (for example status 5, which the myPOS SDK names "invalid params"); it is not a storefront translation key, so [[settings-translations]] cannot change it. The same text is written to the order's administrator note, and myPOS's own status and message are kept in the payment's log. The payment becomes `failed` and the order `cancelled`.
   - Why removing the card is the advice: while a customer has a saved myPOS card and Save customer card is on, **every** myPOS checkout charges that card, with no option to enter another one. Once it is removed, the next checkout opens myPOS's page again and, on success, stores a new token.
   - What exactly myPOS rejected behind a given status code is myPOS's to say (verify with myPOS).
4. The customer removes a saved card at the checkout's payment step: when they pick myPOS, the card shows as brand, masked number and expiry, with an × icon and a **Delete** (Изтрий) link; a confirmation is asked first. My account → Payments lists payments only, not cards ([[customer-account]]).

Guest checkouts never tokenise — save-card requires a signed-in customer with an account to attach the `CustomerCard` to.

### Separate save-card switches per environment

`test_save_card` and `save_card` are independent flags; only the one matching the current **Mode** is read. [[payment-providers-icard]] and Stripe ([[stripe-save-card]]) also keep separate test and live save-card switches, while BORICA has a single switch (see [[payment-providers-borica-way4]]).

### One saved card per customer, not per environment

The platform keeps **one** saved myPOS card per customer; it is not tagged with the Mode it was saved in, and a new successful save replaces it. A card saved while Mode is Test therefore stays on the customer after the store switches to Live, and with Live Save customer card on, that customer's next myPOS checkout is charged with the stored test token. Whether myPOS's live environment accepts a token issued by its test environment is myPOS's to answer; a refused charge ends with the fixed failure text above, and removing the card lets the next checkout store a live token.

### Card brand labelling

The platform's save-card helper maps each myPOS card network to a brand label that the customer sees next to their stored card: VISA → "Visa", VPAY / Visa Electron → "Visa", Mastercard → "MasterCard", Maestro → "Maestro", JCB → "JCB". The masked `PAN` and `ExpDate` returned by myPOS are stored alongside the token for display.

### Interaction with capture mode

The saved-card path uses myPOS's single-message `IAPurchase` — there is no delayed-capture variant for tokenised charges, consistent with the auto-capture-only rule on [[mypos-refund-sync]].

## Related

- [[payment-providers-mypos]] — hub.
- [[customers-details-payments]] — the customer's payment transactions.
- [[payment-providers-borica-way4]] — alternative card gateway with a single (not per-environment) save-card switch.
- [[customer]] — the entity the `CustomerCard` token attaches to.

## Open questions

_None._
