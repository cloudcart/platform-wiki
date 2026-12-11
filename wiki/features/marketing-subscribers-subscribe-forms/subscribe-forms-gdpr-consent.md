---
type: feature
nav_path: "Marketing → Campaigns → Popup forms → GDPR consent"
route_name: ""
route_path: ""
aliases: ["Subscribe form GDPR", "cookies_consent semantic", "Marketing policy gate", "PolicyAcceptanceLog on subscribe form", "Targeting cookie group gate", "Inverted cookies_consent flag", "GDPR на формата за абонамент"]
tags: [marketing, subscribers, forms, gdpr, consent, cookies, audit, storefront]
plan_gates: ["subscriber_forms"]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[marketing-subscribers-subscribe-forms]]. See the hub for the other aspects (list view, builder, templates, layout, triggers, fields, submission flow, known issues).

# Subscribe forms — GDPR + cookie consent

## Purpose

Subscribe forms intersect GDPR in three distinct ways:

1. **Display gating** — the `cookies_consent` flag on the form determines whether the storefront targeting-cookie group must be accepted before the form is allowed to show.
2. **Marketing-consent capture** — ticking the marketing-policy terms page on submission propagates marketing consent to both the Subscriber and any matched Customer.
3. **Audit log** — while the GDPR app is active, every successful submission writes a `PolicyAcceptanceLog` row per ticked policy page, capturing IP / UA / time / content snapshot for compliance.

## Where to find it

- **`cookies_consent` flag** — in [[subscribe-forms-builder]] (top-level form settings).
- **Marketing-policy gate** — set on the GDPR app (`marketing_policy` setting) or legacy `checkout_terms_page` setting — see [[apps-gdpr-overview]].
- **Targeting-cookie group** — managed on [[apps-gdpr-cookies]].
- **`PolicyAcceptanceLog`** — populated automatically on each successful submit; the merchant reads the rows on **Apps → GDPR → Acceptance**, form `segment_subscription_popup` ([[apps-gdpr-acceptance]]).

## What the merchant can do here

- Decide whether the form is allowed to render before the visitor accepts the GDPR targeting-cookie group.
- Designate which legal Page is the **marketing-policy page** (see *Where to find it*).
- Attach terms checkboxes (any Page) to the form's `terms` array, marking each as required or optional with custom label styling.

## Settings & fields

### The `cookies_consent` flag — INVERTED SEMANTIC (critical)

This is the single most-misread setting on the form record (builder checkbox *"Покажи формата дори още да не са приети политиките за Бисквитки"*, under **"Политики за Бисквитки"**; the terms block is **"Политики за приемане"** → **"Показване на политики за приемане"**). The flag does **NOT** mean "form requires consent". It means the OPPOSITE:

| `cookies_consent` value | Meaning | Storefront behaviour |
|-------------------------|---------|----------------------|
| **`true`** | "The form itself handles consent" — i.e. the form's own UI captures marketing consent; the storefront should serve it regardless of the GDPR `targeting` cookie group state. | Form is shown to ALL eligible visitors, even those who haven't accepted the `targeting` cookie group yet. |
| **`false`** | "The form needs the platform's targeting consent first." | Form is **suppressed** until the visitor accepts the `targeting` cookie group via the GDPR consent banner. |
| **`null`** (never saved since the field existed; every builder save writes `true` / `false`) | Same as `true`. | Shown before consent. |

Critical takeaway: `cookies_consent = true` is the **bypass**, not the gate.

### Marketing-policy gate — precedence at submit

The submission flow's marketing-consent logic checks for a designated **marketing-policy page**:

- **(a)** If the GDPR app is active → the GDPR `marketing_policy` setting (the legal Page the merchant designated as the marketing-consent gate).
- **(b)** Else, only if the store does NOT have `hide_marketing = true` → the store's `checkout_terms_page` setting (legacy fallback).
- If `hide_marketing = true` AND GDPR is off → there's no marketing-policy page at all → no marketing checkbox is enforced.

At submit:

- If the visitor ticked the marketing-policy checkbox → the subscriber is created with marketing consent forced on. This is the **forced override** that bypasses per-channel default behaviour.
- If not → a new subscriber gets `marketing = 0` (in the audience pool, out of marketing campaigns). An existing subscriber's channel keeps the marketing flag it had, and an unsubscribed channel stays unsubscribed; only a ticked box turns marketing on and re-subscribes it ([[subscribe-forms-submission-flow]]).

