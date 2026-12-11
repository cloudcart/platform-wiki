---
type: feature
nav_path: "Settings → Domains → SSL → Auto-renewal"
route_name: domains.settings
route_path: /admin/settings/domains
aliases: ["SSL auto-renewal", "SSL renewal sweep", "ssl:sites", "renew_error", "Let's Encrypt renewal", "25-day renewal window"]
tags: [settings, ssl, certificate, lets-encrypt, renewal, background]
plan_gates: ["ssl_certificate"]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[settings-ssl]]. See the hub for the other aspects (automatic install, manual install, expiry fallback, edge propagation, troubleshooting).

# SSL — Auto-renewal mechanics

## Purpose

For **Let's Encrypt** certificates (`free=1`), the platform sweeps daily and renews any cert within the renewal window. The merchant does NOT need to take action — successful renewals are silent. **Manual certificates (`free=0`) do NOT participate** in this sweep; the merchant must renew them manually before expiry (see [[settings-ssl-manual-install]] and [[settings-ssl-expiry-fallback]]).

This page covers the sweep's timing, the renewal window threshold, what blocks renewal, and how renewal errors surface in the SSL modal.

## Where to find it

There is no merchant-visible renewal-configuration screen — the sweep runs automatically. What the merchant CAN see lives inside the Manage-existing-certificate state of the SSL modal (Sidebar → Settings → **Domains** → SSL action on a domain row):

- The **Renewal** badge — *"Automatic"* (green chip) for Let's Encrypt or *"Manual"* (purple chip) for external.
- The **Expiry date** — `DD.MM.YYYY` format, kept current by successful renewals.
- The **SSL ERROR** banner — red panel with the verbatim `renew_error` text when the last sweep failed.

## What the merchant can do here

### See the renewal status

The Manage state of the SSL modal shows the current renewal mode + expiry. For a successfully-renewing Let's Encrypt cert, the expiry date moves forward by ~90 days after each successful renewal; the merchant typically only notices renewal happening at all when checking the date.

### React to a failed renewal

If the daily sweep fails to renew a cert (DNS broken, ACME challenge can't reach the server, app subscription lapsed, etc.), the error is stored on the cert record as `renew_error` (text), surfaced in the modal as a red **SSL ERROR** banner with the verbatim error message, and raised as a Let's Encrypt Manager alert in the admin notifications. The merchant must:

1. Read the error in the banner (see [[settings-ssl-troubleshooting]] for the common messages and what they mean).
2. Fix the underlying issue (e.g., correct DNS in [[settings-domains]], re-purchase the [[apps-lets-encrypt]] app).
3. Wait for the next daily sweep, which retries every day until the certificate expires. The Manage state has no retry button — its only action is **Remove**, and the Automatic install tab appears only on a domain with no certificate (see [[settings-ssl-automatic-install]]).

### Understand why renewal might not happen

The merchant cannot directly disable the renewal sweep, but it WILL skip a Let's Encrypt cert in these cases:

- The cert is `free=0` (manual / external). The sweep targets only `free=1`.
- The cert is not yet within the **25-day** renewal window (see Business rules).
- The domain is inactive in [[settings-domains]].
- The store's billing status is `not_paid` (see Business rules).
- The Let's Encrypt Manager app is paid in the store's country and the store has no paid subscription to it.

## Settings & fields

### Manage-state fields relevant to renewal

| Field | What it shows |
|-------|---------------|
| **Source row** | Let's Encrypt logo + *"Managed by [Let's Encrypt Manager]"* (when `free=1`) OR external icon + *"Managed by external provider. You should change it manually before the expiration date."* (when `free=0`). |
| **Expiry date** | `DD.MM.YYYY` — read from the cert's `validTo`, updated on successful renewal. |
| **Renewal** badge | *"Automatic"* (green chip — Let's Encrypt) or *"Manual"* (purple chip — external). |
| **SSL ERROR** banner | Red panel with *"SSL ERROR: {error}"* — shown only when `renew_error` is non-null. Cleared automatically on the next successful renewal. |

There are NO renewal-config inputs on this UI — the sweep's behaviour is platform-wide, not per-store.

## Business rules

### Sweep timing — once per day, single-flighted

The platform-wide renewal job (artisan `ssl:sites`) runs **once per day** (interval 86 400 s, single-flighted on the `cc-system8` queue). It sweeps all candidate Let's Encrypt certs in one pass.

### Renewal window — 25 days

The sweep picks certificates with `valid_to < now + 25 days`. Practical impact:

- A freshly-issued Let's Encrypt cert (Let's Encrypt issues 90-day certs) sits idle for **65 days**, then enters the renewal window.
- If the merchant's DNS breaks mid-life, the SSL ERROR banner shows up no earlier than 25 days before expiry — which still gives the merchant 25 days to fix the underlying issue before the cert actually expires and [[settings-ssl-expiry-fallback]] fires.

### `not_paid` billing status blocks renewal

The sweep leaves out stores whose billing status is `not_paid` (expired CloudCart subscription), so their Let's Encrypt certs are not renewed. The expired-cert sweep leaves out the same stores, so no fallback runs for them either ([[settings-ssl-expiry-fallback]]); once the subscription is active again, both sweeps pick the store up at the next daily run.

### Let's Encrypt Manager subscription — only where the app is paid

The sweep checks the Let's Encrypt Manager app's price in the store's operation country. Where the app is free, certificates renew with no app subscription. Where it is paid, the store needs a paid subscription to the app; without one the sweep records *"Renew error: no active subscription"* (prefixed with the date) and does not renew, and the merchant re-purchases the app via [[apps-lets-encrypt]]. The sweep checks the subscription, not whether the app is installed: certificates keep renewing after an uninstall while the subscription is paid.

### CAA DNS records

Let's Encrypt checks CAA records before every certificate it issues, renewals included, and follows CNAMEs when it does (Let's Encrypt's own CAA documentation). A CAA record that does not permit `letsencrypt.org` makes issuance and renewal fail. The Manage DNS screen offers only A, CNAME, MX and TXT records ([[settings-domains-dns-records]]), so such a record can only come from DNS hosted elsewhere.

### `renew_error` is cleared on successful renewal

When a renewal succeeds after previously failing, `renew_error` is cleared and the SSL ERROR banner disappears with no merchant action.

### Common `renew_error` messages

The verbatim strings the merchant may see in the SSL ERROR banner are catalogued in [[settings-ssl-troubleshooting]]. The two most common are:

- *"Header x-powered-by not found for domain X"* — pre-renewal HTTP check can't find a CloudCart-identifying header on either the apex or `www.` variant. DNS isn't pointing at CloudCart anymore.
- *"Renew error: no active subscription"* — the Let's Encrypt Manager app's subscription has lapsed.

### Plan downgrade doesn't break in-flight renewals

The `ssl_certificate` plan-feature gate blocks new install / replace actions only; the renewal sweep does not check it.

### Cert chain push is separate from renewal

A successful renewal updates `validTo` and clears `renew_error`, but the new cert may need to be pushed to Cloudflare's edge and GCloud's LB before HTTPS at the edge reflects the renewal. The `pending` / `gcloud_pending` flags handle this — see [[settings-ssl-edge-propagation]].

## Related

- [[settings-ssl]] — hub.
- [[apps-lets-encrypt]] — the paid app subscription that gates the renewal eligibility check.
- [[settings-ssl-expiry-fallback]] — what happens when renewal fails and the cert actually expires.
- [[settings-ssl-troubleshooting]] — full catalogue of `renew_error` strings.
- [[settings-domains]] — DNS configuration; broken DNS is the single most common renewal-failure cause.

## Open questions

_None._
