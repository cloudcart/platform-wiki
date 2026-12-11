---
type: feature
nav_path: "Settings → Store settings → Language settings"
route_name: general.settings
route_path: /admin/settings/general
aliases: ["Storefront language", "Admin panel language", "Customer name display", "Language change", "the search engine reindex confirmation", "Език на магазина", "Език на админ панела"]
tags: [settings, general, language, multi-language, search, the search engine, customer-name]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[settings-general]]. See the hub for related aspects (store details, locale, maintenance, security key, product badges, operational toggles, industry multi-select).

# Store settings — Language settings

## Purpose

The Language settings box exposes three fields with **very different cost profiles** on save:

- **Storefront language** (`language`) — the heaviest change on the entire screen. Switching it triggers a synchronous translation rebuild, a JS-data regeneration, AND an asynchronous search-engine re-index that recreates ALL listing-engine indexes. Stores on the search engine see a confirmation modal warning about temporary maintenance during reindex.
- **Admin Panel language** (`language_cp`) — applies immediately with no rebuild; the admin UI just swaps the label translations.
- **Customer name display** (`customer_name_display`) — a template string controlling first/last name ordering across all customer-facing renders. Applies retroactively to all existing customers.

> The right-side info panel reads: *"Storefront Language — This is the language that your customers will see on your eshop. Admin Panel Language — Choose the language of your admin panel."*

## Where to find it

Sidebar → Settings → **Store settings** → Language settings box.

## What the merchant can do here

- Set the storefront language shown to customers on the public site.
- Set the admin panel language independently (the merchant's interface language, different from the customer's).
- Choose how customer names are displayed in the admin: `{first_name} {last_name}` or `{last_name} {first_name}`.

## Settings & fields

| Field / Control | What it does | Notes |
|-----------------|--------------|-------|
| **Storefront Language** (`language`) | Language shown to customers on the public site. | Required. Searchable. Triggers heavy server-side rebuild on change — see Business rules. |
| **Admin Panel Language** (`language_cp`) | Language of the admin panel itself, for every staff member of the store. Applies immediately on save. | Required. Searchable. Same 20 options as Storefront Language. |
| **Customer name display format** (`customer_name_display`) | How customer names are shown in the admin: `{first_name} {last_name}` or `{last_name} {first_name}`. | Two options only. Defaults to `{first_name} {last_name}` on a fresh store. |

## Modals and sub-flows

### Confirm storefront language change modal (the search engine only)

A confirmation popup that intercepts the Save action ONLY when:

- The merchant has changed the `language` field, AND
- The store's listing engine is `the search engine` (the platform's modern search backend).

The modal cannot be closed with Escape and is centred on the page.

| Element | Content |
|---------|---------|
| **Title** | *"Confirm storefront language change"* |
| **Warning body** | *"Warning: Proceeding with this action will temporarily place your website into maintenance mode while a new CloudCart search engine index is being generated."* (rendered as a warning block) |
| **Confirm action** | Marks the language change as acknowledged, closes the popup, then re-runs the save handler — this time the save proceeds past the language-change interception. |
| **Implicit cancel** | Closing the popup (via the X / backdrop click if allowed) reverts the language change in the form to the server value. |

Stores on any OTHER listing engine save the language change with no modal, but the same reindex still runs.

The modal's wording is outdated: that re-index **no longer places the store in maintenance mode** ([[apps-listing-engine-reindex]]).

## Business rules

### Changing the Storefront language triggers heavy server-side work (exact order)

When `language` changes on save, the following runs in this order, in the same request:

1. The store's active locale is switched to the new language.
2. A synchronous translation rebuild appends the new language's translations to the store's stored translations.
3. The forced admin-language session flag is cleared.
4. Required-setting defaults are re-synced for the new language.
5. A storefront-language-change event fires. The search subsystem catches it and kicks off the indexer, which **recreates ALL search engine indexes** for the store (works for whatever listing engine is active — the search engine, the search index, etc.).
6. A synchronous rebuild regenerates the storefront's pre-built data files with new translations + currency.

**Merchant-visible effect:** the save can take several seconds (sometimes longer). The storefront may briefly show stale translations until JS data files refresh on next request. For the search engine stores, the confirmation modal documented above warns the merchant before the save runs. For other engines the modal does NOT appear but the reindex still runs.

The storefront-language-change event also broadcasts on a **private WebSocket channel** called `settings` — any live admin UI listening on that channel gets notified. It does NOT propagate to merchant-subscribed webhooks (those are a separate system entirely — see [[settings-hooks]]).

### Admin Panel Language is store-wide and applies at once

The field is one value for the whole store; no staff account keeps its own admin language. After the save the labels switch to the new language without a page reload. The language picker on the admin translations screen switches the admin language for the current browser session only.

Both language fields offer the same 20 languages: English, Български, Deutsch, Ελληνικά, Русский, Français, Română, Türkçe, Italiano, Македонски, Shqip, Español, Polski, Suomi, Magyar, Bosanski, Hrvatski, Српски, Čeština, Nederlands.

### `customer_name_display` is a template used everywhere a customer name appears

The setting value is a template string with `{first_name}` and `{last_name}` tokens. The system applies it whenever a full name is assembled across multiple record types — so it controls how customer/order/subscriber names are rendered in:

- The admin's customer list and order list.
- Order details and the customer detail page.
- Outgoing transactional emails to customers (anywhere the template uses the customer's or order's full-name field).
- Shipping address rendering (via the shipping-address formatter).
- Subscriber lists in marketing.
- Invoices (which use the same name formatting).

Changing this value applies retroactively to all existing customers — there is no data migration; the formatting is computed on read.

### Hidden `customer_name_template` override for shipping waybills

There is a related hidden override setting `customer_name_template` (note: NOT `customer_name_display`) — when populated via API / back-channel, it overrides the display template specifically for the **shipping address full-name** sent to couriers. It has no field in the admin; when it is empty the shipping-address name follows `customer_name_display`.

## Related

- [[settings-general]] — hub.
- [[multi-language]] — concept page on how language is applied across the storefront and admin.
- [[settings-translations]] — where translations live after a language change.
- [[storefront-architecture]] — the search index / the search engine listing-engine read side that gets re-indexed on language change.
- [[settings-hooks]] — webhook system (NOT notified by the storefront-language-change event — that event is admin-internal only).
- [[settings-general-locale]] — sibling field group that also triggers JS regenerate (currency) but no search re-index.

## Open questions

None.
