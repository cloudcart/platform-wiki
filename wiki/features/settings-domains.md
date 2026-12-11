---
type: feature
nav_path: "Settings → Domains"
route_name: domains.settings
route_path: /admin/settings/domains
aliases: ["Domains", "Custom domains", "Domain management", "SSL", "DNS", "Домейни", "Custom URL", "ДНС", "Transfer domain to another registrar", "Трансфер на домейн", "Задай като основен", "Премахни"]
tags: [settings, domains, ssl, dns, cloudflare, namecom]
plan_gates: ["domains", "custom_hostname"]
created: 2026-05-21
updated: 2026-12-11
source_count: 11
---

# Domains

## Purpose

The screen where the merchant manages all custom domains pointing at their CloudCart store: the always-present CloudCart subdomain (e.g., `mystore.cloudcart.net`), zero or more **externally-owned** domains the merchant adds and verifies via DNS, and zero or more **CloudCart-purchased** domains bought directly through this page via the integrated Name.com reseller flow. The actions per domain are listed below.

CloudCart's domain stack on this page:

- **Cloudflare** — managed DNS + DDoS protection, in CloudCart's own account. The merchant picks one of two methods per domain: CloudCart's nameservers (full DNS control) or **Manage with CNAME** (merchant keeps DNS, one CNAME points to CloudCart). See [[settings-domains-dns-cloudflare]] and [[settings-domains-external-dns]].
- **Name.com registrar** — powers the "Buy a domain" search and checkout flow. See [[settings-domains-add-flow]].
- **Let's Encrypt** — automated SSL via the `lets_encrypt` app, paid in some countries ([[apps-lets-encrypt]]). External certs supported but the merchant manages renewal. See [[settings-domains-ssl]].
- **CNAME plan feature** — paid plan-feature pack controlling how many CNAME-style domains the merchant can attach; shown as the "Other domains" usage chip. See [[settings-domains-plan-gates]].

A domain added here can serve a Nitrogen storefront: that routing is done on the storefront's **Domains** tab ([[nitrogen-storefront-overview]]).

## Where to find it

Sidebar → Settings → **Domains**. Breadcrumb: "Settings → Domains". Route: `/admin/settings/domains`. Globe icon. Bulgarian title *Домейни*.

## What the merchant can do here

### Page header
- **Primary domain card** at top with "Primary" badge.
- **"Other domains" section** with additional attached domains.
- **+ Add domain** opens the Add New Domain modal — see [[settings-domains-add-flow]].
- **CNAME usage chip** (e.g., `2 of 3 CNAME slots used`) — see [[settings-domains-plan-gates]].

