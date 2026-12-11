---
type: feature
nav_path: "Settings → Domains → DNS / Cloudflare"
route_name: domains.settings
route_path: /admin/settings/domains
aliases: ["Manage DNS", "DNS records", "Cloudflare zone", "Cloudflare for SaaS", "Custom Hostname", "Nameserver change", "Proxy toggle", "Orange cloud", "DKIM", "SPF", "DMARC", "DNS-only", "Activate domain modal"]
tags: [settings, domains, dns, cloudflare, custom-hostname, email-auth]
plan_gates: ["custom_hostname"]
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[settings-domains]]. See the hub for related aspects (add flow, SSL, primary, deletion, plan gates).

# Domains — DNS / Cloudflare

## Purpose

How the merchant connects a domain to CloudCart's DNS and edits its records: the Activate Domain modal, the Manage DNS modal, the per-record Proxy setting, where an outside service's records go, and the legacy hosted-mailbox records.

## Where to find it

Settings → Domains → a row's **DNS Records** column: **Manage DNS** once the domain has a zone; before that **Activate DNS Records** (or **Custom hostname** when the store has CNAME slots).

## What the merchant can do here

### Activate Domain modal — the two-path picker

Opens right after a domain is added, from **Activate DNS Records**, or when **Domain active** is switched on before DNS is set. Title *"Activate Domain"*, subtitle *"To activate the domain you need to choose one of these two methods:"*.

**Method 1 — Complete domain management and DDoS protection (Recommended)**

- Button **Enable DNS Record management** (**Manage DNS Records** once a zone exists) → the standard Cloudflare zone.

**Method 2 — Domain management via CNAME (Not recommended)** — only shown when `!domainData.purchase_namecome`:

- Plan badges **CC Pro**, **CC Master**, **Unicorn**; *"Not recommended!"* and *"This option requires a CNAME record in your domain's DNS settings. Your online store will NOT be protected from attackers!"*
- Button **Manage with CNAME** (orange) → uses a `custom_hostname` slot ([[settings-domains-plan-gates]]) and attaches the domain as a Cloudflare custom hostname; the merchant keeps their DNS and creates one CNAME to the store's `*.cloudcart.net` address. Details: [[settings-domains-external-dns]].

### Manage DNS modal — Mode 1: Zone pending

