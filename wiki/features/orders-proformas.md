---
type: feature
nav_path: "Orders → Proforma invoices"
route_name: orders.proformas.list
route_path: /admin/orders/proformas
aliases: ["Proforma invoices", "Proforma list", "Proformas sent", "List of proformas", "Проформа фактури", "Списък с проформи", "Изпратени проформи"]
tags: [orders, proforma, invoicing, list, bank-transfer]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 2
---

# Proforma invoices (list)

## Purpose

The list of every proforma invoice the store has sent: one row per order, with the proforma's number and date, the customer, the order total and a link to the PDF. It is where the merchant checks which bank transfer orders received a proforma and which of them have since been invoiced. What a proforma is and when one is sent: [[proforma-invoice]].

## Where to find it

Sidebar → **Orders** → **Proforma invoices** (*Проформа фактури*), at `/admin/orders/proformas`. The breadcrumb reads **Orders → Proforma invoices**.

The menu item shows only while **Issue a proforma invoice** is on ([[settings-invoicing-proforma]]) and only to staff with the **Orders** or invoices permission. Opened from the menu, the list starts filtered to the **last month**, as the invoices list does ([[orders-invoices]]).

## What the merchant can do here

- See the proformas sent, newest first.
- Filter by date, by whether the order has been invoiced since, and by customer.
- Open the order the proforma belongs to.
- Open the proforma PDF while the order still has one.

## Settings & fields

### Columns

| Column | Content |
|---|---|
| **Date** | The proforma's date: the order's date, or the date of the latest resend. Sortable; the default sort. |
| **Order** | The order, as a link that opens its page in a new tab. |
| **Proforma invoice** | The proforma number, e.g. `ПФ-4614`. Always shown. |
| **Customer** | The customer's name, with their order count. |
| **Total** | The order's current total. |
| **View** (*Преглед*) | The proforma PDF. Once the order is invoiced, the invoice replaces the proforma and the PDF is no longer offered here. |

### Filters

| Filter | Options |
|---|---|
| **Date** | **Between**, **Exactly**, **Before**, **After** — on the proforma's date. |
| **Invoice** (*Фактура*) | **Issued** (*Издадено*) — the order has a tax invoice since — or **Not issued** (*Неиздадено*). |
| **Customer** | One or several customers, searched as you type; the list shows the proformas of the chosen customers. |

## What the merchant cannot do here

- **Export the list.** Proformas are not tax documents, so they are not part of the invoice or accounting exports; the tax documents are exported from [[orders-invoices-export]].
- **Send a proforma again from the list.** Resending is done on the order page ([[orders-details-header]]).

## Business rules

- **Only proformas that were sent are listed.** An order appears once its proforma e-mail has gone out to the customer. A bank transfer order placed while proformas were off is not listed.
- **The list keeps the history.** An order stays on the list after it is invoiced, after its payment method changes and after proformas are switched off; filter **Invoice → Issued** to see the ones settled by an invoice.
- **The PDF is always the current order.** No copy of a proforma is kept: opening it renders the order and the proforma settings as they are now ([[proforma-invoice]]).
- **The date moves on a resend.** Sending a proforma again from the order page re-dates it to today, so the row moves to the top of a list sorted by date.

## Related

- [[proforma-invoice]] — the concept: who gets one, number, e-mail, resend, the customer's download.
- [[settings-invoicing-proforma]] — the switch and the proforma's bank details.
- [[orders]] — the Orders area hub.
- [[orders-invoices]] — the list of tax invoices.
- [[orders-details]] — the order page.

## Open questions

None.
