---
type: feature
nav_path: "Settings → Domains → Manage DNS"
route_name: domains.settings
route_path: /admin/settings/domains
aliases: ["DNS host name rules", "Host name with dots", "Subdomain TXT record", "Long TXT record", "TXT record quotation marks", "TXT value in quotes", "DKIM key too long", "MX priority", "DNS record TTL", "Proxy forced", "Root record @", "_domainkey host", "_dmarc host", "Дълъг TXT запис", "Кавички в TXT запис"]
tags: [settings, domains, dns, dns-records, txt, mx, cname, ttl, proxy]
plan_gates: []
created: 2026-11-18
updated: 2026-12-11
source_count: 1
---

> Part of [[settings-domains]]; the entry rules for the rows of [[settings-domains-dns-records]].

# Domains — Manage DNS: what the Host name, Answer, Priority and Proxy accept

## Purpose

What to type in each field of a record in the **Manage DNS** table so that it is stored as intended: short and full host names, names with several labels, the root, quotation marks and long values of a TXT record, the MX priority, the Proxy value the platform forces on save, and the TTL. The table, its buttons and its messages are on [[settings-domains-dns-records]].

## Where to find it

Settings → Domains (`/admin/settings/domains`) → the domain's card → **DNS Records** (**DNS Записи**) → **Manage DNS** (**Управление на DNS**) → **+ Add DNS Record** (**Добавяне на DNS запис**), or **Edit** (**Редактиране**) on a row.

## What the merchant can do here

- Enter a record's name in the short or the full form.
- Paste a TXT value of any usual length, a long DKIM key included.
- Choose whether an A record or a CNAME to an outside host goes through the proxy.

## Settings & fields

| Field | What to enter |
|---|---|
| **Type** (**Тип**) | A, CNAME, MX or TXT. |
| **Host name** (**Име на хоста**) | `@` for the root; otherwise the short name (`mail`) or the full name (`mail.example.com`). |
| **Answer** (**Отговор**) | A: an IPv4 address. CNAME: the target host name. MX: the mail server's full host name; CloudCart passes the Answer on as typed and does not complete a short one. TXT: the text, without surrounding quotation marks. |
| **Priority** (**Приоритет**) | MX only: a number from 1 up. |
| **Proxy** (**Прокси**) | Yes (**Да**) for a record that serves the website, No (**Не**) for everything else. |

## Business rules

### Host name

- The name goes to the DNS service exactly as typed: nothing is trimmed, completed or checked beyond "not empty".
- Either form works: the full name (`mail.example.com`) or the part before the domain (`mail`); `@` is the root. CloudCart writes its own records in the short form (`@`, `www`), and the Email channel's instructions give dotted short names (`api._domainkey`, `_dmarc`).
- For a name with several labels (`selector._domainkey`, `_verify.shop`), the full name (`selector._domainkey.example.com`) is the form Cloudflare's own reference documents ("complete DNS record name, including the zone name": https://developers.cloudflare.com/api/resources/dns/subresources/records/methods/create/).
- After **Save** (**Запази**), read the name in the row: the table shows the name in full as it was stored. It must be exactly the name the outside service asked for, with the domain at the end once.
- A store domain that was added as a subdomain (`shop.example.com`) can sit in the zone of its registered domain (`example.com`): CloudCart asks for the parent's zone when the DNS service does not accept the subdomain as a zone of its own, and the whole registered domain's DNS then runs on CloudCart ([[settings-domains-dns-cloudflare]]). Short names are then relative to `example.com`, which is one more reason to check the saved name.

### Answer of a TXT record

The value is sent as typed. What happens to quotation marks and long values is the DNS service's rule (Cloudflare, https://developers.cloudflare.com/dns/manage-dns-records/reference/dns-record-types/ and https://developers.cloudflare.com/dns/faq/):

- Paste the value **without surrounding quotation marks**: Cloudflare adds the double quotes itself, and the saved row can show the value inside quotes. They are how a TXT value is written, not part of it.
- Inconsistent quotation marks can be refused (in the table: *"Server error"*).
- A value longer than 255 characters is accepted and split into 255-character strings automatically; the service reading it joins them again. A long DKIM key is pasted as one piece, and a double quote in the middle of a stored long value is that split.
- One record can hold up to 4,096 bytes; records of the same name and type together up to 8,192 characters.

### Answer of a CNAME record

A CNAME whose Answer is just `cloudcart.net` is refused: the message names the store's own `*.cloudcart.net` address to use instead. A CNAME to that address is the record that points a name at the store. A CNAME to another provider's host sends that name to that provider: with Proxy Yes the requests pass through Cloudflare's proxy on their way there, with No the name resolves straight to the provider. CloudCart's storefront answers only names attached to a store ([[settings-domains-deletion]]).

### Priority of an MX record

Enter the number the mail service gives (the lower number is tried first). The platform does not check the field: an empty one is not refused but saved as a priority of its own (0, or 10 when the field is not sent at all), so type the value. The field shows on a new row and on rows that already have a priority.

### Proxy: what is forced on save

- **TXT and MX:** always saved as No, whatever the row shows.
- **CNAME pointing to a `cloudcart.net` address:** always saved as Yes, which the storefront needs.
- **A, and CNAME to anywhere else:** the merchant's choice. Picking a Type other than MX presets Yes, so a record for mail or another non-web service (a mail server's A record, a sender's tracking or DKIM CNAME) must be set to No by hand.

So a TXT or MX saved with Yes comes back No, and a CNAME to the store saved with No comes back Yes. What the proxy does: [[settings-domains-dns-cloudflare]].

### TTL

The modal has no TTL field and CloudCart does not choose a TTL: every record it saves gets Cloudflare's automatic TTL. Cloudflare's documentation gives its automatic TTL as 300 seconds, the fixed value for every proxied record (https://developers.cloudflare.com/dns/manage-dns-records/reference/ttl/). What that means for how soon a record is seen: [[settings-domains-dns-outside-services]].

## Related

- [[settings-domains]] — hub.
- [[settings-domains-dns-records]] — the table, saving, failed saves, record types.
- [[settings-domains-dns-outside-services]] — verification and mail records of outside services; timing.
- [[settings-domains-dns-cloudflare]] — connecting the domain and the proxy.
- [[email-channel-dns-records]] — the Email channel's own records.

## Open questions

- Whether an unproxied record (TXT, MX) saved here always carries Cloudflare's automatic 300 seconds: a new record is sent with no TTL and an edit with a TTL of zero, and Cloudflare's reference states neither case (it documents 1 for automatic, or 60 to 86,400 seconds).
- Whether Cloudflare completes a short name of several labels with the domain is not stated in its reference; the saved row shows the result.
