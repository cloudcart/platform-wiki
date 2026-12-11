---
type: feature
nav_path: "Marketing → Channels → Channels setup → Email → DNS records"
route_name: campaigns-channels
route_path: /admin/marketing/campaigns/channels
aliases: ["Email DNS records", "SPF DKIM Tracking DMARC", "Domain verification", "Tracking CNAME", "Cloudflare auto-CNAME", "Domain.VerifySpf", "Domain.VerifyDkim", "Domain.VerifyDMARC", "Domain.VerifyTracking", "Valid DKIM not found", "No valid tracking domain found", "Proxied tracking CNAME", "DNS записи за имейл", "DKIM запис"]
tags: [marketing, channels, email, dns, dkim, spf, dmarc, cloudflare]
plan_gates: ["campaign.channel.email"]
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[marketing-channels-email]]. See the hub for the other aspects (setup wizard, Elastic Email sub-account, webhook feedback, send pipeline, suspend thresholds, settings pane).

# Email channel — DNS records

## Purpose

Before the Email channel can send campaigns, the sender domain must pass **four DNS checks** — SPF, Tracking CNAME, DKIM and DMARC — run by the Verify step of the setup wizard ([[email-channel-setup-wizard]]).

## Where to find it

Setup wizard, **Step 3 — Verify**. Title: *Verification for domain "{domain}"*. Four cards (*"SPF Record"*, *"Tracking CNAME"*, *"DKIM Record"*, *"DMARC Record"*); the footer **Verify** button runs the checks (`GET /email/configuration/verify-domain`).

## What the merchant can do here

- Copy each record's value (toast: *"Copied to clipboard"*) and add the records at the DNS provider (the Tracking record is auto-created on Cloudflare zones — see below).
- Click **Verify** to run all four checks against Elastic Email; **Change Domain** returns to Step 2 without losing profile data.

## Settings & fields

### Domain DNS records — the four required entries

| Record | Type | Host | Value shown on the card | What it does |
|--------|------|------|----------------------|---------------|
| **SPF** | TXT | `@` | `v=spf1 a mx include:_spf.elasticemail.com ~all` | Authorises Elastic Email to send mail as the domain. Only one SPF record may exist, so merge the include into an existing SPF. |
| **Tracking** | CNAME | `tracking` | `api.elasticemail.com` | Routes open / click tracking through the merchant's own domain. Auto-created on Cloudflare-managed zones. |
| **DKIM** | TXT | `api._domainkey` | The value shown on the **DKIM Record** card, unique to the domain | Public key receivers use to validate signed headers; prevents spoofing. |
| **DMARC** | TXT | `_dmarc` | `v=DMARC1;p=none;pct=100;rua=mailto:<store email>;ruf=mailto:<store email>` (pre-filled with the store's email) | Reporting policy combining SPF + DKIM. |

The SPF and tracking values are the same text for every store, and the DMARC value differs only by the store's email; the DKIM value is the domain's own. Copy each value from its card.

Each card carries a "Status" badge. Every press of **Verify** runs all four checks one after another (up to 10 seconds each); a failed check does not stop the others, so every card shows its own result: *"Not verified"* with a *"Verification status"* row in Elastic Email's own wording, or *"Verified"* with *"Verified successfully"*.

## Business rules

### All four must pass — partial verify is not accepted

If any check fails, none is warn-only: the channel stays unverified and no webhook is registered. The merchant fixes the failing record and clicks Verify again.

Only the overall verified flag is stored, and the checks never re-run after passing, so DNS that breaks later goes unnoticed. Existing SPF or DMARC records on the domain, how soon **Verify** sees a new record, and what removing the records or moving the DNS does are on [[email-channel-dns-changes]].

### The DKIM value is the domain's own

Elastic Email issues a separate 2048-bit key when a domain is added to the store's sub-account and accepts only that key, so copy the value from the **DKIM Record** card. A record with another value fails with *"Valid DKIM not found"*. For a domain with no key from Elastic Email (older domains, a service error), or a store with no sub-account yet, the card shows an older shared value.

A store stuck on *"Valid DKIM not found"* replaces the TXT at `api._domainkey` with the card's value; a store verified earlier with the old shared value stays verified.

### Tracking CNAME is auto-created on Cloudflare-managed zones

When the picked domain's DNS is on CloudCart's Cloudflare zone, CloudCart creates the `tracking.{domain}` → `api.elasticemail.com` CNAME itself: when the domain is picked, if the zone is Active by then, and each time **Manage DNS** (or **Enable DNS Record management**) is opened on Settings → Domains while the channel is set up, for the domain being opened, whichever domain the channel sends from, with the zone Pending too. It creates **only** this record: the merchant adds SPF, DKIM and DMARC (and, for self-managed DNS, the CNAME too). Tracking links then use `https://tracking.example.com/...`.

### The Tracking CNAME must not be proxied

The `tracking.{domain}` CNAME must stay **DNS-only** (grey cloud). With Cloudflare's proxy (orange cloud) on, Cloudflare answers DNS for `tracking.{domain}` with its own edge IPs and hides the CNAME, so the tracking check fails (*"No valid tracking domain found"*) and verification is blocked.

- Since late August 2026 the platform creates the record **unproxied**.
- An existing proxied record is reset to unproxied only when the domain is saved in Step 2 (re-saving the same domain via **Change Domain** counts), or when DNS is changed under Settings → Domains for an already-configured channel. Clicking **Verify** alone does not fix it.
- A CNAME the merchant adds by hand in the store's DNS management defaults to **proxied**, so the proxy must be switched off on it.
- A tracking record at another DNS host is never touched by CloudCart; its proxy setting is changed at that host.

### Domain registration is idempotent

Saving Step 2 skips registering a domain that is already on the sub-account, so re-editing the domain creates no duplicates.

### Only after full pass: webhook registration

When all four checks pass, the platform marks the channel verified and registers the delivery-status webhook on the sub-account (once; an existing one is kept), for sent, opened, clicked, unsubscribed, complaint and bounced events. See [[email-channel-webhook-feedback]] for what it delivers.

### DMARC report addresses

The `rua` and `ruf` addresses in the DMARC value are the store's email from Settings → General ([[settings-general-store-details]]) at the time the card is shown, so DMARC reports that receiving mail services send go to that mailbox. The record lives in the domain's DNS and is changed there. The checks never re-run after verification, so editing or removing the addresses later does not change the channel's verified state.

### The store's `*.cloudcart.net` address can't be verified

The Step 2 list holds every domain of the store in [[settings-domains]], including its `*.cloudcart.net` address. CloudCart runs no check of its own on the choice: Elastic Email accepts or rejects the domain, and its message shows under the **Domain** field. The `*.cloudcart.net` address has no DNS zone the store can edit, so its records can't be added and Verify can't pass. The sender domain is in practice one the merchant owns.

### Changing the domain after verification

**Edit Domain** on a verified channel does not re-run these checks or change the sender; what moves sending to a new domain is on [[email-channel-setup-wizard]].

## Related

- [[marketing-channels-email]] — hub.
- [[email-channel-setup-wizard]] — Step 3 hosts these cards; Step 2 picks the domain.
- [[email-channel-webhook-feedback]] — the webhook that's registered after full pass.
- [[email-channel-elastic-email-account]] — domain lives under the per-store sub-account.
- [[settings-domains]] — where merchant adds the domain to the store first.
- [[settings-domains-dns-cloudflare]] — Cloudflare-managed zones that enable auto-CNAME for the Tracking record.
- [[email-channel-dns-changes]] — existing SPF / DMARC records, Verify timing, records removed or DNS moved.

## Open questions

None.
