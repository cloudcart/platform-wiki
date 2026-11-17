---
type: feature
nav_path: "Settings → Domains → Transfer to another registrar"
route_name: domains.settings
route_path: /admin/settings/domains
aliases: ["Transfer to another registrar", "Transfer domain out", "Move my domain to another registrar", "Domain transfer", "Outbound domain transfer", "Transfer code", "EPP code", "Auth code", "Unlock domain", "Transfer pending", "Cancel transfer", "Download DNS records", "Registered through CloudCart", "Transfer two-factor confirmation", "Трансфер на домейн", "Прехвърляне на домейн към друг регистратор", "Код за трансфер", "EPP код", "Отключване на домейн"]
tags: [settings, domains, namecom, registrar, transfer, owner-only, 2fa]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 2
---

> Part of [[settings-domains]]. See the hub for related aspects (add flow, DNS / Cloudflare, SSL, primary, deletion, plan gates).

# Domains — Transfer to another registrar

## Purpose

The store owner can move a domain **bought through CloudCart** to a registrar of their choice, on their own, from the Domains screen. The action unlocks the domain and hands out its transfer code (also called EPP or auth code); the owner then starts the transfer at the new registrar. CloudCart charges nothing for this; the new registrar usually bills one year of renewal for taking the domain in. The store stays online the whole time, because the domain keeps CloudCart's nameservers.

There is still no transfer the other way, into CloudCart ([[settings-domains-add-flow]]).

### Aspect pages

- [[settings-domains-transfer-out-owner-2fa]] — who may transfer, and how the owner confirms with two-factor authentication.
- [[settings-domains-transfer-out-process]] — what blocks a transfer, what happens after the code is issued, why the store keeps working.

## Where to find it

Settings → Domains → the card of a CloudCart-bought domain → the **Registered through CloudCart** strip at the bottom of the card → **Transfer to another registrar** (after **Renew** and **WHOIS contacts**, which sit in the same strip on desktop and mobile). Address: `/admin/settings/domains`. It opens the window *"Transfer to another registrar"*. The Bulgarian labels of the window come from the admin's translations held outside the code (verify the exact wording); the e-mails (on [[settings-domains-transfer-out-owner-2fa]] and [[settings-domains-transfer-out-process]]) have their Bulgarian text in the code.

## What the merchant can do here

- See whether the domain can be transferred now, and if not, why and from when.
- Read the DNS note, see the current nameservers and **Download DNS records** (the domain's DNS zone as a text file to import at a new DNS provider).
- Press **Unlock and get transfer code** and confirm with **two-factor authentication** ([[settings-domains-transfer-out-owner-2fa]]): the domain is unlocked and its code appears in the window with a **Copy** button. The same code is e-mailed.
- While a transfer is pending: open the window again, **Get transfer code** again (a fresh two-factor confirmation each time), or **Cancel transfer**, which locks the domain again (*"The transfer was cancelled and the domain is locked again."*).

## Settings & fields

| Element | What it is |
|---|---|
| **Registered through CloudCart** (strip at the bottom of the domain's card) | Shown only on CloudCart-bought domains. Holds **Renew**, **WHOIS contacts** and, for the owner, **Transfer to another registrar**. |
| **Transfer to another registrar** (button in the strip) | Shown only to the **store owner**, only on CloudCart-bought domains. Staff do not see it. |
| **Transfer pending** (yellow badge in the strip) | Shown to everyone who sees the domain while a transfer is pending. |
| Intro line | *"Move {domain} to a registrar of your choice. CloudCart does not charge for this; your new registrar usually bills one year of renewal for the transfer."* |
| **Before you start: DNS** | *"A registrar transfer does not move DNS. The domain keeps using CloudCart nameservers, so your store and e-mail keep working. If you later change the nameservers, first recreate all DNS records at your new DNS provider, including the ones that point your store to CloudCart."* Followed by *"Current nameservers:"*. |
| **Download DNS records** | Offered when the domain has a DNS zone at CloudCart. Downloads a text file named after the domain. |
| WHOIS line | *"The registrant contacts move with the domain. To change them first, use WHOIS contacts on the domain."* |
| Owner note | *"Only the store owner can do this. You confirm it with two-factor authentication."* No password field. |
| **Unlock and get transfer code** / **Get transfer code** | The first label before a transfer is pending, the second while one is. Opens the **Two-factor authentication** dialog; the transfer window steps aside while it is open and comes back after it. |
| **Two-factor authentication** dialog | *"Signed in as: {e-mail}"*, an **Authentication code** field, **Cancel** and **Verify**. The owner types the 6-digit code from their authenticator app, or, if they have no authenticator app set up, the code e-mailed to them ([[settings-domains-transfer-out-owner-2fa]]). |
| Error inside the window | A start that fails shows its reason in the window itself, not as a passing notice. A stale or already used confirmation: *"The confirmation has expired. Please confirm again."* |
| Code box + **Copy** | After success: *"The domain is unlocked. Give this transfer code to your new registrar to start the transfer. We also sent it to your e-mail."* and *"If the transfer has not started by {date}, we lock the domain again."* |
| **Transfer in progress** (note) | *"The domain was unlocked on {date}. If the transfer has not started by {date}, we lock the domain again. You can get the transfer code again below, or cancel the transfer."* |
| **Cancel transfer** | Shown while a transfer is pending; locks the domain again. |

## Business rules

### Who can do it, and the two-factor confirmation

Only the **store owner**, and only for a domain bought through CloudCart; a Moderator sees the **Transfer pending** badge but not the action. The owner confirms with **two-factor authentication** (authenticator app, or a code e-mailed to the admin e-mail), and each confirmation releases the code once. Details: [[settings-domains-transfer-out-owner-2fa]].

### Blocks, the code and what follows

A transfer is blocked by an unpaid CloudCart invoice, the registrar's first 60 days, an expired registration, or a domain no longer under CloudCart's registrar account. Once the code is issued it is e-mailed; an hourly check turns the row into an ordinary domain registered elsewhere when the transfer completes, and the domain is locked again after **30 days** without one. The store keeps working, because nameservers do not change. Messages and steps: [[settings-domains-transfer-out-process]].

### Removing is not transferring

**Remove** on the row only detaches the domain from the store; the registration stays where it is ([[settings-domains-deletion]]). To take the registration elsewhere, use this transfer.

## Related

- [[settings-domains]] — hub.
- [[settings-domains-transfer-out-owner-2fa]] — who can transfer and the two-factor confirmation.
- [[settings-domains-transfer-out-process]] — blocks, the code's e-mails, the hourly check, the 30-day re-lock.
- [[settings-domains-add-flow]] — buying a domain, Renew, WHOIS contacts; no inbound transfer.
- [[settings-domains-external-dns]] — moving DNS away from CloudCart after the transfer.
- [[settings-domains-deletion]] — Remove vs transfer.
- [[subscription-invoices]] — the unpaid invoices that block a transfer.
- [[domain-lifecycle]] — where the transfer sits in a domain's life.
- [[merchant-roles]] — owner vs Moderator.
- [[account-cc2fa]] / [[account-cc2fa-email]] — the owner's authenticator app and the e-mailed code that confirm the transfer.

## Open questions

- The Bulgarian labels of the window, the strip and its buttons come from the admin's translations held outside the code (verify the wording).
- The question on the e-mailed-code check moved to [[settings-domains-transfer-out-owner-2fa]].
