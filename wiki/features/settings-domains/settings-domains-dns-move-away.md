---
type: feature
nav_path: "Settings → Domains → DNS kept elsewhere"
route_name: domains.settings
route_path: /admin/settings/domains
aliases: ["Move DNS away from CloudCart", "Change nameservers back", "Own Cloudflare account", "DNS zone after leaving CloudCart", "Domain stops working after nameserver change", "DNS after plan expires", "Смяна на DNS сървърите", "Преместване на DNS"]
tags: [settings, domains, dns, cname, custom-hostname, nameservers]
plan_gates: ["custom_hostname"]
created: 2026-11-17
updated: 2026-11-17
source_count: 1
---

> Part of [[settings-domains]]; an aspect of [[settings-domains-external-dns]].

# Domains — moving DNS away from CloudCart, and after the plan expires

## Purpose

What happens when a domain's nameservers move away from CloudCart (to another DNS host or the merchant's own Cloudflare account): what stays, how to keep the store reachable, what an outside proxy can break, where mail records go; and what happens to the DNS zone when the store's plan expires.

## Where to find it

Settings → Domains → a row's **DNS Records** column: **Custom hostname** and **Manage DNS**. The nameserver change itself is made at the domain's registrar, outside CloudCart.

## What the merchant can do here

- **Move DNS away:** new nameservers, with the store kept reachable through the **Manage with CNAME** mode ([[settings-domains-external-dns]]).

## Settings & fields

No fields of its own; the CNAME name and target are on [[settings-domains-external-dns]].

## Business rules

### Moving DNS away from CloudCart

- **Nothing is deleted or exported** (except the records download in the transfer window of a CloudCart-bought domain, [[settings-domains-transfer-out]]). The CloudCart zone stays in CloudCart's account with its records; CloudCart's code never deletes such a zone, not when the domain is removed, not at plan expiry, not when the store is deleted. **Manage DNS** then edits only that unused zone.
- The row's DNS badge no longer reads **Active**, and **Set as primary** asks to fix the DNS first unless the store has CNAME slots.
- To keep the store reachable, attach the domain with **Manage with CNAME** and create the CNAME at the new DNS host. Without it CloudCart's edge has no active entry for the domain (verify).
- On the merchant's own Cloudflare account, whether that CNAME may be proxied and which SSL mode it needs are Cloudflare's rules for traffic between accounts, not CloudCart's.
- The certificate and primary checks request `http://<domain>/.well-known/acme-challenge/_selftest` (Let's Encrypt also tries the `www` form), follow no redirect and expect CloudCart's `x-powered-by: cloudcart.com` header. A proxy in front that redirects plain http to https, or drops that header, makes Let's Encrypt renewal and **Set as primary** fail.
- **Mail:** store notifications need no record, because they are sent From `noreply@cloudcart.com` ([[omnichannel-mails-customisation-limits]]). The Email channel's four records, tracking CNAME included, are added by hand ([[email-channel-dns-records]]). An outside mailbox's or the [[apps-smtp|SMTP app]]'s records go wherever the domain's DNS is hosted.

### After the plan expires

The zone keeps resolving: nothing in the platform removes or pauses it at plan expiry, and **Manage DNS** keeps saving, because the settings pages and their API stay reachable in the expired lock ([[expired-subscription-redirect]]). Let's Encrypt renewals stop for an expired store, and a staff-run command can deactivate its custom domains ([[settings-domains-ssl]]).

## Related

- [[settings-domains]] — hub.
- [[settings-domains-external-dns]] — Manage with CNAME, and what is copied when DNS moves to CloudCart.
- [[settings-domains-transfer-out]] — the records download in a transfer window.
- [[settings-domains-ssl]] — Let's Encrypt renewal and the header check.
- [[settings-domains-primary]] — **Set as primary** checks.
- [[email-channel-dns-records]] — the Email channel's records.
- [[expired-subscription-redirect]] — the expired lock.

## Open questions

- Whether the edge serves a domain whose zone is no longer active and that has no custom hostname (the code offers no such path).
