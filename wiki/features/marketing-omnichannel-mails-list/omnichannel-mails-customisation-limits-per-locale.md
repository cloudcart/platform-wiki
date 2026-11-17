---
type: feature
nav_path: "Marketing → Channels → Email notifications → Customisation limits"
route_name: marketing-mails-list
route_path: /admin/marketing/omnichannel/mails/list
aliases: ["Per-locale customer mail templates", "Customer email language", "Which language customer emails are sent in", "Hungarian email templates", "Customer emails in Hungarian", "Имейли на унгарски", "Език на имейлите към клиенти"]
tags: [marketing, omnichannel, email, notifications, locale, translations]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 4
---

> Part of [[omnichannel-mails-customisation-limits]], in the [[marketing-omnichannel-mails-list]] cluster. The parent page covers what can and cannot be edited, the body format and re-firing; this page covers which language version a customer email uses.

# Email notifications — per-locale templates

## Purpose

Which language version of a customer email the store edits and sends, which languages CloudCart's own text exists in for the 22 customer emails, how a new store gets those texts, and the Hungarian rollout. Use it for *"why did my customer get the email in English?"* or *"can I have the emails in Hungarian?"*.

## Where to find it

The language versions are edited in the **template editor modal** (see [[omnichannel-mails-editor-modal]]) opened from the **Email notifications** list at `/admin/marketing/omnichannel/mails/list`. The store's language is the storefront language set in [[settings-general]].

## What the merchant can do here

- Edit the store-language version of each template (the only version the list, the editor and the sends use).
- Check which of CloudCart's texts exist for the store's language (table below), and expect the English text where none does.
- Not choose the language per shopper or per admin user — the language sent is always the store's language, falling back to English.

## Settings & fields

### Per-locale templates

Each template keeps one version per language. The list, the editor and every send use the version in the **store's language** (the storefront language in [[settings-general]]), **falling back to English** when it has none. The shopper's language and the admin panel's language play no part; changing the admin language does not open another version. See [[omnichannel-mails-order-confirmation]].

CloudCart's own text for the 22 customer emails exists in these languages:

| Language | Customer emails with CloudCart's text |
|---|---|
| Bulgarian, English, Hungarian | All 22 |
| German | 19: all but the three wallet emails |
| Romanian | 18: also not the customer two-factor code email |
| Greek | 17: also not the newsletter subscription confirmation |

## Business rules

### New stores

A new store is a copy of CloudCart's starting store for its language, which CloudCart fills with every language version of these texts. A new store therefore sends CloudCart's text in its own language where the table has one, and the English one otherwise.

### Hungarian rollout

**Hungarian stores** get the Hungarian version (shipped 13.11.2026) through a one-off rollout CloudCart runs: it is added to the starting store new Hungarian stores are copied from, and next to what each existing Hungarian store has. A template the merchant had already edited is left out, so it keeps sending the edited version and the edits are not hidden; a Hungarian version already there is never overwritten. Before, a Hungarian store with no Hungarian version sent the English one.

## Related

- [[omnichannel-mails-customisation-limits]] — parent page: editable vs not editable, body format, re-firing.
- [[marketing-omnichannel-mails-list]] — cluster hub.
- [[omnichannel-mails-editor-modal]] — opens the store-language version.
- [[omnichannel-mails-order-confirmation]] — the order confirmation is built in the store's language.
- [[settings-general]] — the storefront language that picks the version.

## Open questions

- 📡 **Which stores already have the latest texts.** Whether CloudCart has run the Hungarian rollout (on existing Hungarian stores and on the starting store for new ones), and whether the starting stores already hold the texts added since October 2026 (the three wallet emails, the Hungarian set). Both are steps CloudCart runs by hand: the code ships the texts but keeps no record of the runs, so only a store's own email list shows it.
