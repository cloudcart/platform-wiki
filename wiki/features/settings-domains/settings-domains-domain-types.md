---
type: feature
nav_path: "Settings → Domains"
route_name: domains.settings
route_path: /admin/settings/domains
aliases: ["External domain", "CloudCart-purchased domain", "Domain bought through CloudCart", "Domain from another registrar", "cloudcart.net subdomain", "Rename store subdomain", "Change cloudcart.net address", "Външен домейн", "Домейн купен през CloudCart", "Поддомейн cloudcart.net"]
tags: [settings, domains, dns, namecom]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 11
---

> Part of [[settings-domains]]. See the hub for related aspects (add flow, DNS / Cloudflare, SSL, primary, deletion, transfer out, plan gates).

# Domains — external, CloudCart-purchased and the CloudCart subdomain

## Purpose

The three kinds of domain a store has on the Domains screen and the rules that follow from each: an **external** domain the merchant brought from another registrar, a **CloudCart-purchased** domain bought through the Buy a domain flow, and the store's fixed `*.cloudcart.net` subdomain.

## Where to find it

Sidebar → Settings → **Domains** (`/admin/settings/domains`). The **Source badge** on each domain row says "External" or "CloudCart".

## What the merchant can do here

- Tell an external domain from a CloudCart-purchased one by the row's **Source badge**.
- Renew, edit WHOIS contacts and transfer out only a CloudCart-purchased domain (the **Registered through CloudCart** strip).
- Get a different storefront URL by buying or attaching a custom domain and setting it as primary; the CloudCart subdomain cannot be renamed in the admin.

## Settings & fields

No fields of its own; the row columns are on [[settings-domains]].

## Business rules

### "External" vs "CloudCart-purchased" domains

- **External** (`external=yes`): merchant brought the domain from another registrar (GoDaddy, Namecheap, etc.). They change nameservers to point at CloudCart's Cloudflare nameservers. CloudCart does NOT manage renewal — the merchant keeps paying their original registrar.
- **CloudCart-purchased** (`cloudcart=1`, and also `external=yes`, so it is handled like an external domain on Remove and in the primary checks; `purchase_namecome=1` after transform): bought through the Buy a domain flow via Name.com. The registration is renewed when the merchant clicks **Renew** (charged to the plan's card); a daily alert warns from one month before to one month after expiry — see [[settings-domains-add-flow]].

This distinction drives downstream rules — see [[settings-domains-deletion]] (asymmetric delete) and [[settings-domains-add-flow]] (renewal + WHOIS edit only for CloudCart-purchased).

A CloudCart-purchased domain can leave CloudCart: the store owner transfers it to another registrar from its row ([[settings-domains-transfer-out]]). Once the transfer completes, the row becomes an ordinary external domain (no expiry, no Renew) and stays connected to the store on CloudCart's nameservers.

### CloudCart subdomain is fixed at signup

The store's `*.cloudcart.net` subdomain is assigned at store creation and is NOT editable anywhere in the admin panel. Renaming requires CloudCart support intervention. Workaround for merchants wanting a different storefront URL: buy or attach a custom domain and set it as primary — the CloudCart subdomain stays as a permanent fallback URL.

## Related

- [[settings-domains]] — hub.
- [[settings-domains-add-flow]] — buying a domain.
- [[settings-domains-renewal]] — renewal, expiry alert and WHOIS contacts.
- [[settings-domains-transfer-out]] — moving a CloudCart-purchased domain to another registrar.
- [[settings-domains-deletion]] — asymmetric delete for external vs CloudCart-purchased.
- [[settings-domains-primary]] — setting a custom domain as primary.
- [[settings-domains-dns-cloudflare]] — CloudCart's nameservers.
- [[domain]] — entity page.

## Open questions

- None specific to this aspect.
