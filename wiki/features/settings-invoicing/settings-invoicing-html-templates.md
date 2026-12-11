---
type: feature
nav_path: "Settings → Invoicing → HTML templates"
route_name: invoicing.templates
route_path: /admin/settings/invoicing/template
aliases: ["HTML templates", "Invoice HTML", "Credit note HTML", "Packing slip HTML", "Proforma HTML", "proforma_body", "Default invoice template language", "Order print template", "HTML шаблони", "Watermark", "invoice_watermark", "template variables", "Template placeholders"]
tags: [settings, invoicing, html, templates, placeholders]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[settings-invoicing]]. See the hub for the other aspects (activation modes, numbering, issuer block, template editor, credit note, proforma, external systems).

# Invoicing — HTML templates tab

## Purpose

The last tab is the raw HTML editor for the four template types: **Invoice**, **Packing slip / Order print**, **Credit note** and **Proforma invoice**. For each, the merchant can download the default template as a starting point, see the documented set of template variables, and paste a custom HTML body that the platform substitutes at render time. A free-text watermark setting (`invoice_watermark`) is also surfaced here.

## Where to find it

Sidebar → Settings → **Invoicing** → **HTML templates** tab. Route name `invoicing.templates`. Route path `/admin/settings/invoicing/template`.

## What the merchant can do here

- **Download** the default HTML for each template type as a starting point, in the admin's language.
- **Edit raw HTML** for each template in the embedded code editor.
- Set the **Watermark** text (`invoice_watermark`) that gets stamped diagonally across the printed PDF.
- Also edit two credit-note controls (`credit_number`, `credit_payment`) that share their storage with the Credit note tab.

## Settings & fields

### Four template panels — download + variables + editor

| Template | Download slot | Variables-legend slot | Editor target |
|----------|---------------|------------------------|----------------|
| Invoice | `downloadInvoice` | `invoice` (variables legend: `invoice_orders_placeholders`) | Raw HTML editor for invoice template |
| Packing slip / Order print | `downloadPackingslip` | variables legend | Raw HTML editor for the order-print template (`print_body`) |
| Credit note | `downloadCreditnote` | `credit_orders_placeholders` (variables legend) | Raw HTML editor for credit-note template |
| Proforma invoice | **Download proforma invoice template** | `proforma_placeholders` (variables legend) | **Custom template proforma invoice** (`proforma_body`) |

### Tab-specific extra fields

| Field | Key | Notes |
|-------|-----|-------|
| Watermark | `invoice_watermark` | Free text. Stamped diagonally across the printed invoice PDF. |
| Credit-note number padding | `credit_number` | Labelled **"Invoice number padding"**; its help tip describes zero-fill. Validated `required|numeric|min:0|max:10` — this is the field the deep-link from other tabs lands on. Despite the name it is neither an invoice setting nor a starting number; the padding the credit-note renderer actually applies is `credit_number_formatting_padding` on the Credit note tab. See [[settings-invoicing-numbering]]. |
| Credit-note payment | `credit_payment` | Same picker as the Credit note tab, same storage. Overrides only the payment method printed on the document. See [[settings-invoicing-credit-note]]. |
| Product sorting (packing slip) | `print_order_sorter` | A **read-only legend** on the packing-slip panel listing the sort tokens a custom packing-slip template can append to the products placeholder — `:id-asc`, `:id-desc`, `:name-asc`, `:name-desc`, `:price-asc`, `:price-desc`, `:quantity-asc`, `:quantity-desc`, `:sku-asc`, `:sku-desc`, `:barcode-asc`, `:barcode-desc`, `:category-asc`, `:category-desc`. Using one of them makes the printed picking list come out in that order. |
| CSS classes for the default elements | `invoice_items_default_classes` / `credit_items_default_classes` / `print_items_default_classes` | **Read-only reference lists** of the CSS class names the platform's default markup already uses, shown so a template author knows which hooks exist. Not settings; nothing is filtered at render time. |

## Business rules

### HTML templates are stored per type as full strings

