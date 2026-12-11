---
type: feature
nav_path: "Settings → Domains → Registered through CloudCart → Renew / WHOIS contacts"
route_name: domains.settings
route_path: /admin/settings/domains
aliases: ["Domain renewal", "Renew domain", "Domain renewal warning", "Domain expiry", "Domain is paid to", "WHOIS contacts", "Registered through CloudCart", "Подновяване на домейн", "Домейн е платен до", "Можете да го подновите от ТУК"]
tags: [settings, domains, namecom, whois, registrar, renewal]
plan_gates: ["domains", "custom_hostname"]
created: 2026-11-17
updated: 2026-12-11
source_count: 5
---

> Part of [[settings-domains]]; an aspect of the [[settings-domains-add-flow|Add domain flow]].

# Domains — renewal, expiry and WHOIS contacts

## Purpose

How a domain bought through CloudCart is renewed, edited and warned about after purchase: the **Registered through CloudCart** strip with **Renew**, **WHOIS contacts** and **Transfer to another registrar**, the daily expiry alert, the renewal price, and what happens when a registration lapses.

## Where to find it

Settings → Domains → the domain's card → **Registered through CloudCart** strip at the bottom (CloudCart-purchased domains only, desktop and mobile).

## What the merchant can do here

- **Renew** a CloudCart-purchased domain at any date.
- **Edit the WHOIS contacts** of the registration.
- **Transfer it to another registrar** (store owner only) — [[settings-domains-transfer-out]].

## Settings & fields

The WHOIS contact fields are the ones filled in at purchase (registrant name, address, email, phone), listed on [[settings-domains-add-flow]].

## Business rules

### Per-domain row — renewal + WHOIS edit (CloudCart-purchased only)

These actions sit together in the **Registered through CloudCart** strip at the bottom of the domain's card (desktop and mobile); the **Expires on** column shows only the date.

- **Renew** button: on every CloudCart-purchased domain, whatever the date. It opens the checkout with the renewal price; paying charges the plan's card at once (an invoice for the domain service) and extends the registration by one year at the registrar.
- **WHOIS contacts edit**: lets the merchant update the registrant contact info that ICANN requires on file.
- **Transfer to another registrar** (store owner only): unlocks the domain and gives its transfer code. See [[settings-domains-transfer-out]].

### Renewal and expiry

- **Only Renew renews.** No CloudCart job renews or charges a registration by itself. A daily job posts an Important admin alert for each CloudCart-purchased domain from one month before to one month after its expiry date: *"Domain {domain} is paid to {date}. You can renew it from HERE"* (*"Домейн {domain} е платен до {date}. Можете да го подновите от ТУК"*).
- The renewal price is the registrar's current price plus CloudCart's margin, so it can differ from the first year. It is independent of the SSL sweep at 25 days ([[settings-domains-ssl]]).
- The admin has no auto-renew switch for the registration, and CloudCart sets none at the registrar when it registers the domain. Whether the registrar still accepts a renewal after the expiry date, and at what price, is the registrar's rule.
- A lapsed registration stops resolving. The store stays on its `*.cloudcart.net` address, but a lapsed **primary** keeps the other addresses redirecting to it, the admin included — see [[settings-domains-primary]].

### Certificate and domain after a lapse

- The daily certificate sweep does not read the registration date. It renews a Let's Encrypt certificate only when the domain still reaches the store, so while the registration is lapsed the certificate renewal fails.
- When that certificate expires, the expiry fallback runs ([[settings-domains-ssl]]): a primary domain is switched back to the `*.cloudcart.net` address and the domain is deactivated; an additional domain is deactivated.
- **Renew** changes nothing in the domain's DNS: the nameservers set at purchase stay in place. A domain the fallback deactivated stays inactive after the renewal until the merchant switches **Domain active** on again and replaces the expired certificate ([[settings-ssl]]); a former primary is set as primary again with **Set as primary** ([[settings-domains-primary]]).

## Related

- [[settings-domains]] — hub.
- [[settings-domains-add-flow]] — buying the domain in the first place.
- [[settings-domains-transfer-out]] — moving the domain to another registrar.
- [[settings-domains-ssl]] — the separate SSL sweep at 25 days.
- [[settings-domains-primary]] — what a lapsed primary does.
- [[billing-cards]] — the plan's card charged on renewal.

## Open questions

- None.
