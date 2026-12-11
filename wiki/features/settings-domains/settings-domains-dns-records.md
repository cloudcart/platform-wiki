---
type: feature
nav_path: "Settings → Domains → Manage DNS"
route_name: domains.settings
route_path: /admin/settings/domains
aliases: ["Manage DNS", "Управление на DNS", "Manage DNS Records", "Управление на DNS записи", "Add DNS Record", "Добавяне на DNS запис", "DNS Записи", "Host name", "Име на хоста", "Answer", "Отговор", "Add TXT record", "Add MX record", "Add CNAME record", "Add A record", "DNS record types", "Save DNS record", "DNS record Server error", "TTL", "TXT запис", "DNS запис"]
tags: [settings, domains, dns, dns-records, txt, mx, cname, labels-bg]
plan_gates: []
created: 2026-11-18
updated: 2026-11-18
source_count: 1
---

> Part of [[settings-domains]]; the records table of the Manage DNS modal described on [[settings-domains-dns-cloudflare]].

# Domains — Manage DNS: adding, editing and deleting records

## Purpose

The records table of the **Manage DNS** modal: its labels in English and Bulgarian, the four record types it offers, how a record is saved, what each field accepts, what a failed save shows, and when the table is not available. What to enter for an outside service's verification record, and how soon it is public: [[settings-domains-dns-outside-services]].

## Where to find it

Settings → Domains (`/admin/settings/domains`; the page title in Bulgarian is **Домейни, SSL & DNS**) → the domain's card → the **DNS Records** (**DNS Записи**) column → **Manage DNS** (**Управление на DNS**).

The table shows only when that column's badge reads **Active** (**Активен**). While it reads **Pending** (**В очакване**) the modal shows the nameserver steps instead ([[settings-domains-dns-cloudflare]]).

## What the merchant can do here

- **Add a record:** **+ Add DNS Record** puts an empty row at the top of the table, already open for editing.
- **Edit a record:** **Edit** opens that row's fields, Type included.
- **Delete a record:** **Delete**, then **Yes** on *"Delete record?"*.
- **Save:** each row has its own **Save** button. Nothing is saved on typing, and the modal has no overall save. **Cancel** drops a new row or restores an edited one; closing the modal with a row still open discards what was typed.

## What the merchant cannot do here

- **Add a record of another type.** The Type list offers only A, CNAME, MX and TXT (no AAAA, SRV, CAA, NS). A domain that needs one keeps its DNS at its own provider and reaches the store through **Manage with CNAME** ([[settings-domains-external-dns]]).
- **Set a TTL.** There is no TTL field (see Business rules).
- **Edit the DNS of the store's `*.cloudcart.net` address.** That address has no DNS link on its card, so no TXT or other record can be added to it; an outside service that asks for a DNS record needs a custom domain.

## Settings & fields

| Control | Bulgarian label | What it is |
|---|---|---|
| Modal title *"Manage domain DNS Records for {domain} - Status: …"* | *"Управление на DNS записите на домейна за {domain} - Статус: …"* | The status is **Active** (**Активен**) or **Pending** (**В очакване**). **Close** (**Затвори**) is at the top right. |
| **Manage DNS Records**, *"Create, edit or delete DNS records"* | **Управление на DNS записи**, *"Създаване, редактиране или изтриване на DNS записи"* | Heading above the table. |
| **+ Add DNS Record** | **Добавяне на DNS запис** | Adds the new row. |
| **Type** | **Тип** | A, CNAME, MX or TXT. Required. |
| **Host name** | **Име на хоста** | The record's name. Required. |
| **Answer** | **Отговор** | The record's value: an IPv4 address (A), a host name (CNAME, MX), text (TXT). Required. |
| **Proxy** | **Прокси** | Yes / No (**Да** / **Не**). Blank on a saved row that cannot be proxied (TXT, MX). |
| **Priority** | **Приоритет** | MX only. |
| **Actions** | **Действия** | **Edit** (**Редактиране**), **Delete** (**Изтрий**); on an open row **Cancel** (**Отказ**), **Save** (**Запази**). |
| *"Delete record?"* | *"Изтриване на запис?"* | Confirmed with **Yes** (**Да**). |

## Business rules

### Saving

**Save** sends that one row to the DNS service at once; there is no queue. On success a green *"Saved successfully"* (*"Успешно запазване"*) shows and the row closes, now showing the record as stored (the Host name in full). A new row never replaces an existing record: several records may share one name (for example several TXT records on the root).

After a delete, *"Successfully deleted"* (*"Успешно изтрито"*) shows and the record is gone from the zone; the row leaves the list when the modal is next opened.

### When a save fails

- **An empty field:** the message shows under the field and nothing is sent: *"Type is required"* (*"Необходимо е да се посочи тип"*), *"Host is required"* (*"Изисква се хост"*), *"Answer is required"* (*"Изисква се отговор"*).
- **A CNAME whose Answer is just `cloudcart.net`:** refused with *"cloudcart.net is not allowed as CNAME value, use {the store's own cloudcart.net address} instead!"*.
- **The DNS service refuses the record:** a red *"Server error"* shows, without the reason, and the row stays open with what was typed. Check the type, the name and the value against the rules below before saving again.

### What each field accepts

The rules for the Host name (short or full, names with several labels), the Answer (quotation marks and long TXT values), the MX Priority, the Proxy value forced on save and the TTL are on [[settings-domains-dns-record-values]].

### The storefront's own records

The zone starts with a CNAME on the root to the store's `*.cloudcart.net` address and a CNAME on `www` to the root. Nothing stops them from being edited or deleted: without them the domain no longer opens the store. To restore them, add those two CNAME records again.

### Limits and access

- The table lists up to 200 records of the zone, of any type.
- The modal needs the **Domains** permission of the Settings area ([[settings-staff]]); it is not limited to the store owner.

## Related

- [[settings-domains]] — hub.
- [[settings-domains-dns-cloudflare]] — connecting the domain, the nameserver steps, the two modes.
- [[settings-domains-dns-outside-services]] — verification and mail records of outside services, and how soon a record is public.
- [[settings-domains-external-dns]] — Manage with CNAME, where the DNS stays at the merchant's provider.
- [[email-channel-dns-records]] — the Email channel's own records.

## Open questions

- The Bulgarian labels above are those of the admin's translation table as of 26.02.2026. *"Server error"* and the CNAME message have no Bulgarian text there.
