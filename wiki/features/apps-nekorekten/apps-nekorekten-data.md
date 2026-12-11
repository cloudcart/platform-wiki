---
type: feature
nav_path: "Apps → Nekorekten"
route_name: apps.nekorekten.overview
route_path: /admin/apps/nekorekten
aliases: ["Nekorekten data", "what Nekorekten sends", "Nekorekten privacy", "Nekorekten GDPR", "Nekorekten retention", "данни към nekorekten.com"]
tags: [apps, nekorekten, privacy, gdpr, data]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 2
---

> Part of [[apps-nekorekten]]. See the hub for the other aspects (settings, checkout, order check, lists).

# Nekorekten — data sent and kept

## Purpose

What the Nekorekten app sends to nekorekten.com, in what form, and what it keeps in the store — on each order and in its own tables — together with how long each piece stays and what uninstall or a customer's erasure does to it.

## Where to find it

Sidebar → **Apps → Nekorekten** (`/admin/apps/nekorekten`). The kept data shows on the **Blocked customers**, **Whitelist** and **Activity** tabs and on the Nekorekten card of a cash-on-delivery order ([[apps-nekorekten-order-check]]).

## What the merchant can do here

- Know which buyer contacts leave the store, and when.
- Remove a buyer's entries from the lists by hand ([[apps-nekorekten-blocklist]], [[apps-nekorekten-whitelist]]).

## Settings & fields

No fields of its own; the API key and the reporting switch are on [[apps-nekorekten-settings]].

## Business rules

### What is sent to nekorekten.com

- **Lookups** send the buyer's **phone and e-mail together in one request**, with the merchant's API key. They are sent as plain values: the phone in international form (`+359…`), read by the store's country, and the e-mail in lower case; a phone or e-mail that is not valid is left out. Which phone and which e-mail are used is on [[apps-nekorekten-order-check]]. A lookup can happen at the payment step, before the shopper has placed the order ([[apps-nekorekten-checkout]]).
- **Reports** send **one** contact (the blocked entry's phone or e-mail), the report text (the entry's note, or the app's default text when the note is empty) and the store's web address. Nothing else about the buyer is sent.
- Removing an entry, unblocking a buyer from an order or editing the whitelist sends nothing; these lists live only in the store.

### What is kept on each order

When an order is checked, the app writes on the order: the verdict, the number of reports, the time of the check, and up to **20** of the reports (text up to 500 characters, date, city, author's name). The order card shows this stored copy; it is not fetched again when the order is opened. **Check again** replaces it with a fresh lookup.

### What is kept in the app's own tables

The app creates four tables of its own in the store's database at install:

| Data | Kept |
|---|---|
| Blocked list (with the note and the date each entry was reported) | Until the entry is removed |
| Whitelist | Until the entry is removed |
| Remembered lookups | Reused for **7 days**; a lookup after that asks nekorekten.com again |
| Daily activity figures | Since install |

The API key and the settings are app settings.

### Uninstall

Uninstall deletes the API key and settings and drops all four tables; a reinstall starts empty. The verdicts and reports already written on orders stay on those orders.

### A customer's deletion or erasure

Deleting or anonymising a customer, or processing a GDPR erasure request ([[apps-gdpr-requests]]), does not touch the app's tables: the buyer's phone or e-mail stays on the blocked list or whitelist until the merchant removes it there, and a remembered lookup until it expires. A report already sent stays on nekorekten.com.

## Related

- [[apps-nekorekten]] — hub.
- [[apps-nekorekten-order-check]] — which phone and e-mail an order is looked up with.
- [[apps-nekorekten-blocklist]] — the blocked list and reporting.
- [[apps-gdpr-requests]] — the store's GDPR requests.

## Open questions

(none)
