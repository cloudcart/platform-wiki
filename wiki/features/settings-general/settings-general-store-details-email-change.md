---
type: feature
nav_path: "Settings → Store settings → Store Details"
route_name: general.settings
route_path: /admin/settings/general
aliases: ["Email change confirmation", "Change store email", "Store email codes", "Code 1 Code 2", "Смяна на имейла на магазина", "Код за потвърждение на имейл"]
tags: [settings, general, store-details, email]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 5
---

> Part of [[settings-general-store-details]] (in [[settings-general]]).

# Store settings — Store email change confirmation

## Purpose

Changing the store's primary **Email** (`site_email`) in the Store Details box runs a two-code confirmation: one code to the old address, one to the new. This page holds the inline warning panel, the step-by-step flow, the callers that skip it, delivery timing, and the legacy-endpoint gap.

## Where to find it

Sidebar → Settings → **Store settings** → first box (top of the page) → **Email** field.

## What the merchant can do here

- Enter the two codes and **Confirm**, **Resend emails**, or **Cancel** the pending change in the warning panel below.

## Settings & fields

The **Email** (`site_email`) field and the other Store Details fields are in the table on [[settings-general-store-details]].

## Modals and sub-flows

### Email-change warning panel (inline in this box)

Not a separate modal — an inline panel that appears INSIDE the Store Details box as soon as the merchant types a new email and saves while a confirmation is pending. Contains:

- A warning describing the pending change: *"A change to <new email> is pending — confirm with the two codes sent."*
- Two **Code 1** / **Code 2** text inputs (8-character codes — Code 1 received on the OLD address, Code 2 on the NEW address).
- Three buttons: **Cancel** (clears `new_site_email` + both codes — keeps OLD email), **Resend emails** (re-queues both code emails with the existing codes — no regeneration), **Confirm** (replaces `site_email` with `new_site_email` and clears codes).
- Inline validation: `code1 ≠ code2`; mismatch returns *"Code is invalid."*

This panel is the merchant's only way to complete the email-change handshake — there is no separate "confirm email change" page.

## Business rules

### Email change is a two-step double-confirmation flow

When the merchant types a new value into the **Email** field and saves:

1. The system stores the new value in a separate `new_site_email` field. **`site_email` is NOT changed yet** — the store still uses the old address for outgoing notifications.
2. Two cryptographically random 8-character codes are generated (drawn until unique) and stored under settings keys `_code1` and `_code2` (underscore prefix marks them internal). Two emails are then queued on the `admin_notify` background queue: one to the OLD address with code 1, one to the NEW address with code 2.
3. The warning panel renders inline with the two code inputs and three buttons (**Cancel**, **Resend emails**, **Confirm**) — actions described in the Modals section above.
4. While the change is pending, `new_site_email` is populated AND visible to the merchant. Once Confirm completes, `new_site_email` and both codes are cleared. **Diagnostic answer:** "did my email change apply?" → yes iff the warning panel is gone and the Email field shows the new address; no if the warning panel is still showing.
5. **Important: email confirmation codes are NOT suppressed by the Admin Notifications master toggle.** Even with "Send notifications to administrators" turned OFF in [[settings-admin-notifications]], the two confirmation codes still go out — the `email_confirmation` notification is always-enabled there (toggle disabled in the UI, API rejects attempts to disable it, AND the dispatch helper enqueues directly, bypassing the master-toggle gate). If a merchant says "I never got the codes," it is NOT the admin notifications setting.
6. **The confirmation is skipped when the platform itself is the caller** — see the next rule. In that case the new address **applies immediately**: no codes, no confirmation step, no `new_site_email` placeholder, and the merchant is not notified.

### 🔴 Two callers skip the confirmation, not one

The codes exist to prove the person asking still controls the **old** address. That proof is redundant when the request comes from the platform rather than from the merchant, so the confirmation is skipped for **both** of these:

| Caller | How it arrives |
|---|---|
| **CloudCart staff on a console login** | A support agent working inside the store's admin. |
| **CloudCart acting on the store through its own tooling** | Support systems operating with platform authority rather than the merchant's. |

Both already carry more authority than the confirmation protects, which is why the check is waived rather than bypassed.

**This matters when judging whether an email change is possible at all.** Reading only the merchant flow gives the answer *"it cannot be done without the two codes, so a person has to do it"* — which is wrong for a platform-authenticated caller, and will send a solvable request down a manual escalation path for no reason.

Applying it this way also **clears any half-finished change**: a `new_site_email` left pending from an earlier merchant attempt is dropped along with both codes, so an abandoned attempt cannot outlive the address just set.

### Email confirmation delivery is queued

Both confirmation emails are dispatched to the `admin_notify` background queue. Expected delivery: within a minute under normal load, longer if the queue is backed up. If the emails don't arrive after a few minutes: check spam / promotions on both addresses, re-trigger via **Resend emails** (uses the same codes — useful if the queue dropped the original), and verify the OLD address is still receivable. The Admin Notifications master toggle does NOT suppress these emails (rule 5 above).

### Legacy admin endpoint does NOT enqueue confirmation emails

The legacy controller (still used by the old admin UI) has its email-confirmation dispatch commented out. Only the modern Vue endpoint (`/admin/api/core/settings/general`) reliably triggers code emails. Merchants on the older admin path may need to retry via the new UI.

## Related

- [[settings-general-store-details]] — the Store Details box (fields, Powered-by toggle, `site_email` consumers).
- [[settings-general]] — hub.
- [[settings-admin-notifications]] — the master toggle does NOT suppress email confirmation codes.

## Open questions

None.