The custom HTML a merchant pastes is stored as one setting per template type; at render time the placeholders from the legend are filled in. There is **no syntax validation** in this page — broken HTML or malformed placeholder tokens silently render literally on the final PDF.

### No in-app HTML template preview — issue a test invoice to verify

The HTML editor does **NOT** offer a "Preview" or "Render with sample data" action. To check how a custom template renders, the merchant must save the template and then generate an actual invoice from an order (or order print) and open the resulting PDF.

Keeping a test order for this saves time: issue an invoice on it, view the PDF, adjust the template, repeat.

### Four independent variable legends

Each template type has its OWN placeholder set documented inline:

- **Invoice** variables (`invoice_orders_placeholders`) — order header fields, line items, totals, payment block, issuer block.
- **Packing slip / Order print** variables — `{$order_id}`, `{$order_number}`, `{$order_date}`, `{$order_hour}`, `{$barcode}`, `{$shop_name}`, `{$domain}`, `{$logo}`, `{$customer_name}`, the shipping address (whole, or by part: phone, country, city, street, street number, post code, note, office name), the billing address with `{$company_name}`, `{$bulstat}`, `{$vat_number}`, `{$products}` (each line with its options and option prices), `{$sub_total}`, `{$taxes}`, `{$fees}`, `{$discounts}`, `{$shipping_price}`, `{$total_price}`, `{$shipping_provider}`, `{$payment_provider}`, `{$estimated_delivery_date}`, `{$desired_delivery_date}`, `{$admin_note}`, `{$customer_note}`. There is no waybill-number or payment-status variable. The template is saved as the `print_body` setting, the one **Print order** on the order page and bulk slip printing use.
- **Credit note** variables (`credit_orders_placeholders`) — credit-note-specific fields including the parent-invoice reference.
- **Proforma** variables (`proforma_placeholders`) — the invoice placeholders (with the invoice number, dates and fiscal footer left empty) plus `{$proforma_title}`, `{$proforma_number}`, `{$proforma_date}`, `{$bank_details}`, `{$bank_name}`, `{$bank_iban}`, `{$bank_bic}`, `{$proforma_company_name}`, `{$proforma_company_mol}`, `{$payment_reference}`, `{$proforma_note}`, `{$not_tax_document}`. The invoice legend also gains `{$proforma_number}` / `{$proforma_date}`, empty when no proforma was sent ([[proforma-invoice]]).

### Watermark is free text — no styling controls

`invoice_watermark` is a single free-text string. The platform stamps it diagonally across the invoice PDF with platform-fixed positioning, opacity, and angle. The merchant cannot change the typography or position — only the text.

### Only two credit-note controls appear on this tab

`credit_number` and `credit_payment` sit in the **Credit notification information** box (see the table above). The credit-note number **prefix** and **suffix** are NOT on this tab. They live only on the Credit note tab — see [[settings-invoicing-credit-note]].

### Default HTML is downloadable, not auto-restored

The shipped defaults for all four types come in the **admin panel's language** — any of the 20 admin languages — with the labels translated and the placeholders left in; a label with no translation stays in English. The packing slip prints on its default whenever the store has no template of its own. The download is a one-way "starting point" export. There is no "Reset to default" button — once the merchant has saved a custom HTML, restoring the default requires re-downloading the default file and pasting it back in.

## Related

- [[settings-invoicing]] — hub.
- [[settings-invoicing-template-editor]] — visual editor for invoice settings.
- [[settings-invoicing-credit-note]] — credit-note tab where `credit_payment` and credit-note fields primarily live.
- [[settings-invoicing-numbering]] — the prefix / padding / suffix mechanics that the duplicated credit fields feed.
- [[invoice]] — entity rendered using the invoice HTML template.
- [[credit-note]] — entity rendered using the credit-note HTML template.
- [[order]] — packing slip / order print covers the order itself.
- [[orders-details]] — where the test-order workflow happens.
- [[proforma-invoice]] — the document the proforma template renders.

## Open questions

None.
