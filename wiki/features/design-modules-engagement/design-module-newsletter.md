---
type: feature
nav_path: "Design → Modules → Engagement → Newsletter (MailChimp)"
route_name: admin.storefront.widget
route_path: /admin/storefront/widgets/newsletter
aliases: ["Newsletter module", "MailChimp newsletter module", "Newsletter popup module", "Mailchimp signup popup", "Newsletter form module", "Модул бюлетин", "Mailchimp бюлетин"]
tags: [design, modules, engagement, newsletter, mailchimp]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

# Engagement module — newsletter (MailChimp pop-up)

> Part of [[design-modules-engagement]]. See the category page for the other engagement modules.

## Purpose

`newsletter` is the **Mailchimp-backed email-capture surface** on the storefront. The merchant configures a pop-up (and on most themes also an inline footer form using the same instance) that collects a shopper's email and pushes it to the Mailchimp list configured in [[apps-mailchimp]]. The module controls the pop-up's headline, body copy, automatic-open delay, and the initial subscriber status sent to Mailchimp (pending = double opt-in, subscribed = single opt-in).

The module is **gated by the Mailchimp app** — until the merchant has installed [[apps-mailchimp]] AND set a list ID, the panel shows *"Configure app first"* and the storefront pop-up is hidden.

## Where to find it

Sidebar → **Design** → **Modules** → **User** tab → card labelled *"Newsletter (MailChimp)"*.

Clicking the card opens the side panel with the six settings below. When Mailchimp is not installed, the panel renders an empty state with a link to the Mailchimp app installer ([[apps-mailchimp]]).

## What the merchant can do here

- Toggle the inline footer form (`form` — labelled *"Showing the form at the footer"*).
- Decide whether the pop-up opens by itself (`automatic` — *Automatically display* / *Автоматично показване*), after a **Delay** (*Изчакване*); otherwise it opens only from a menu link.
- Set the auto-open **delay** in seconds.
- Choose the initial subscriber **status** to send to Mailchimp — pending (double opt-in) or subscribed (single opt-in).
- Edit the pop-up **title** and **description** (TinyMCE rich text).
- Save / Reset / Cancel — standard module controls.

## Settings & fields

| Field | Type | Validation | Default | What it controls |
|-------|------|------------|---------|------------------|
| `enabled` | toggle | `bool` | `true` | Master on/off — when `false`, there is no pop-up and no footer form |
| `form` | toggle | `bool` | `false` | Whether themes show the inline footer form; the pop-up does not depend on it |
| `title` | text | `char:0,50` | empty | Pop-up headline (and inline form title) |
| `description` | TinyMCE rich text | `char:0,4096` | empty | Pop-up body copy — e.g., *"Subscribe to get 10% off your first order"* |
| `automatic` | toggle | `bool` | `false` | When ON, the pop-up opens by itself after the delay; when OFF, only a menu link opens it (see Business rules) |
| `delay` | number (seconds) | `int:0,300` | `0` | Delay before the pop-up opens (only when `automatic = true`) — max 5 minutes |
| `status` | select | `in:pending,subscribed` | `pending` | Initial subscriber status sent to Mailchimp: **pending** (double opt-in confirmation email) / **subscribed** (single opt-in — added immediately) |

This is a universal module type: every theme that supports newsletter capture ships a `newsletter` instance. Most themes use the SAME settings to drive BOTH a centred modal pop-up AND an inline footer subscribe form. The visual style of the pop-up (centred modal, slide-in, footer banner) is theme-controlled — this module configures content + timing, not visual position.

## Business rules

### Mailchimp app must be configured first

The module is operational only when BOTH of these are true:

1. The Mailchimp app is installed and not disabled, AND
2. A Mailchimp list ID is set (stored under `posts.mailchimp_newsletter_list`).

Without both, the panel shows *"Configure app first"* and the storefront does not render the pop-up. The merchant fixes this in [[apps-mailchimp]].

### `pending` vs `subscribed` status

- `status = pending` — Mailchimp sends a **double opt-in confirmation email**; the subscriber is added only after they click the confirmation link. GDPR-safe default.
- `status = subscribed` — the email is added to the Mailchimp list **immediately**, no confirmation email. Higher capture rate but only legal in jurisdictions that permit single opt-in.

### Single Mailchimp list per store

Every `newsletter` module instance on the merchant's storefront subscribes to the SAME Mailchimp list — the list ID is store-wide, configured once in [[apps-mailchimp]]. There is no per-module list override. Multi-list segmentation requires [[marketing-subscribers-subscribe-forms]] with the [[design-module-cc-form]] embed instead.

### How the pop-up opens

The pop-up is on every page while the module is on and Mailchimp is configured. It opens:

- **By itself**, when `automatic` is ON, `delay` seconds after the page loads. It then stays closed for that visitor for 7 days (a browser cookie), so it is not shown on every page.
- **From a menu link**, whatever `automatic` says: a menu item of type **Subscription for Newsletter** in [[design-navigation]] ([[design-navigation-item-types]]) opens it on click. This is the only built-in trigger; with `automatic` OFF and no such menu item, shoppers never see the pop-up.

The `form` setting is separate: it only shows or hides the inline subscribe form that themes print in the footer.

### Reset wipes everything

Reset restores: `enabled=true`, `form=false`, `title=''`, `description=''`, `automatic=false`, `delay=0`, `status=pending`.

### Submission endpoint

The pop-up form posts to the storefront's `site.newsletter.subscribe` route, which sends the email to Mailchimp in the current locale. Success message: *"You have been successfully subscribed to our newsletter"* (default — translatable per locale). If the email is sent with `status = subscribed`, the confirmation step is skipped.

### Consent and anti-spam

The consent checkboxes on the pop-up and the footer form come from the **Policies** box of the Mailchimp app's settings ([[apps-mailchimp-settings]]), shown when the GDPR app is installed ([[apps-gdpr-overview]]). The policies attached there are printed under the e-mail field; a policy attached as required must be ticked, or the subscription is refused. With the GDPR app off, no consent box is shown. reCAPTCHA is not applied to this form.

### Failed signups show a generic error

When the Mailchimp signup fails, the shopper sees a generic *"Unexpected error"* message in production — the underlying detail (list-mismatch, API-key issue) is not surfaced. A merchant debugging a failed newsletter signup needs developer help to see the real error.

### Uninstalling Mailchimp preserves settings

When the merchant uninstalls the Mailchimp app, the panel re-shows *"Configure app first"* and the pop-up stops rendering, but the saved module settings are preserved — re-installing Mailchimp restores access without re-entering them.

### Rich-text quirk

The pop-up strips line breaks from `description`, so rich-text content with multi-line HTML may render differently in the pop-up vs the inline footer.

## Related

- [[design-modules-engagement]] — hub.
- [[apps-mailchimp]] — install + configure Mailchimp; provides the list ID this module targets.
- [[apps-mailchimp-settings]] — Mailchimp app settings (list ID, API key).
- [[design-module-cc-form]] — sibling; the way to embed a custom multi-page form when this simple pop-up isn't enough.
- [[marketing-subscribers-subscribe-forms]] — alternative subscriber-capture pipeline (multi-list, multi-field, branching).
- [[multi-language]] — per-language `title` / `description` via the `multylang` app.

## Open questions

- ⏸️ **Multi-list segmentation.** Not supported by this module — every instance subscribes to the same list. Multi-list flows require [[marketing-subscribers-subscribe-forms]].