- Header *"Change nameservers"*: *"Log in to your domain management and remove these nameservers:"* (the current ones), then *"Replace with the following nameservers:"* (CloudCart's).
- **Save changes** — polls Cloudflare; closes once `status=active`.

### Manage DNS modal — Mode 2: Zone active

- Header: *"Manage DNS Records"*. Subtitle: *"Create, edit or delete DNS records"*.
- **+ Add DNS Record** adds an empty inline row.
- Columns: **Type** (A / CNAME / MX / TXT — the only types that can be added, see [[settings-domains-dns-records]]), **Host name**, **Answer**, **Proxy** (Yes / No), **Priority** (MX only), **Actions** (Delete).
- Rows are inline-editable; picking a Type other than MX presets **Proxy** to Yes, so set No for a subdomain that is not the website. Delete opens *"Delete record?"*.
- **Host name** takes the full name (`mail.example.com`) or the part before the domain (`mail`, `@` for the root); CloudCart's own records use the short form, and the table lists full names.

## Settings & fields

- **DNS record types that can be added**: A / CNAME / MX / TXT.
- **Per-record Proxy** (Cloudflare's orange cloud): Yes = traffic goes through Cloudflare's proxy. No = DNS-only.

## Business rules

### Cloudflare zone activation flow (standard zone)

1. The merchant clicks **Enable DNS Record management** → CloudCart creates the zone (root and `www` CNAMEs to the store, a one-time copy of the root's MX and TXT records — see [[settings-domains-external-dns]]) → status **Pending**.
2. Merchant changes nameservers at their registrar to the pair the DNS modal shows while the zone is pending. The pair is the one Cloudflare assigns to the zone, so the modal, not a fixed list, gives the names.
3. Cloudflare detects propagation → zone status becomes `active` (minutes to 48 hours).
4. Once active, the DNS records table unlocks for editing.

### A subdomain with the nameserver method

For a store domain such as `shop.example.com`, CloudCart first asks for a zone for the subdomain itself. When the DNS service accepts only registered domains as zones, the zone is created for `example.com` in CloudCart's account, and the nameservers to change are those of `example.com` at its registrar: the whole registered domain's DNS then runs on CloudCart, its other records included ([[settings-domains-dns-record-values]]). If `example.com` is attached to a store of another account, activation stops with *"The domain example.com does not belongs to you!"*. A subdomain whose parent's DNS stays with another provider is connected with **Manage with CNAME** instead ([[settings-domains-external-dns]]).

### Two Cloudflare modes — standard zone vs Custom Hostname (Cloudflare for SaaS)

- **Standard Cloudflare zone** (`cloudflare_zone_id` set): the merchant's domain has its own zone — DNS records of types A, CNAME, MX and TXT managed in the DNS modal. The recommended method, and the only one for CloudCart-purchased domains.
- **Cloudflare Custom Hostname / SaaS** (`cloudflare_hostname_id` set): the platform attaches the merchant's domain as a custom hostname under CloudCart's own zone. The merchant keeps DNS at their original provider and only points a CNAME to CloudCart. This is the path that consumes the `custom_hostname` plan-feature quota — see [[settings-domains-plan-gates]].

The merchant picks the method in the Activate Domain modal. In CNAME mode every record stays at the merchant's DNS provider, and the row shows a **Custom hostname** link instead of **Manage DNS**.

### Proxy guidance

Storefront records (root and `www`) stay proxied; the store still sees the visitor's real IP, so [[settings-banned-ip]] still works. Non-HTTP services (mail, SSH, FTP) must be DNS-only.

### TXT and MX records — Proxy is forced to DNS-only by the backend

The per-record Proxy choice is overwritten on save for some record types:

- **TXT records** — always `proxied=false`.
- **MX records** — always `proxied=false`.
- **CNAME records pointing to `*.cloudcart.net`** — always `proxied=true`, required for the storefront to work.
- **A records** keep the merchant's choice, defaulting to Yes, so a mail server's A record must be set to No by hand.

### Which DNS an outside service's records go in

While a domain uses CloudCart's nameservers, this zone is its public DNS: every record for an outside service (an external mailbox's MX / SPF / DKIM / DMARC, a Google verification TXT, a marketing sender's records) goes here, and records left at the registrar's old DNS have no effect. The zone sits in CloudCart's Cloudflare account, so a service's automatic "sign in to your DNS provider" verification cannot be used: add its TXT record here by hand (for Google Search Console, the [[apps-google-search-console]] meta tag is the alternative). A domain may publish only one SPF record and one `_dmarc` record (an email-standards rule): add a new sender's `include:` to the existing SPF instead of adding a second one. CloudCart writes no SPF, DKIM or DMARC by default ([[apps-google-workspace]], [[apps-smtp]]).

### Legacy hosted-mailbox records

The discontinued hosted mailbox service ([[settings-emails-discontinued]]) wrote an MX to `mail.cloudcart.com`, `v=spf1 mx ~all`, a `_dmarc` TXT and a DKIM TXT at `<domain>._domainkey`, only on CloudCart-purchased domains, when a domain's first mailbox was activated. New mailboxes cannot be created, so a zone holds these only from that time; replace them when moving mail to another provider.

## Related

- [[settings-domains]] — hub.
- [[settings-domains-add-flow]] — what happens before the DNS step.
- [[settings-domains-primary]] — the Powered-by-CloudCart header check that runs at `/.well-known/acme-challenge/_selftest` and the verification gates for set-as-primary.
- [[settings-domains-plan-gates]] — `custom_hostname` quota and the PlanFeature modal upsell triggered by Method 2.
- [[apps-smtp]] / [[apps-smtp-settings]] / [[apps-google-workspace]] — external mail-provider configuration that goes into the TXT records.
- [[settings-emails]] — the discontinued hosted mailboxes behind the legacy records.
- [[settings-domains-external-dns]] — CNAME mode, what a nameserver change copies, moving DNS away.

## Open questions

None.
