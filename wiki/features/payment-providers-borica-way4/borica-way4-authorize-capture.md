---
type: feature
nav_path: "Settings → Payment methods → Borica Way4 → Authorize & Capture"
route_name: apps.borica_way4.overview
route_path: /admin/payment-providers/borica_way4
aliases: ["Borica manual capture", "Borica authorize", "Borica pre-authorize", "Borica TRTYPE 12", "Borica TRTYPE 21", "Borica TRTYPE 22", "Borica two-phase", "authorize_payment plan gate"]
tags: [paymentproviders, payment-providers, borica-way4, authorize, capture, manual-capture]
plan_gates: [authorize_payment]
created: 2026-06-10
updated: 2026-12-11
source_count: 1
---

> Part of [[payment-providers-borica-way4]]. See the hub for related aspects (setup/CSR, settings, payment lifecycle, save card, refund/sync).

# Borica Way4 — Authorize & Capture (manual capture)

## Purpose

This aspect documents the **two-phase** card-payment flow: the platform first **authorises** the card (reserves funds without charging), then **captures** the funds later — typically after the merchant confirms the order can ship. Useful for pre-orders, partial stock confirmation, or any flow where the merchant wants to avoid charging cards for orders they'll cancel. This is gated by the `authorize_payment` plan feature.

## Where to find it

- The **Authorize payment** dropdown lives on the Borica Way4 settings page — see [[borica-way4-settings-fields]].
- The **Capture** + **Cancel authorization** actions live on the order details page — see [[orders-payment-capture]].

## What the merchant can do here

- **Switch the provider to Manual capture** by setting **Authorize payment** to **Manual capture**, or let shipping capture it with **Automatic capture** (if the plan supports `authorize_payment`).
- **Capture an authorized payment** from the order details page — see [[orders-payment-capture]].
- **Cancel an authorization** from the order details page (releases the hold without charging).
- **Switch Authorize payment back to Disabled** at any time — only future orders use the new mode; existing authorised orders retain their mode.

## Settings & fields

The Authorization-mode dropdown is the only field that belongs to this aspect; it lives on the main Borica settings page and is documented as a row in the field table on [[borica-way4-settings-fields]]:

| Field / Control | What it does | Default | Validation / notes |
|-----------------|--------------|---------|--------------------|
| **Authorize payment** | **Disabled** (charge immediately, `TRTYPE=1`), **Automatic capture** or **Manual capture** (authorize now via `TRTYPE=12`, capture via `TRTYPE=21` on shipping or with the button). | Disabled | Server returns *"Your plan does not support authorized payments."* if the current plan lacks the `authorize_payment` feature — see [[plan-gates]]. |

The Capture / Cancel-authorization actions themselves are not on the Borica settings page — they live on the order details page; see [[orders-payment-capture]].

## Business rules

### Two TRTYPE values gate the flow

The flow is identified by Borica's `TRTYPE` (transaction type) values:

| TRTYPE | Meaning | When used |
|--------|---------|-----------|
| `1` | Purchase | Authorize payment = Disabled. Funds charged at once. |
| `12` | Pre-authorize | Authorize payment = Automatic capture or Manual capture. Funds reserved on the card without charging. Order moves to `Authorized`. |
| `21` | Capture | Triggered from the order details page, or on shipping with Automatic capture ([[orders-payment-capture-auto-triggers]]), for an Authorized payment. Sends the stored payment amount. |
| `22` | Cancel authorization | Triggered later from the order details page. Releases the hold without charging. |

With **Authorize payment = Disabled** (default), `TRTYPE=1` is sent and the payment is charged at once; there is nothing to capture or cancel. **Automatic capture** and **Manual capture** both pre-authorize; they differ only in who captures (shipping, or the button).

### Plan gate — `authorize_payment`

The Authorization-mode dropdown is **plan-gated** through the `authorize_payment` feature key. Lower-tier plans see the dropdown but the server rejects the save with the verbatim error:

> *"Your plan does not support authorized payments."*

See [[plan-gates]] for the cross-cutting plan-feature concept.

### Capture window

Borica's default authorization window is typically **7 days**. After that the authorization expires bank-side and the funds are released automatically — a subsequent `TRTYPE=21` capture will fail. The merchant should capture before the window closes.

> `(verify)` — the exact 7-day default may vary by issuer / card scheme. Borica documents it as bank-configurable; CloudCart does not surface a countdown in the admin.

### Capture amount

The platform sends the **payment row's stored amount** as the capture amount. Borica also accepts a smaller amount in the `TRTYPE=21` request, and the stored amount follows the order: an order edited **down** before capture is captured at the smaller amount. There is no separate capture-amount field ([[orders-payment-capture-amount-exceeds]]).

### Save card + Authorize — pick one

When both **Save Customer Card** is ON and **Authorize payment = Automatic or Manual capture**, the runtime picks the **authorize** branch — the token-save branch is skipped on the authorize call. The two flags can coexist in configuration but the merchant should pick one for clarity. Auto-capture + Save Customer Card is the most common pairing. See [[borica-way4-save-card-wallets]].

### Sync still reconciles authorized payments

A still-pending `Authorized` payment is reconciled by the platform's 5-minute sync — see [[borica-way4-refund-sync]] for the cadence. The `-24` "transaction not found" auto-cancel rule applies to the authorize phase too.

## How it works (verified against backend)

### Authorize payment = Automatic or Manual capture

1. The customer pays at checkout. The platform sends the purchase form with `TRTYPE=12` (pre-authorize) — see [[borica-way4-payment-lifecycle]] for the full purchase request shape.
2. Borica reserves funds on the card. The customer sees a successful payment; the issuer holds the amount.
3. The order moves to `Authorized` in CloudCart (per the status-code mapping in [[borica-way4-payment-lifecycle]]).
4. The merchant later opens the order details page and either:
   - **Captures** — clicks the Capture action; the platform sends `TRTYPE=21` with the stored `RRN` + `INT_REF` and the payment row's amount. On `RC=00`, payment status becomes `Completed`.
   - **Cancels** — clicks the Cancel-authorization action; the platform sends `TRTYPE=22` with the stored `RRN` + `INT_REF`. On `RC=00`, payment status becomes `Canceled`.

### Authorize payment = Disabled

1. The customer pays at checkout. The platform sends `TRTYPE=1` (purchase).
2. On `RC=00`, the payment is `Completed` immediately. There is no later capture step.
3. The Capture / Cancel-authorization actions on the order details page are not available for this payment.

### Refund vs Cancel authorization

The two are distinct. Cancel authorization (`TRTYPE=22`) only applies before capture — it releases the hold. After capture, only **refund** (`TRTYPE=24`) is possible — see [[borica-way4-refund-sync]].

## Related

- [[payment-providers-borica-way4]] — hub.
- [[borica-way4-settings-fields]] — where the Authorization-mode dropdown lives.
- [[borica-way4-payment-lifecycle]] — base purchase flow that this aspect extends with TRTYPE 12 / 21 / 22.
- [[borica-way4-refund-sync]] — refund vs cancel-authorization distinction.
- [[orders-payment-capture]] — the order-details action that triggers `TRTYPE=21`.
- [[orders-payment-refund]] — the order-details refund action (for already-captured payments).
- [[payment-status]] — Authorized → Completed / Canceled state transitions.
- [[plan-gates]] — the `authorize_payment` plan feature gating this aspect.

## Open questions

- ⏸️ Whether the 7-day authorization window is bank-fixed or merchant-tunable on Borica's side. CloudCart does not surface a countdown today. `(verify)`