**Customer propagation**: if the visitor's email matches an existing Customer AND marketing was forced on, the Customer's marketing flag is also updated to "yes" — same email, two records, propagated together.

### `PolicyAcceptanceLog` — per-policy audit row

While the GDPR app is active, when a submission succeeds and the request carries a `terms` array, the system writes a `PolicyAcceptanceLog` row **per ticked policy page**, with:

- `email` (from `email` field, or `phone` if email empty).
- `customer_id` (if matched to an existing customer).
- `content_id` — stable hash of the policy's name + content (re-used when content changes so the audit log preserves history).
- `ip`, `user_agent`.
- `form = 'segment_subscription_popup'` — the constant identifying the subscribe-form context, distinct from `'mailchimp_newsletter'`, `'submit_payment'`, `'contacts'`, etc.

## Business rules

### Dismissal cookie

When a visitor closes a popup form that has an **After closure** rule, a per-form `popup-subscription-displayed_<form-id> = false` cookie keeps it away for the rule's time ([[subscribe-forms-triggers]]). This `popup-subscription-displayed_*` prefix is whitelisted by the encrypted-cookies layer so the storefront JS can read it in cleartext. The popup also needs its `startDisplaying` trigger to have fired — see [[subscribe-forms-triggers]].

### Storefront eligibility filter — full query

When a storefront page renders, the available subscribe forms are filtered by:

1. `site_id = current store` (multi-tenant isolation).
2. `active = true`.
3. `draft != true`.
4. `type = 'form'`.
5. **For popup mode**: `embedded != true`. **For embedded mode**: `embedded = true` AND `_id = <requested id>`.
6. If visitor is identified (already a subscriber): only forms with `displayForAll = true` are returned. Anonymous visitors get all eligible forms.
7. **GDPR targeting-cookie filter**: if the visitor hasn't accepted the `targeting` cookie group, forms with `cookies_consent = false` are excluded (only `cookies_consent = true` or `null` pass — see inverted-semantic note above). Read the field as `bypassCookieGroupGate` to avoid the intuitive-but-wrong reading; see [[subscribe-forms-known-issues]] for this by-design naming oddity.
8. **Cookie-based dismissal**: `popup-subscription-displayed_<form-id> = false` cookies are read; any matching form id is excluded from results.
9. Limit 5 results (popup mode) — defensive cap; embed mode is effectively 1 by id match.

### Which checkboxes the form shows

The form shows only the pages in its own **Terms** list ([[subscribe-forms-builder]]). Each checkbox reads the page's title; to change the wording, rename the page. The page's content is sent along with it. A page that is inactive or hidden is left out. With the GDPR app off and `hide_marketing` on, the store's checkout terms page is left out even when it is in the list.

The GDPR app's consent box **Subscribers - subscription forms** (*Абонати - форми за абониране*) is not read by the subscribe form: what is attached there does not appear on it. The name only labels the form under which the app logs acceptances from subscribe forms ([[apps-gdpr-acceptance]]).

### With the GDPR app off

- The marketing-policy page is the checkout terms page, unless `hide_marketing` is on. Ticked on the form, it turns marketing on as above; left unticked, a new row gets `marketing = 0`. Consent is never implied by the submit itself.
- With `hide_marketing` on there is no marketing-policy page: a new row always gets `marketing = 0`.
- No acceptance is logged: the log is written only while the GDPR app is active.

## Related

- [[marketing-subscribers-subscribe-forms]] — hub.
- [[subscribe-forms-builder]] — where the `cookies_consent` flag and `terms` array are configured.
- [[subscribe-forms-submission-flow]] — how marketing consent + `PolicyAcceptanceLog` writes fit into the end-to-end submit pipeline.
- [[subscribe-forms-triggers]] — `popup-subscription-displayed_<form-id>` cookie is one of several display gates.
- [[apps-gdpr-overview]] — `marketing_policy` setting + the overall GDPR app surface.
- [[apps-gdpr-cookies]] — the `targeting` cookie group that gates `cookies_consent = false` forms.
- [[apps-gdpr-policy]] — legal terms pages attached to forms.

## Open questions

No outstanding questions.
