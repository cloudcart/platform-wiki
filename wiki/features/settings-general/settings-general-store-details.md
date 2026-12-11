---
type: feature
nav_path: "Settings → Store settings → Store Details"
route_name: general.settings
route_path: /admin/settings/general
aliases: ["Store details", "Store name", "Store email", "Primary email", "Site email", "Footer copyright", "Powered by CloudCart", "Brand removal", "Email change confirmation"]
tags: [settings, general, store-details, email, branding, plan-gate]
plan_gates: ["brand_removal"]
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[settings-general]]. See the hub for related aspects (locale, language, maintenance, security key, product badges, operational toggles, industry multi-select).

# Store settings — Store Details box

## Purpose

The Store Details box holds the **store identity** that surfaces on outgoing transactional emails, invoices (name and email only), meta titles, and the storefront footer. Four fields: `site_email`, `site_name`, `copyright`, and the plan-gated `show_powered_by_info` switch. The single complex behaviour is the **email-change confirmation flow** — changing the email is a two-step double-handshake (one code to the old address, one to the new) that runs inline in the same box.

> The right-side info panel reads: *"Store details are used for general purposes like generating invoices, email signatures and other."*

## Where to find it

Sidebar → Settings → **Store settings** → first box (top of the page).

## Aspect pages

- [[settings-general-store-details-email-change]] — the two-code email-change confirmation: the inline warning panel, the step-by-step flow, the callers that skip it, queued delivery and the legacy-endpoint gap.

## What the merchant can do here

- Change the store's primary email address (with a two-code double-confirmation flow — see Business rules).
- Change the store name (used in transactional emails, meta titles, invoices).
- Edit the footer copyright text shown on the storefront footer.
- Toggle whether "Powered by CloudCart" shows in the footer (paid feature).

## Settings & fields

| Field / Control | What it does | Notes |
|-----------------|--------------|-------|
| **Email** (`site_email`) | The store's primary email: Reply-To of customer notifications and the recipient of admin notifications. | Required. One address only: a list such as `a@x.com, b@x.com` is refused with *"The site email must be a valid email address."* Changing it triggers the two-step confirmation flow below. |
| **Store name** (`site_name`) | The display name of the store. Appears in email signatures, invoices, meta titles. | Required. **Max 100 characters** on the modern endpoint (max 191 on the legacy endpoint). Submitting longer text returns "The site name may not be greater than 100 characters." |
| **Footer Copyright** (`copyright`) | Free-text copyright line shown in the storefront footer. | Defaults to `Copyright © <current year>`. Multi-line allowed. |
| **Show CloudCart information in the footer** (`show_powered_by_info`) | Switch. When ON, the storefront footer shows "Powered by CloudCart". When OFF, that line is hidden. | **Plan-gated** by the `brand_removal` feature. Turning it OFF prompts a paid-feature upgrade modal — see Business rules. |

## Modals and sub-flows

The **email-change warning panel** (Code 1 / Code 2 inputs with **Cancel**, **Resend emails**, **Confirm**) is documented on [[settings-general-store-details-email-change]].

### Plan-upgrade modal (Powered-by-CloudCart toggle)

A `PlanFeature` modal that opens when the merchant flips the **Show CloudCart information in the footer** switch from ON → OFF and the store does NOT have the `brand_removal` plan-feature. The feature record's `current` flag is read on page load — if `current=true` the toggle works normally; if `current=false` the modal opens and the switch reverts to ON until the merchant either pays for the upgrade (success callback re-runs with `current=true` and the toggle stays OFF) or cancels the modal (switch stays ON).

This is **NOT a confirm-discard modal**. It's a paid-feature upsell. The merchant either pays to disable Powered-by-CloudCart or keeps it visible.

## Business rules

### Email change needs two codes (merchant path)

A new email is held as pending until confirmed with one code sent to the old address and one to the new; CloudCart staff on a console login and master-token requests skip the codes. Full flow on [[settings-general-store-details-email-change]].

### "Show CloudCart information in the footer" is plan-gated

Turning the switch OFF prompts a `brand_removal` paid-feature upgrade modal. Without the feature, the switch reverts to ON. After a successful upgrade, the switch can stay OFF and the storefront footer hides "Powered by CloudCart". The switch covers that footer line (and the checkout footer's); the GDPR app's *"Exercise Your Rights!"* row has its own "Powered by CloudCart" text, which stays while the app is active ([[design-module-footer-settings]]).

### `site_email` is consumed by many downstream pages

The same `site_email` value feeds [[settings-admin-notifications]] (recipient of all admin emails), [[settings-invoicing]] (invoice defaults), [[settings-ssl]] (CSR contact email), and the sender of transactional emails to customers: their Reply-To address, and their From address when the [[apps-smtp|SMTP app]] sends them (otherwise they come From `noreply@cloudcart.com` with the store's name — [[notification-delivery-email-accounts]]). Changing it here propagates everywhere on next read. On the storefront the address appears only in the contact page's structured data for search engines, when the Contact information module shows its contact details ([[design-module-contact-information]]).

## Related

- [[settings-general]] — hub.
- [[settings-general-store-details-email-change]] — email-change confirmation flow.
- [[settings-admin-notifications]] — `site_email` is the single recipient address; the master toggle does NOT suppress email confirmation codes.
- [[settings-emails]] — outgoing mailbox / hosted-mail config (separate concept from `site_email` as sender).
- [[settings-invoicing]] — invoices print `site_name` and `site_email`; the footer copyright is not printed on invoices.
- [[settings-ssl]] — pre-fills CSR fields from `company_name`, `site_email`.
- [[plan-gates]] — concept page on plan-feature gates; `brand_removal` lives here.

## Open questions

None.
