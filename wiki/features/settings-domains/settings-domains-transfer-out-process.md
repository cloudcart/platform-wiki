---
type: feature
nav_path: "Settings → Domains → Transfer to another registrar"
route_name: domains.settings
route_path: /admin/settings/domains
aliases: ["Domain transfer blocked", "The domain cannot be transferred right now", "60 days transfer lock", "Unpaid invoices domain transfer", "Transfer code for domain e-mail", "Domain transferred to new registrar", "Transfer cancelled after 30 days", "Store keeps working during domain transfer", "Код за трансфер на", "беше прехвърлен към новия ви регистратор", "Трансферът беше отказан"]
tags: [settings, domains, namecom, registrar, transfer]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 2
---

> Part of [[settings-domains]]; an aspect of [[settings-domains-transfer-out]].

# Domains — transfer out: blocks, the code and what follows

## Purpose

What can stop a transfer of a CloudCart-bought domain to another registrar (and the message for each), what happens once the transfer code is issued (the e-mails, the hourly check, the 30-day re-lock), and why the store keeps working throughout.

## Where to find it

Settings → Domains → the card of a CloudCart-bought domain → **Registered through CloudCart** strip → **Transfer to another registrar**. Address: `/admin/settings/domains`.

## What the merchant can do here

- Read why a transfer is blocked now, and from when it can start.
- After the code is issued: give it to the new registrar and start the transfer there.

## Settings & fields

The transfer window's fields are on [[settings-domains-transfer-out]].

## Business rules

### When the transfer is blocked

The window shows *"The domain cannot be transferred right now"* with one of these reasons, and no confirm button:

| Reason | Message |
|---|---|
| The store has an unpaid CloudCart invoice (an issued one that was not cancelled or taken back by a credit note) | *"Your store has unpaid invoices. Pay them first, then try again."* See [[subscription-invoices]]. |
| Fewer than 60 days since the domain was registered (registrar rule) | *"Registrars accept a domain for transfer 60 days after it was registered. You can transfer this domain from {date}."* |
| The registration has expired | *"The domain has expired. Renew it first, then transfer it."* Renew is on the same row ([[settings-domains-add-flow]]). |
| The registrar no longer holds the domain under CloudCart's account | *"This domain is no longer registered through CloudCart. If you have already transferred it, there is nothing left to do. Otherwise, contact support."* |

If the registrar does not answer, the window shows *"The registrar did not answer"* with its message. A start that fails shows *"The transfer could not be started"* with its reason, inside the window. Starting is limited to five tries in five minutes.

### What happens after the code is issued

1. The domain is unlocked at the registrar and the code is shown once in the window and e-mailed to the e-mail of the CloudCart account that owns the store, in that account's language. Subject: *"Transfer code for {domain}"* / *"Код за трансфер на {domain}"*. The e-mail also says to cancel in Settings → Domains and change the password if the owner did not ask for it.
2. The owner gives the code to the new registrar and starts the transfer there. CloudCart only unlocks the domain and issues the code: it does not switch WHOIS privacy off or change the registrant contacts (to change them first, use **WHOIS contacts**). Any approval the new registrar asks for, and where it sends it, is between the owner and that registrar.
3. A background check runs every hour. When the domain has left CloudCart's registrar account, the row becomes an ordinary domain registered elsewhere: no expiry date, no **Renew**, no **Transfer** action, no renewal alerts, and the domain's open service subscriptions are closed. The owner gets *"{domain} was transferred to your new registrar"* / *"{domain} беше прехвърлен към новия ви регистратор"*: from now on the new registrar renews it and bills for it.
4. If the transfer has not happened **30 days** after the first unlock, the domain is locked again and the owner gets *"The transfer of {domain} was cancelled"* / *"Трансферът на {domain} беше отказан"*. A new code can be requested later. Asking for the code again during the 30 days does not extend them.

### The store keeps working

A registrar transfer does not change nameservers. The domain stays on CloudCart's nameservers, stays connected to the store, and keeps its DNS records, SSL certificate and primary status. Moving the DNS away is a separate, later step the owner takes at the new registrar: first recreate every record at the new DNS provider (the downloaded file helps), including the ones that point the store to CloudCart, then connect the domain with **Manage with CNAME** so the store stays reachable ([[settings-domains-external-dns]]).

## Related

- [[settings-domains]] — hub.
- [[settings-domains-transfer-out]] — the transfer window and its fields.
- [[settings-domains-transfer-out-owner-2fa]] — who can transfer and the two-factor confirmation.
- [[settings-domains-add-flow]] — Renew, needed first for an expired domain.
- [[settings-domains-external-dns]] — moving DNS away after the transfer.
- [[subscription-invoices]] — the unpaid invoices that block a transfer.
- [[domain-lifecycle]] — where the transfer sits in a domain's life.

## Open questions

- None specific to this aspect; see [[settings-domains-transfer-out]].
