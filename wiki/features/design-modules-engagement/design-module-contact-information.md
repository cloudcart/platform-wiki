---
type: feature
nav_path: "Design → Modules → Engagement → Contact information"
route_name: admin.storefront.widget
route_path: /admin/storefront/widgets/contactInformation
aliases: ["Contact information module", "contactInformation module", "Contacts page text", "Show contact form", "Показвай формата за контакти", "Показвай контакти", "Модул контактна информация"]
tags: [design, modules, engagement, contact, contact-info]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

# Engagement module — contactInformation

> Part of [[design-modules-engagement]]. See the category page for the other engagement modules.

## Purpose

`contactInformation` renders the **prose block** around the contact form on the storefront's `/contacts` page — typically the store's address, phone, email, opening hours, and any extra context the merchant wants visible. It is **the master switch** for whether the [[design-module-contact-form]] is visible at all (via `show_form`), and it carries a second rich-text "Custom information" block (`custom_information`) that the merchant can toggle on for FAQs, return-policy snippets, or social links.

Like `contactForm`, `contactInformation` is in the platform's hard-coded system-module list — every theme that ships a `/contacts` page uses this module.

## Where to find it

Sidebar → **Design** → **Modules** → **Contacts** tab → card labelled *"Contact information"*.

Clicking the card opens the side panel with the four settings below.

## What the merchant can do here

- Decide whether the [[design-module-contact-form]] is visible (`show_form` = yes / no).
- Toggle the secondary custom-information block (`show_custom_information` = yes / no).
- Edit the **main contact prose** (`page_text`) — the typical place for address + phone + email + opening hours.
- Edit the **secondary prose block** (`custom_information`) — useful as a second prose section.
- Save / Reset / Cancel — standard module controls; success message *"Widget successfully edited"*.

## Settings & fields

| Field | Type | Validation | Default | What it controls |
|-------|------|------------|---------|------------------|
| `show_form` | Select (yes / no) | `in:yes,no` | `yes` | **Show contact form** (*Показвай формата за контакти*) — whether the [[design-module-contact-form]] renders on the `/contacts` page |
| `show_custom_information` | Select (yes / no) | `in:yes,no` | `no` | **Show custom contact information** (*Показвай контакти*) — whether the custom block renders; also gates the contact details in the page's structured data (see Business rules) |
| `page_text` | TinyMCE rich text | `char:0,3000` | empty | **Contact information text** (*Контакти*) — main copy shown above the form |
| `custom_information` | TinyMCE rich text | `char:0,3000` | empty | **Custom contact information** (*Информация*) — second block, rendered only when `show_custom_information=yes` |

**Allowed HTML tags in both rich-text fields:** `<b><a><p><br><s><em><hr><strong><small><code><kbd><samp><var><del><ins><cite><q><span><div><blockquote><ul><ol><li><font><pre><h1>` through `<h6>` — note `<img>` is NOT in the allowlist for either field. The merchant uploads contact graphics via the theme directly, not embedded here.

## Theme dependencies

Universal — every theme that ships a `/contacts` page uses this module. Some themes (e.g., a theme that ships it) ADDITIONALLY pull `contactInformation → page_text` into a sidebar or footer block (verify in the theme's templates). The fallback shown when `custom_information` is empty uses the company address and phone (see below).

## Business rules

### `show_form` controls the form, not the slot

Setting `show_form = no` hides the [[design-module-contact-form]] on the `/contacts` page. The product-request window that a **Show as request** product opens (`/contacts/<product URL>`, [[product-status-actions-buy-button]]) does not read this switch: it shows the contact form in product-request mode whatever `show_form` is set to.

### `show_custom_information` also gates the contact microdata

The `/contacts` page carries schema.org `Store` markup for search engines. Its name is the company name from Settings → Invoicing (or the store name when that is empty), and its description is the `page_text` (else the custom block, else the page's SEO description). With `show_custom_information = yes` the markup also carries the **email** — the store e-mail `site_email` from Settings → Store settings → Store Details ([[settings-general-store-details]]), not an address typed in the prose — the **phone** (`site_phone`, the company phone below) and the company **address**. With `no`, those three are left out. Map pins add their coordinates either way.

### Falls back to the company details on Settings → Invoicing when empty

When `custom_information` is empty AND `show_custom_information = yes`, the block shows an **address** (country / city / postal code / street) and a **phone** line reading *company name, phone*. Both come from the company details on **Settings → Invoicing** ([[settings-invoicing-issuer-block]]), not from [[settings-general]]. The same phone is also written by the GDPR app's store-address step and the Aftercare app's data step; the last save wins.

### Phone / email links work inline

The TinyMCE allowlist includes `<a>`, so `tel:` and `mailto:` links work in both rich-text fields. A common pattern: `<a href="tel:+359888123456">+359 888 123 456</a>` — clicking on mobile dials the phone directly.

### Reset wipes everything

Clicking **Reset widget** restores the defaults: `show_form=yes`, `show_custom_information=no`, both rich-text blocks empty. There is no undo — the merchant has to re-paste any custom prose.

### Localization

`page_text` and `custom_information` are stored as single strings per instance. With the Multilang app each language is a sister store with its own module settings, edited in that sister's admin ([[multi-language-sister-site-model]]).

## How it works (verified against backend)

### Template path

The platform module template under the theme templates. Themes may override at the theme's own override.

### Cache

Save / Reset clear the store's page cache; guests may get a cached page for up to 20 minutes ([[storefront-arch-caching-invalidation]], [[design-modules-utility-storage]]).

### Sanitisation (commented out)


### Pulled into other slots

Some themes read `contactInformation → page_text` from the module facade and render it in a sidebar or footer slot in addition to the main `/contacts` page render. Switching themes can change where the SAME content appears.

## Related

- [[design-modules-engagement]] — hub.
- [[design-module-contact-form]] — sibling; `show_form` here controls its visibility.
- [[design-module-contact-google-map]] — sibling; the third block on the `/contacts` page.
- [[settings-invoicing-issuer-block]] — the company address and phone this module falls back to.
- [[design-themes]] — theme picks where `page_text` renders (some themes also drop it in sidebar / footer).
- [[multi-language]] — multi-language stores.

## Open questions

- ⏸️ **HTML sanitisation.** The `saveSettings` override that would sanitise HTML is commented out — submitted HTML is stored verbatim. (verify) whether the storefront applies any escape filter on render; the template uses `nofilter`.
- ⏸️ **`<img>` in `page_text`.** Allowlist excludes `<img>` — the TinyMCE editor strips images on paste. (verify) whether the merchant can work around this by editing in HTML source view.
