---
type: feature
nav_path: "Settings → Domains → Manage DNS"
route_name: domains.settings
route_path: /admin/settings/domains
aliases: ["Domain verification TXT record", "Verify domain ownership", "Domain claim", "Business domain verification", "google-site-verification", "anthropic-domain-verification", "TXT verification record", "DNS propagation time", "How long until a DNS record is visible", "TXT record not found", "SPF record", "DKIM record", "DMARC record", "Верификация на домейн", "Потвърждаване на домейн", "TXT запис за верификация"]
tags: [settings, domains, dns, txt, verification, email-auth, third-party]
plan_gates: []
created: 2026-11-18
updated: 2026-11-18
source_count: 1
---

> Part of [[settings-domains]]; uses the table described on [[settings-domains-dns-records]].

# Domains — records for outside services: verification TXT, mail records, and how soon a record is public

## Purpose

How a merchant adds the DNS record an outside service asks for (a domain-verification or domain-claim TXT, an outside mailbox's or sender's mail records): which DNS it goes in, a worked TXT example, how soon the record is public, and what Google, Meta and Anthropic state in their own instructions. The host name and the value always come from the outside service; CloudCart neither generates nor checks them.

## Where to find it

Settings → Domains (`/admin/settings/domains`) → the domain's card → **DNS Records** (**DNS Записи**) → **Manage DNS** (**Управление на DNS**) → **+ Add DNS Record** (**Добавяне на DNS запис**). This path exists only for a domain on CloudCart's nameservers (see the first rule below).

## What the merchant can do here

- Add a verification or domain-claim TXT record by hand.
- Add an outside mailbox's or sender's MX, SPF, DKIM and DMARC records.

## What the merchant cannot do here

- **Let a service add its record automatically.** The zone sits in CloudCart's Cloudflare account, so a service's "sign in to your DNS provider" step cannot be authorised by the merchant. The record is added by hand.

## Settings & fields

A worked example: the service asks for a TXT record on the domain itself with the value `service-domain-verification=abc123`.

| Field | What to enter |
|---|---|
| **Type** (**Тип**) | TXT |
| **Host name** (**Име на хоста**) | `@` (the root). When the service names a sub-name instead, that name: `_verify`, or in full `_verify.example.com`. |
| **Answer** (**Отговор**) | The value exactly as the service shows it, pasted with its copy button, without surrounding quotation marks: `service-domain-verification=abc123`. |
| **Proxy** (**Прокси**), **Priority** (**Приоритет**) | Leave as they are: a TXT is always saved unproxied and has no priority. |

Then **Save** (**Запази**), check that the row shows the name and value as intended, and only then start the check at the service. Entry rules in full: [[settings-domains-dns-record-values]].

## Business rules

### Which DNS the record goes in

- **The card shows Manage DNS and the badge Active:** the domain is on CloudCart's nameservers, and this zone is its public DNS. Every record for an outside service goes here; a record left at the registrar's old DNS has no effect.
- **The card shows Custom hostname** (**Персонализиран hostname**): the domain is connected with **Manage with CNAME**, its DNS is at the merchant's own provider, and the record is added there ([[settings-domains-external-dns]]).
- **The store's `*.cloudcart.net` address:** no record can be added to it. A service that verifies by DNS needs a custom domain.

For Google Search Console the [[apps-google-search-console]] meta tag verifies the site without any DNS record.

### Adding next to what is there

A new TXT is a new row: it never replaces the records already on that name, and a verification TXT sits beside the SPF record on the root. Two limits come from the email standards, not from CloudCart: a domain publishes only one SPF record and one `_dmarc` record, so a new sender's `include:` is added into the existing SPF by editing that row. CloudCart writes no SPF, DKIM or DMARC of its own ([[apps-google-workspace]], [[apps-smtp]]); the Email channel's records are on [[email-channel-dns-records]].

A record covers only the name it is on: a service that verifies `shop.example.com` separately from `example.com` gets its own record on that name.

### How soon the record is public

- **CloudCart's side:** none. When *"Saved successfully"* (*"Успешно запазване"*) shows, the record is already in the zone.
- **Cloudflare's side** (its FAQ, https://developers.cloudflare.com/dns/faq/): a change "will take effect globally within 5 minutes, usually much less", and "old data may still remain cached until the TTL expires". Its automatic TTL is 300 seconds.
- **A check made too early:** a resolver that was asked for the name before the record existed may keep its "no such record" answer for the zone's negative-caching time. Cloudflare's default for that is 1,800 seconds (the SOA values on https://developers.cloudflare.com/dns/manage-dns-records/reference/dns-record-types/), and CloudCart does not change it. So: save the record first, start the service's check after; if the check ran before the record existed, repeat it after half an hour.
- **Not the 48 hours.** That figure belongs to a nameserver change ([[settings-domains-dns-cloudflare]]), not to a record added to a zone that is already active.

Each service adds its own waiting time on top (below).

### What particular services state (their rules, not CloudCart's)

| Service | Record it asks for | Its own notes | Its page |
|---|---|---|---|
| **Google Search Console** | TXT; Host/Name blank or `@`; the value "looks something like" `google-site-verification=…` | Keep the record to stay verified. "It can take a few minutes or even days" for the record to be visible to Google. | https://support.google.com/webmasters/answer/9008080 |
| **Meta** (Business domain verification) | TXT; `@` in the Host field "if it is required by your domain host"; the value from its DNS Verification tab | "Typically … only minutes", in some cases up to 72 hours. Leave the record in place: it "may be checked periodically". | https://developers.facebook.com/documentation/sharing/domain-verification/verifying-your-domain |
| **Anthropic** (a Claude organisation's domain) | TXT on exactly the domain entered there (the root, not `www`); the value begins `anthropic-domain-verification-` | Add it beside existing TXT records. The value is case-sensitive and must match in full. Wait 10 minutes; DNS changes "can take 24-48 hours". The value is not shown again once the domain is Pending, and re-adding the domain issues a new one. | https://support.claude.com/en/articles/13132885-set-up-single-sign-on-sso |

For any other service the pattern is the same: its set-up screen gives the record type, the name and the value, and those three are entered as in the example above. Its check window and what to do when it stays unverified are in its own instructions.

### What is carried over at a nameserver switch

Only the root's MX and TXT records are copied when a domain moves to CloudCart's nameservers; DKIM, DMARC and other sub-name records are re-created by hand ([[settings-domains-external-dns]]).

## Related

- [[settings-domains]] — hub.
- [[settings-domains-dns-records]] — the table, saving, failed saves.
- [[settings-domains-dns-record-values]] — host name, quotation marks, long values, TTL.
- [[settings-domains-dns-cloudflare]] — connecting the domain to CloudCart's DNS.
- [[settings-domains-external-dns]] — DNS kept at the merchant's provider.
- [[apps-google-search-console]] — verification by meta tag.
- [[email-channel-dns-records]] — the Email channel's records.

## Open questions

None.
