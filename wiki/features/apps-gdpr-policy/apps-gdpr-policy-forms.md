---
type: feature
nav_path: "Apps → GDPR → Policy → Form mapping"
route_name: apps.gdpr.policies
route_path: /admin/apps/gdpr/policy
aliases: ["Policy form mapping", "Required policy", "Optional policy", "Marketing policy", "customer.marketing", "Policy checkbox order", "Policy on checkout", "Policy on registration", "Consent sections", "Completing an order", "I accept checkbox", "Приемам отметка", "Free-text consent"]
tags: [apps, gdpr, compliance, policy, consent, marketing]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---
# GDPR — Policy: form mapping

> Part of [[apps-gdpr-policy]]. See the hub for the other aspects (editor, storefront rendering, seeding).

## Purpose

This aspect documents how policies **attach to storefront forms** — the many-to-many mapping between policies and the 5 GDPR form types, the required-vs-optional distinction, the order checkboxes render in, the single marketing-policy designation that drives the `customer.marketing` field, and the silent skip of inactive policies. The modal that creates the policies themselves is on [[apps-gdpr-policy-editor]].

## Where to find it

Sidebar → Apps → GDPR → **Consent sections** tab (`/admin/apps/gdpr/settings`), one box per form: **Completing an order** (`submit_payment`, the checkout), **User Registration** (`register`), **Contact Form** (`contacts`), **Subscribers - subscription forms** (`segment_subscription_popup`) and **Request for consent for registered users after login** (`policies_popup`). In a box: the policy dropdown, the **Required** checkbox, and **Add policy**. See [[apps-gdpr-settings]].

## What the merchant can do here

- Attach one or more policies to each of the 5 form types.
- Mark each attachment **required** (must be accepted to submit the form) or **optional** (a checkbox the customer may leave unchecked).
- Designate exactly one policy as the **marketing policy** (via the modal toggle on [[apps-gdpr-policy-editor]]).

## Settings & fields

### Policy-to-form mapping is many-to-many

Each policy can be attached to any number of the 5 form types. Per attachment the merchant marks the policy as required or optional:

| Attachment | Storefront behaviour |
|---|---|
| **Required** | The customer must tick the checkbox to submit that form (e.g., must accept Terms at checkout). |
| **Optional** | The checkbox can be left unchecked (e.g., marketing consent at registration). |

### Render order

The mapping renders **"optional first, then by id"** — optional policies appear before required ones in the form. The order is fixed; there is no control for it.

### The checkbox text is fixed

Each policy is one checkbox: **I accept** / **Приемам**, then the policy's name as a link to its page. Only the name is the merchant's: there is no free-text consent line, so wording such as a consent sentence goes into the policy's name or its page.

## Business rules

### Marketing-policy designation — at most ONE per store

The `marketing_policy` setting holds the ID of a single policy. When a signed-in or matched customer ticks the marketing policy on a form, their `customer.marketing` becomes `yes` and a customer-marketing-changed event fires; subscriber lists and mail tools follow that change. Leaving it unticked changes nothing (below).

Saving a new policy with the marketing toggle ON **overwrites** the previous designation. **Only ONE policy can be the marketing policy per store at any time** — designating a different one silently demotes the previous one (no warning).

### Inactive policies are silently skipped at render time

The autocomplete dropdown lists inactive policies too (see [[apps-gdpr-policy-editor]]), so a merchant can attach an inactive policy to a form. The mapping saves, but the storefront's form-policy filter (`getFormPolicies`) excludes inactive policies when rendering — so the customer never sees the checkbox. A required policy that has been deactivated simply disappears from the form, with no error and no acceptance prompt. When a merchant reports "the consent checkbox isn't showing on checkout," the first thing to verify is whether the attached policy is Active.

### Acceptance is recorded per policy + content snapshot

When the customer ticks "I accept," the platform records the acceptance in [[apps-gdpr-acceptance]] keyed to the policy plus a snapshot of the exact text accepted (see [[apps-gdpr-policy-storefront]] for the snapshot/versioning mechanics). Required acceptances are mandatory for form submission.

### Optional boxes start unticked; unticked is not a rejection

Every policy box, optional or required, starts unticked. A box left unticked is not sent with the form: it writes no row in the log and does not touch the customer's `marketing` flag, so a customer who was `yes` stays `yes` and a new guest customer starts at `no`. Only ticked boxes are recorded.

## Related

- [[apps-gdpr-policy]] — hub.
- [[apps-gdpr-policy-editor]] — the marketing toggle + why inactive policies still appear in autocomplete.
- [[apps-gdpr-policy-storefront]] — how accepted text is snapshotted per acceptance.
- [[apps-gdpr-overview]] — the 5 GDPR form types.
- [[apps-gdpr-settings]] — where form-attachment is saved.
- [[apps-gdpr-acceptance]] — the acceptance log these mappings write to.
- [[checkout-flow]] — `submit_payment` form where required policies gate submission.

## Open questions

None.
