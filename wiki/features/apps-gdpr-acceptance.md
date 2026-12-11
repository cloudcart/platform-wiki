---
type: feature
nav_path: "Apps → GDPR → Acceptance"
route_name: apps.gdpr.acceptance
route_path: /admin/apps/gdpr/acceptance
aliases: ["GDPR Acceptance", "Policy acceptance log", "Consent log", "Acceptance audit"]
tags: [apps, gdpr, compliance, acceptance, audit, log]
plan_gates: []
created: 2026-05-21
updated: 2026-12-11
source_count: 7
---
# GDPR → Acceptance

## Purpose

The **Acceptance** tab is the **append-only audit log of policy + consent acceptances** by customers. Every time a customer checks "I accept the Privacy Policy" at checkout, registration, or any consent-collection point, a row is written here recording who accepted, which policy (and exactly which version of its text), when, and from which device. This is the merchant's **GDPR audit trail**: if a regulator or the customer asks "did this person agree to X?", the log is the evidence. Records cannot be edited or deleted from the UI, and the **Export** asks for a code.

For overall GDPR coverage, see [[apps-gdpr-overview]].

## Where to find it

Sidebar → Apps → GDPR → **Acceptance tab**. Route: `/admin/apps/gdpr/acceptance`.

## What the merchant can do here

- **View records** — standard data table (filter, sort, paginate). **Search is restricted to email only** (other columns are filter columns, not free-text). Click a row to see the **exact text the customer accepted** — even after the merchant later rewrites the policy.
- **Export the log** — the **Export** button asks for a code (the authenticator app's code, or one e-mailed to an admin without the app — [[csv-exports]]) and the file downloads. See *Export format* below.

The merchant **cannot** edit or delete records (immutable for audit — even Right-to-Erasure only anonymises PII rather than removing the row).

## Settings & fields

### On-screen columns

| Field | Notes |
|---|---|
| **Title** (`title`) | Policy title that was accepted. |
| **Client / Customer** (`customer`) | Who accepted. |
| **Created** (`created_at_formatted`) | When the row was inserted. |
| **Updated** (`updated_at_formatted`) | Last-touched timestamp. |
| **Form** (`form`) | Which form captured the consent. |

The `ip` and `user_agent` values are stored on every row but neither is a list column. The device (user agent) is in the Export; the IP is stored only: it appears neither on screen nor in the Export.

### Stored per-row data

The log row holds: `customer_id` (null for guests), `email` (lower-cased, trimmed — always set, even for guests), `content_id` (references the snapshotted policy `title` + `content`), `form`, `ip`, and `user_agent` (shown as **Device**). It holds no order reference: a checkout acceptance (form `submit_payment`) is tied to the order only through the customer, e-mail and time. The `form` value is one of: `register`, `contacts`, `submit_payment`, `segment_subscription_popup`, `policies_popup`, `mailchimp_newsletter`.

### Export format

The Export produces an **Excel (.xlsx)** file named `policy-acceptance-log-{YYYY-MM-DD-HH-MM-SS}.xlsx` (timestamped so exports never collide) with these 11 fixed columns:

| Column | Source |
|---|---|
| ID | Acceptance log row ID. |
| Customer ID | Linked customer (blank for guests). |
| Customer Name | From the customer record (blank for guests / anonymised). |
| Customer Phone | First non-empty of: shipping-address phone → billing-address phone → customer `alternative_phone` (blank for guests). |
| Customer Email | Email stored at acceptance time (always present). |
| Policy Title | Title from the snapshotted policy content. |
| Created At | First recorded (`YYYY-MM-DD HH:MM:SS`). |
| Updated At | Last touched. |
| Device | User-agent captured at acceptance. |
| Source | The `form` that captured the acceptance. |
| Channel | Empty for acceptances given on the storefront. |

Large logs (over 500 records by default) export as a background task: the file appears in the downloads list when ready. Smaller logs export immediately.

## Business rules

### Immutable, append-only, retained indefinitely

Rows cannot be edited or deleted via the UI, and there is **no automated pruning** — acceptance records persist for the life of the store. This matches GDPR's "ability to demonstrate compliance" requirement (Article 5(2)).

### Policy text is snapshotted (content-hashed)

On acceptance the platform snapshots the policy's CURRENT name + content (keyed by a hash of name + content), not just a policy id. So the log always shows **exactly what the customer agreed to at the moment they agreed**, even after the merchant edits the wording. When the merchant edits a policy, future acceptances reference a NEW snapshot; past acceptances keep the OLD one.

### De-dup by (customer, email, content snapshot, form)

Re-accepting the SAME policy text via the SAME form **updates the existing row** (timestamp refresh), not a new row. A new row is written only when the policy text changes (new snapshot) — so a customer who accepted the old version and later hits a form gets a second row alongside the first; both are kept (acceptance history per snapshot, not just "last acceptance").

### When the log is written

Rows are written after a form answers successfully, one per ticked policy; the `form` value comes from the form's route. How capture is wired is on [[apps-gdpr-overview-consent-logging]].

### Accepted policies only — no rejection or withdrawal rows

A row is written only for a policy the person ticked. An unticked optional box is not sent with the form, so it leaves no row, and the log has no rejected or withdrawn state: a later withdrawal of marketing consent (the customer's marketing switch, an unsubscribe) is not recorded here.

### Marketing-policy consent sets `customers.marketing`

When the merchant designates a policy as the marketing policy (`marketing_policy` setting), accepting it ALSO writes `customer.marketing = yes`, which subscriber-list, mail-marketing and customer-tag integrations follow. In such a store a customer's channels are subscribed to marketing only after the customer accepts the policy's current text, and a new customer created without a marketing choice starts with `marketing` = no (since 04.12.2026) — see [[marketing-consent-collection]].

### Right-to-Erasure does NOT clear the log

There is no action or listener that removes log rows when a customer is anonymised. The **fact** that consent existed at time T is the audit evidence and is retained; only the linked customer name/phone may become null when the customer record itself is anonymised. Erasure is handled in [[apps-gdpr-requests]].

### Export code + permission

The Export asks for a code like the other exports ([[csv-exports]]): an admin with an authenticator app types its code, any other admin gets one by e-mail; nothing has to be set up. It needs the **Applications** rights. No customer notification fires on export.

### Customers do NOT see their own acceptance log

The acceptance log is **admin-only**. The storefront customer GDPR page (`/gdpr`) lets a customer edit details ([[customers-details]]), download their data ([[apps-gdpr-overview]]), and file Right-to-Information / Right-to-Erasure requests — but it does NOT list which policies they accepted or when.

## Related

- [[apps-gdpr-overview]] — GDPR hub.
- [[apps-gdpr-policy]] — policies whose acceptances are logged here.
- [[apps-gdpr-cookies]] — cookie consent state (separate flow).
- [[apps-gdpr-requests]] — customer-data requests (right-to-erasure flow interacts with this log).
- [[csv-exports]] — the export code step.
- [[customers-details]] — customer self-edit linked from the storefront `/gdpr` page.

## Open questions

- Whether a higher-level audit log records who exported the acceptance log and when (verify).
