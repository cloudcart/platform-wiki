---
type: feature
nav_path: "Orders → Order details → Invoice → Customer email"
route_name: admin.orders.generate.invoice
route_path: /admin/orders/generate-invoice/:order_id
aliases: ["Invoice customer email", "sendInvoice", "Invoice email notification", "Invoice generation failure", "Re-issue invoice", "Имейл с фактура до клиента"]
tags: [orders, invoice, invoicing, email, notifications]
plan_gates: ["invoices"]
created: 2026-06-10
updated: 2026-12-11
source_count: 7
---
> Part of [[orders-invoice]]. See the hub for the other aspects (action surfaces, numbering, eligibility, rendering).

# Invoice — customer email & failures (per order)

## Purpose

Documents the **side effects of generating an invoice number**: the email with the PDF attachment that the platform sends to the customer, the global-only setting that gates it, how external-mode (mode 3) failures are handled, and why re-issuing an invoice is not supported. This is the aspect to read for "the customer got an unexpected invoice email" and "the external app failed to issue a number" tickets.

## Where to find it

The email fires after an invoice is generated from the order page (Surfaces A and B on [[orders-invoice-single-surfaces]]). There is no separate screen — the behaviour is observed on the order timeline of [[orders-details]] and in the customer's inbox.

## What the merchant can do here

- Stop the customer email BEFORE issuing the invoice: switch the **`send_invoice`** email template off on [[marketing-omnichannel-mails-list]] (the store-wide `customer_email_notifications` switch and the per-order flag do not stop it).
- Retry a failed external-mode generation, or temporarily switch the numbering mode on [[settings-invoicing]] as a fallback.

## Settings & fields

The behaviour reads the **Active** toggle on the `send_invoice` email template ([[omnichannel-mails-toggles-gating]]), and the `invoice_number_type` mode from [[settings-invoicing]] (see [[orders-invoice-single-numbering]]).

## Business rules

### The invoice email follows a generation from the order page

When the merchant generates the invoice from the order page — in any of the three number modes — the platform queues an email with the PDF (file name `invoice_<number>.pdf`) using the `send_invoice` template. There is no "issue quietly" option at generation time.

A number assigned automatically (Settings → Invoicing set to generate automatically) sends no `send_invoice` email. The customer gets the invoice instead as the attachment `order-invoice.pdf` on the order emails sent while an invoicing provider is active — the order confirmation, the status-change email and the product-fulfilment email — once the order qualifies for an invoice. Those emails follow their own switches: the per-order notify flag, the store-wide customer email switch and each template's on/off ([[orders-notify-customer-suppression-scope]]).

### Only the template's own switch stops it

The `send_invoice` email checks one switch: the template's own **Active** toggle on [[marketing-omnichannel-mails-list]]. Turn that template off and no invoice email is sent. The per-order `notify_customer` flag and the store-wide `customer_email_notifications` setting are not checked for this send ([[email-template-transactional]]).

The credit-note email has its own template, `send_credit_notify` — see [[orders-credit-send-quirks]].

### Invoice language follows the order

The emailed PDF is rendered in the order's locale (then site primary, then admin) — see [[orders-invoice-single-rendering]]. The email itself follows the customer's order context, not the merchant's session language.

### External-mode failures don't block the order

When an external Invoicing app (mode 3) returns null (API down or rejection), the route returns an error response *"Could not generate invoice"*. The order is NOT blocked — the merchant can retry later, or temporarily switch the mode in [[settings-invoicing]] to manual / auto. The order remains usable for shipping, payment, etc.

### Re-issuing invoice — not supported via the UI

The platform consumes invoice numbers sequentially and persists them on the order (see [[orders-invoice-single-eligibility]] for permanence). There is no merchant-facing "re-issue invoice with corrected number" action — once an invoice number is assigned, it's part of the audit trail. To correct mistakes the merchant typically issues a credit note via [[orders-credit]] and creates a new corrected order.

## Related

- [[orders-invoice]] — hub.
- [[marketing-omnichannel-mails-list]] — where the `send_invoice` template's Active toggle lives.
- [[omnichannel-mails-toggles-gating]] — how the per-template toggle and the global switch combine.
- [[orders-credit-send-quirks]] — the same gating on the credit-note email.
- [[settings-invoicing]] — provider mode + template settings.
- [[orders-invoice-single-rendering]] — the PDF that gets attached + its render language.
- [[orders-invoice-single-eligibility]] — number permanence behind the no-re-issue rule.
- [[orders-credit]] — credit-note path for corrections.
- [[orders-details]] — where the timeline / email side-effects appear.

## Open questions

None.