### Per-domain row actions
- **Activate / deactivate** toggle (primary cannot be deactivated).
- **Set as primary** (*Задай като основен*) — confirmation modal + hard redirect on success. See [[settings-domains-primary]].
- **SSL** — opens the SSL Modal. See [[settings-domains-ssl]] + [[settings-ssl]].
- **Manage DNS** — nameserver steps while pending, records table once active ([[settings-domains-dns-records]]).
- **Registered through CloudCart** strip (CloudCart-purchased domains only, at the bottom of the domain's card on desktop and mobile) holds the registrar actions:
  - **Renew** — at any date. See [[settings-domains-add-flow]].
  - **WHOIS contacts** — edit the registrant contacts. See [[settings-domains-add-flow]].
  - **Transfer to another registrar** — store owner only, confirmed with the owner's two-factor authentication: unlocks the domain and gives its transfer (EPP) code; a **Transfer pending** badge shows in the strip until it completes. See [[settings-domains-transfer-out]].
- **Remove** (*Премахни*) — see [[settings-domains-deletion]] (asymmetric for external vs CloudCart-purchased).

### Empty state
No custom domains beyond the CloudCart subdomain: centered "Add domain" CTA.

## Sub-pages (in this cluster)

This feature is split into 10 aspect pages, each covering one slice. The Assistant should drill into the matching aspect rather than read every page.

- [[settings-domains-add-flow]] — Add New Domain modal: "Add existing" + "Buy new" sub-flows, WHOIS / ICANN, IDN domains, renewal warning, no inbound-transfer path.
- [[settings-domains-domain-types]] — external vs CloudCart-purchased domains, and the fixed `*.cloudcart.net` subdomain.
- [[settings-domains-transfer-out]] — the owner moves a CloudCart-bought domain to another registrar: two-factor confirmation, transfer code, what blocks it (unpaid invoices, first 60 days, expiry), the 30-day re-lock, DNS download, the e-mails.
- [[settings-domains-dns-cloudflare]] — the two connection methods; the Manage DNS modal (pending vs active); the Proxy setting and which records get force-overridden; the legacy hosted-mailbox records.
- [[settings-domains-dns-records]] — the records table: labels, record types, saving, errors.
- [[settings-domains-dns-record-values]] — what each record field accepts.
- [[settings-domains-dns-outside-services]] — outside services' records; how soon public.
- [[settings-domains-external-dns]] — Manage with CNAME, no A-record / IP method, what is copied on a nameserver change, moving DNS away.
- [[settings-domains-edge-security]] — edge blocks and country rules, request logs, outside safety filters (ISP, antivirus, Safe Browsing).
- [[settings-domains-ssl]] — Let's Encrypt vs external SSL; renewal; expiry fallback to `*.cloudcart.net`.
- [[settings-domains-primary]] — single-canonical-URL rule; set-as-primary verification gates (DNS / SSL / Powered-by-CloudCart header check at `/.well-known/acme-challenge/_selftest`); hard redirect on switch.
- [[settings-domains-deletion]] — deletion safety (primary cannot be deleted); asymmetric behaviour for external vs CloudCart-purchased; model-boot cleanup hooks; `hosts` table is platform-wide unique.
- [[settings-domains-plan-gates]] — the `custom_hostname` allowance; which plans can buy CNAME slots; usage chip; PlanFeature upsell.

## Settings & fields

### Per-domain row — visible columns

| Column | What the merchant sees |
|--------|------------------------|
| **Domain hostname** | E.g., `mystore.bg` or `mystore.cloudcart.net`, with a **Primary** badge on the primary domain and an **Active** / **Inactive** badge for the Domain active state. An added external domain starts **Inactive**. |
| **Date created** / **Expires on** | Expiry is the registration expiry of a domain bought here, N/A otherwise. **Renew** is in the **Registered through CloudCart** strip below. |
| **SSL** | **Secured** / **Not secured**; on an external domain, **Manage SSL** or **Install SSL**. |
| **DNS Records** | Pending / Active badge when the domain has a CloudCart DNS zone, and the link **Manage DNS**, **Custom hostname** or **Activate DNS Records**. |
| **Domain active** | Toggle on a non-primary custom domain; a status badge on the primary and on the `*.cloudcart.net` address. |

## Business rules

### Domain types and the CloudCart subdomain

An **external** domain stays registered (and renewed) with the merchant's own registrar; a **CloudCart-purchased** domain is renewed with **Renew**, can have its WHOIS contacts edited and can be transferred out by the owner. The store's `*.cloudcart.net` subdomain is fixed at signup and cannot be renamed in the admin. Details: [[settings-domains-domain-types]].

### Side effects on save

Adding or removing a domain clears cached primary-host references; a new primary triggers a **hard redirect** ([[settings-domains-primary]]).

### Permissions

Requires the Domains permission section. Moderators without the `settings.domains` grant from [[settings-staff]] do not see this entry in the sidebar.

### Common errors

| Error | What it means |
|---|---|
| *"Invalid domain headers"* | External domain set-as-primary attempted but DNS doesn't yet point at CloudCart. Wait for propagation (up to 48h) or fix nameservers. See [[settings-domains-primary]]. |
| *"The domain already exists in the system"* | Already attached to a CloudCart store (this one included, also in its `www.` / bare form). Platform-wide uniqueness — see [[settings-domains-deletion]]. |
| *"Plan limit reached"* | No **Manage with CNAME** slot left. Upgrade plan or buy a slot. See [[settings-domains-plan-gates]]. |
| DNS edit failures | Transient DNS service issues. Retry; if persistent, contact support. |
| Domain purchase failed | Payment declined, insufficient funds, or restricted TLD. See [[settings-domains-add-flow]]. |

## Related

- [[settings]] — parent hub.
- [[settings-general]] — Store settings; it has no store-address field: the store's web address is its primary domain.
- [[settings-cart]] — checkout URL uses the primary domain.
- [[settings-ssl]] — companion SSL screen; opened from row's Manage SSL action.
- [[apps-lets-encrypt]] — the app that provisions the free SSL certificates used here.
- [[plan]] — the plan controls how many external domains the merchant can attach.
- [[plan-gates]] — concept page on plan-based feature gating.
- [[plan-vs-feature-pack]] — pack-checkout flow used to buy additional CNAME slots.
- [[settings-staff]] — `settings.domains` permission grant.
- [[settings-admin-notifications]] — gates the SSL-expiry alerts emitted by the daily sweep.
- [[settings-domains-domain-types]] — domain types and the CloudCart subdomain.
- [[domain]] — entity page.

## Open questions

None — all previously-flagged items resolved or distributed to sub-pages.
