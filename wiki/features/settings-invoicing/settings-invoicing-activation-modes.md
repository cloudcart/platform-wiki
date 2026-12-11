---
type: feature
nav_path: "Settings → Invoicing → Activation & generation modes"
route_name: invoicing.settings
route_path: /admin/settings/invoicing
aliases: ["Invoicing activation", "Invoice generation modes", "invoice_number_type", "invoicing_provider", "Activate invoicing", "Invoicing mutex"]
tags: [settings, invoicing, activation, modes]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[settings-invoicing]]. See the hub for the other aspects (numbering, issuer block, template editor, credit note, HTML templates, external systems).

# Invoicing — activation & generation modes

## Purpose

Three hidden but consequential master switches decide **whether** the platform issues invoices, **when** invoice numbers get assigned, and **who** owns the number sequence. Two of them live in the "General settings" box at the top of the Invoice tab; the third is a hidden global setting:

- `invoicing` — master toggle for in-platform invoice issuance.
- `invoice_generate` — auto-issue vs merchant clicks **Create Invoice** (*Създай фактура*) on the order.
- `invoice_number_type` — who assigns the next number (system / manual / external app).

With the external-provider mutex (`invoicing_provider`) they make up the whole activation surface.

## Where to find it

Sidebar → Settings → **Invoicing** → top of page → "General settings" box. Route: `/admin/settings/invoicing`. All of these are first-class controls in the box: **Activate invoicing**, **Generate Invoice**, **Invoice number**, **External system**, and **Issue an invoice only if a billing address is selected**. **Invoice number** appears only once **Generate Invoice** is set to Manual, and **External system** only once **Invoice number** is set to External system.

## What the merchant can do here

- Set the five controls in the table below. **Issue an invoice only if a billing address is selected** is shown only while **Activate invoicing** is on.

## Settings & fields

| Field | Key | Type | Notes |
|-------|-----|------|-------|
| Activate invoicing | `invoicing` | switch | Master toggle. Gated by `activate_invoicing` validation rule — blocked whenever `invoicing_provider` is anything other than `platform`. |
| Generate Invoice | `invoice_generate` | select | `1` = Automatic (default), `2` = Manual. |
| Invoice number | `invoice_number_type` | select | `1` = System, `2` = Manual by admin, `3` = External system. Visible only when `invoice_generate=2`. |
| External system | `invoice_external_number` | select | Visible only when `invoice_number_type=3`, and required in that mode. The only App the platform offers here is **Gensoft**, and only while it is installed and active — see [[settings-invoicing-external-systems]]. |
| Issue an invoice only if a billing address is selected | `billing_invoicing` | switch | Suppresses generation for orders without billing address. |
| Invoicing provider (hidden) | `invoicing_provider` | string | Read-only on this page. Values: `platform` (default), or the App slug (e.g., `szamlazz`) when an external invoicing App is active. |

## Business rules

### External-provider exclusivity (the hidden mutex)

There can be only ONE active invoicing service at a time. The save validator (`activate_invoicing` rule) blocks turning `invoicing=yes` whenever `invoicing_provider` is set to anything other than `platform`:

- Default: `invoicing_provider='platform'` — the merchant can flip `invoicing=yes` and CloudCart issues invoices.
- External-app provider (e.g., Szamlazz): activating the Szamlazz App automatically sets `invoicing_provider=szamlazz`; disabling it reverts to `platform`. While Szamlazz is the active provider, trying to turn on the platform's own invoicing here is rejected with *"Invoicing is not available for the selected provider"*.

Merchants who installed a full external invoicing App cannot accidentally double-issue invoices — they must deactivate the App first to revert to platform invoicing. Szamlazz keeps its document number in its own record on the order, not in the order's invoice number, so the order edit locks keyed on the invoice number (line items, billing address — [[orders-details-editability]]) do not engage when Szamlazz issues the invoice. The **Gensoft** App is different — it supplies invoice numbers to the platform in mode 3 rather than replacing invoicing, and it does not flip `invoicing_provider` — see [[settings-invoicing-external-systems]].

### Three invoice-number generation modes (`invoice_number_type`)

- **`1` (system, default)** — CloudCart auto-generates the next number using the formatting pattern + padding when the invoice is issued. No manual input. See [[settings-invoicing-numbering]] for the formatting.
- **`2` (manual)** — When the merchant clicks **Create Invoice** on an order, a modal opens asking them to type the invoice number themselves.
- **`3` (external)** — CloudCart asks the selected External App for the next number; the App owns the sequence. If the App returns nothing, generation fails and the merchant sees an error on the order page.

### `invoice_generate=2` — manual click-to-generate workflow

When `invoice_generate=2`, the order detail page shows a **Create Invoice** button (row **Invoicing** / *Фактуриране*) that the merchant must click manually before an invoice number is assigned. Combined with `invoice_number_type=2` this prompts a modal for manual number entry; with `invoice_number_type=3` it fetches the number from the external App. At the default (`invoice_generate=1`), invoices are auto-issued on the platform's normal trigger conditions inside the [[order-processing-pipeline]]: payment completed, waybill saved (fulfilment) and the other numbering triggers. Under `invoice_generate=2` none of these triggers assigns a number — a waybill Save or a payment leaves the order without an invoice until **Create Invoice** is clicked.

### Manual generation always reports success — even when no invoice was issued

The **Create Invoice** action returns *"Successfully generated invoice"* unconditionally, without checking whether a number was actually assigned. When the order was not eligible, or the billing-address gate below blocked it, the merchant sees the same success message and **no invoice number appears on the order**. The single exception is external mode: when the external App itself returns nothing, that path answers with the error *"No invoice has been created in the selected external system"*.

### How the invoice reaches the customer

Generating the invoice from the order page (manual generation, any number mode) queues the `send_invoice` email with the PDF attached; there is no option to defer it at generation time. With automatic generation no `send_invoice` email goes out: the invoice is attached as `order-invoice.pdf` to the order confirmation, status-change and fulfilment emails once the order qualifies. Detail and what stops each mail: [[orders-invoice-single-customer-email]].

### `billing_invoicing` blocks manual issue too

When ON (the default), an order with **no billing address** cannot be invoiced **at all** — not by the automatic pipeline and not by the merchant clicking **Create Invoice**. The manual attempt fails silently: the success toast still appears, but no number is assigned (see above).

To invoice such an order the merchant must first add a billing address on [[orders-address-edit]] (or turn the switch off).

## Related

- [[settings-invoicing]] — hub.
- [[settings-invoicing-numbering]] — number-formatting pattern that the modes feed into.
- [[settings-invoicing-external-systems]] — external invoicing Apps that consume `invoice_number_type=3` and the mutex.
- [[settings-invoicing-issuer-block]] — issuer fields required when `invoicing=1`.
- [[orders-invoice-single-customer-email]] — what does and does not stop the customer invoice email.
- [[orders-address-edit]] — where the billing address the `billing_invoicing` gate looks for is added.
- [[orders-details]] — where the **Create Invoice** button appears under `invoice_generate=2`.
- [[order-processing-pipeline]] — pipeline that invokes the invoicing provider.
- [[settings-payment-providers]] — payment providers referenced by the credit-note picker.
- [[invoice]] — entity.
- [[apps-szamlazz]] — example external invoicing App that flips `invoicing_provider`.

## Open questions

None.
