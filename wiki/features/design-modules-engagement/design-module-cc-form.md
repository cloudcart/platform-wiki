---
type: feature
nav_path: "Design → Modules → Engagement → Form (cc_form)"
route_name: admin.storefront.widget
route_path: /admin/storefront/widgets/{cc_form_instance}
aliases: ["Вградена форма за абониране", "Embedded subscription form", "CloudCart form module", "cc_form module", "Embedded form module", "Embedded subscribe form module", "Модул форма", "Embedded form"]
tags: [design, modules, engagement, form, cc_form, subscribe-form, page-builder]
plan_gates: ["storefront_builder"]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

# Engagement module — cc_form (Embedded subscribe form)

> Part of [[design-modules-engagement]]. See the category page for the other engagement modules.

## Purpose

`cc_form` is the **page-builder block** that embeds a **pre-built subscribe form** ([[marketing-subscribers-subscribe-forms]]) at a specific position on a Dynamic page. The merchant builds the form once in the visual subscribe-form editor — multi-page wizards, custom fields, GDPR gates, theme-styled layout — and slots it into a landing page by picking it from this module's `form_id` dropdown.

`cc_form` is the **right tool** when the merchant needs a multi-field or multi-page lead capture form (e.g., "Book a consultation", "Request a quote", "Join our wholesale program") that does NOT fit the simple newsletter pop-up ([[design-module-newsletter]]) or the fixed-field contacts form ([[design-module-contact-form]]).

## Where to find it

This is a **page-builder block** named **Embedded subscription form** (*Вградена форма за абониране*). It is added with **+ Add new widget** (*+ Добави нов модул*) in a column of a **Dynamic** page in [[marketing-landing-pages]] ([[landing-pages-builder-rows]]). It does NOT appear on the **Design → Modules** tab list directly; it is only added by drag-and-drop into the canvas of a Dynamic page.

After drop, clicking the inserted block opens its settings side panel with the single `form_id` setting below.

## What the merchant can do here

- Pick which pre-built subscribe form to embed via the `form_id` dropdown — labelled *"Select form"*.
- Enable / disable the block instance.
- Save / Reset / Cancel — Reset clears the form_id (and the block renders nothing on the storefront).

## Settings & fields

| Field | Type | Validation | Default | What it controls |
|-------|------|------------|---------|------------------|
| `enabled` | toggle | `bool` | `true` | Master on/off — when off, the block renders nothing |
| `form_id` | select (autocomplete) | `required` | empty | Which pre-built subscribe form to embed — dropdown populated from the merchant's existing forms in [[marketing-subscribers-subscribe-forms]]. Label: *"Select form"* |

The dropdown is populated from a server-side query that returns all the merchant's **active**, **non-draft**, **embedded-enabled** subscribe forms — drafts and forms with `embedded = false` are filtered out.

## Theme dependencies

Page-builder block — works across themes that support the page-builder system. The block emits an async script tag pointing at the storefront's `subscribers.subscriptions.form.embed` route for the chosen form — this loads the form's CSS + JS dynamically and renders into the block's container. The rendered form picks up the THEME's styling automatically.

## Business rules

### Form must already exist

The `form_id` dropdown only lists forms that already exist in [[marketing-subscribers-subscribe-forms]]. The merchant must:

1. Build the form in the subscribe-forms editor first.
2. Mark it as **Active** (the list-page toggle).
3. Ensure it is **not a draft** AND it has `embedded = true` set in its config.

Only then will the form appear in `cc_form`'s dropdown.

### Plan gating

The block checks no plan feature of its own. It is placed on a Dynamic page, which needs the page builder (`storefront_builder`). The forms it embeds are created in [[marketing-subscribers-subscribe-forms]], where the `subscriber_forms` plan feature applies.

### Active toggle on the form

Inactive forms are not listed in the dropdown. A form switched off after it was picked is no longer served: the block renders an empty container until the form is switched on again or another form is picked.

### Deleting a form leaves a stale reference

When the merchant deletes the subscribe form referenced by a `cc_form` instance, the module's saved `form_id` keeps pointing at the missing ID. The storefront renders the block but the form area is empty (the embed script returns 404 or empty). There is no admin-side warning. To clean up, the merchant edits the page in the page builder and either picks a different form or removes the block.

### Newsletter pop-up vs cc_form — choose the right tool

| Use case | Use |
|----------|-----|
| One-step email capture, site-wide pop-up | [[design-module-newsletter]] (Mailchimp) |
| Multi-page wizard, custom fields, branching | `cc_form` + [[marketing-subscribers-subscribe-forms]] |
| Fixed contact form on `/contacts` | [[design-module-contact-form]] |

### Reset behaviour

Reset wipes `form_id` and resets `enabled = true`. The block stays on the page but won't render any form until the merchant picks a new `form_id`. This differs from removing the block (which deletes it from the page).

## How it works (verified against backend)

### Template path

The block template under the theme templates. The module class overrides `getTemplatePath` to prefer the platform code if the active theme has shipped its own copy.

### Storage

One `front_widget` row per block instance, with the block's unique mapping name. The blob contains `enabled` + `form_id`.

### Embed pipeline

The block loads the chosen form from the storefront's form-embed address, which returns the form's markup, styles and script; the platform's form runtime then draws it into the block. The address serves only an active, non-draft, embedded form of type form.

### Cache

Save / Reset bumps the per-site cache key. The embedded form's JS / CSS payload itself is cached separately by the subscribe-forms embed endpoint.

### Page-builder integration

Because `cc_form` is a page-builder block, it is registered via the page-builder module palette. Its theme-config availability depends on the active theme's `modules` block having `cc_form` registered AND the merchant editing a `builder`-type page (Dynamic page).

### Hidden quirks

- The `form_id` dropdown is empty until the merchant has created at least one form in [[marketing-subscribers-subscribe-forms]].
- Multiple `cc_form` blocks on the same page can each target a different form — no conflict.
- The embed script makes a network request per block — pages with many `cc_form` blocks (e.g., a multi-form lead-capture landing page) can show a slight render delay.

## Related

- [[design-modules-engagement]] — hub.
- [[marketing-subscribers-subscribe-forms]] — visual builder for the forms this module embeds.
- [[design-module-newsletter]] — sibling; simpler one-step email capture (Mailchimp).
- [[design-module-contact-form]] — sibling; fixed-field contacts-page form.
- [[marketing-landing-pages]] — Dynamic pages use the page-builder, which exposes this block.
- [[plan-gates]] — `storefront_builder` (Dynamic pages) and `subscriber_forms` (form creation).
- [[design-themes]] — theme styling is inherited by the embedded form.

## Open questions

None.
