---
type: feature
nav_path: "Settings → Emails → Auto-DNS + Instructions modal"
route_name: emails.settings
route_path: /admin/settings/emails
aliases: ["Mailbox MX priority", "Mailbox DKIM", "Mailbox SPF", "Mailbox DMARC", "Mailbox MX record", "Email DNS records", "Mailbox IMAP", "Mailbox SMTP", "Setup instructions", "Mailbox Instructions modal"]
tags: [settings, emails, dns, dkim, spf, dmarc, mx, imap, smtp, discontinued]
plan_gates: []
status: DISCONTINUED
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[settings-emails]] (DISCONTINUED). See the hub for related aspects (create, management, billing, vs-other-mail, discontinued context).

# Emails — Auto-DNS + Instructions modal

## Purpose

When a mailbox on a **domain bought through CloudCart** is activated (its first payment), the platform writes four DNS records into that domain's zone on CloudCart's DNS: MX, SPF, DMARC and DKIM. For any other domain nothing is written; the per-row **Instructions** modal lists the records for the merchant to add at the domain's own DNS provider. The same modal gives the Webmail login and the IMAP / SMTP settings for mail apps.

## Where to find it

- **Auto-DNS write**: runs by itself when a mailbox is first activated, on CloudCart-purchased domains only. The records then show in [[settings-domains]] → **Manage DNS**.
- **Instructions modal**: Settings → Emails → the mailbox row → **Instructions**. It has a **Print the instructions** link.

## What the merchant can do here

- Read the records to add when the domain was not bought through CloudCart, and add them at the domain's DNS provider.
- Read the Webmail login and the server settings for Outlook, Thunderbird, Mail, a phone or a tablet.
- Print the instructions.

## Settings & fields

### Instructions modal contents

**Add DNS Records** (only for a domain not bought through CloudCart; the text says the domain was not purchased from CloudCart and asks the merchant to add the entries where the domain was bought):

| Type | Host | Server / value | Priority |
|---|---|---|---|
| MX | `<domain>` | `mail.cloudcart.com` | 0 |
| TXT | `_dmarc.<domain>` | DMARC policy `v=DMARC1; p=none; pct=100; rua=mailto:dmarc-reports@...` | — |
| TXT | `<domain>` | `v=spf1 mx ~all` | — |
| TXT | `<selector>._domainkey.<domain>` | `v=DKIM1;k=rsa;p=<the domain's DKIM public key>` | — |

**Information about your profile** (every mailbox):

| Item | Value |
|---|---|
| Webmail URL | `mail.cloudcart.com` (link to `https://mail.cloudcart.com/accounts/login/`) |
| Username | the mailbox address |
| Password | shown masked (`********`) |
| SMTP server address / port / connection security | `mail.cloudcart.com` / `587` / STARTTLS |
| IMAP server address / port / connection security | `mail.cloudcart.com` / `143` / STARTTLS |

The modal lists no POP3 settings.

### Auto-written DNS records (CloudCart-purchased domains, at a mailbox's first activation)

| Record type | Name | Value | Purpose |
|---|---|---|---|
| **MX** | `<domain>` | `mail.cloudcart.com`, priority 10 | Where other mail servers deliver mail for `@thisdomain`. |
| **TXT (SPF)** | `<domain>` | `v=spf1 mx ~all` | Mail sent from the MX host passes SPF; other origins soft-fail. |
| **TXT (DMARC)** | `_dmarc.<domain>` | `v=DMARC1; p=none; pct=100; rua=mailto:dmarc-reports@<domain>` | DMARC reporting, no rejection policy. |
| **TXT (DKIM)** | `<domain>._domainkey` | `v=DKIM1;k=rsa;p=<public key>` | Lets receivers verify the signature of outgoing mail. |

## Business rules

### Only domains bought through CloudCart get the records written

The write targets the zone of a domain registered through CloudCart (the **Registered through CloudCart** domains in [[settings-domains]]). A domain the merchant brought from another registrar gets no records, whether its DNS is at its registrar or on CloudCart's nameservers; its Instructions modal shows the **Add DNS Records** table instead, and the merchant adds them by hand — in [[settings-domains]] → **Manage DNS** when the domain uses CloudCart's nameservers ([[settings-domains-dns-record-values]]), otherwise at the DNS provider.

### When the write runs

The records are written when a mailbox is activated for the first time after payment. Later quota changes and renewals do not write them again. A failed DNS write does not stop the activation.

### DKIM key is per domain

Each mailbox domain has its own DKIM key, so a key on one domain does not affect any other store or domain. The Instructions modal reads the key from the mail platform each time it opens, so it always shows the current key.

### Records stay after the last mailbox is deleted

Deleting the last mailbox on a domain leaves MX / SPF / DMARC / DKIM in the zone; they are removed by hand in [[settings-domains]] → **Manage DNS** ([[settings-emails-management]]).

## Related

- [[settings-emails]] — hub.
- [[settings-emails-create]] — the create flow; payment then activates the mailbox (and runs the auto-DNS write).
- [[settings-emails-management]] — Instructions modal action + delete-does-not-cleanup-DNS rule.
- [[settings-domains]] — companion screen; DNS records appear in its per-row Manage DNS modal.
- [[settings-domains-dns-cloudflare]] — the DNS zone where CloudCart-purchased domains keep these records.
- [[settings-domains-dns-record-values]] — entering an MX or TXT record by hand.

## Open questions

None.
