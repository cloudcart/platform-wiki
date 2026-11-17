---
type: entity
aliases: ["Invoice attributes", "Invoice fields", "What prints on the invoice", "invoice_number", "invoice_date", "Invoice company block", "Invoice currency", "Invoice HTML template", "Реквизити на фактура", "Данни във фактурата"]
tags: [finance, settings, invoicing, entity, attributes]
created: 2026-11-17
updated: 2026-11-17
source_count: 0
---

> Part of [[invoice]]. See the hub for the Invoice's identity, aliases and where it appears.

# Invoice — Attributes

## Identity

Every attribute an [[invoice|Invoice]] carries or prints, with what the merchant controls on [[settings-invoicing]] or the [[order|Order]], and whether the value is frozen at issue time or read live on every re-render.

## Aliases

- **Invoice fields** / **Invoice attributes** — what prints on the Invoice and where each value comes from.
- **Реквизити на фактура** — Bulgarian phrasing for the Invoice's printed fields.

## Key Attributes

| Attribute | What the merchant controls | Notes |
|-----------|----------------------------|-------|
| **Invoice number** (`invoice_number` on the order row) | Format configured in [[settings-invoicing]]; manual override when `invoice_number_type = 2` | Next number in the sequence. **The numeric sequence is immutable once assigned**, but the formatted display is composed live from `invoice_number_formatting_prefix` + `_padding` + `_suffix` — changing padding mid-year re-pads even historical Invoices on re-download. |
| **Invoice date** (`invoice_date` on the order row) | n/a in the admin (set automatically at issue time) | Issue timestamp — distinct from the Order's `date_added`; used as the tax point. Not editable from any admin screen, but it **is** writable through the orders endpoint of the JSON-API — see [[api-orders]]. |
| **Issuer company block** | Configured in [[settings-invoicing]] — `company_name`, `company_vat`, `company_bulstat`, `company_mol`, `site_phone`, `country`, `site_city`, `site_street`, `postal_code` | Pulled from **live** settings on every re-render — no issue-time snapshot. Editing company info later changes future re-downloads of OLD Invoices too. The merchant's own VAT is NOT validated against VIES. |
| **Customer billing block** | Comes from the Order's billing address (`orders-address-edit`) | First/last name, company name, VAT number, billing address (street, city, postal code, country). Edited via the Order, not the Invoice. |
| **Line items + tax breakdown** | n/a (computed from Order line items at render time) | Product name, SKU/EAN (optionally a barcode), quantity, unit price, line total, per-line VAT. Computed per the store's gross/net mode (`vat_included` on the Order). |
| **Totals** (subtotal, discount, shipping, tax, grand total) | n/a (computed from the Order at render time) | Stored as integers in cents on the Order; re-renders pick up any later Order edits. |
| **Currency** | n/a (copied from the Order's `currency` at order time) | Locked on the Order at create time — always renders in the Order's stored currency. The **Convert prices to EUR** button on [[orders-details]] is NOT a display toggle: it permanently rewrites the Order's amounts at the fixed rate and sets its currency to EUR, and it is **rejected outright once the Order has an invoice number**. So an invoiced BGN Order can never be converted. |
| **Locale** (rendering language) | n/a (copied from the Order's `locale`) | Renders in the customer's storefront language at order time, falling back to site primary then admin language. Labels come from [[settings-translations]]. |
| **Payment method block** | Toggled via `show_payment_details` + `show_payment_description` in [[settings-invoicing]] | The merchant's IBAN / payment-method description. Reflects the current config at render time. |
| **Header rows** (`custom_header_text`) | Configured in [[settings-invoicing]] | Free-form key/value lines at the top (e.g., "Reg. №: BG12345"). |
| **VAT exemption reason** | Inherited from store / order tax config | Free-text legal reason on B2B / EU reverse-charge invoices (e.g., *"Reverse charge — Article 196 of Council Directive 2006/112/EC"*) when line items qualify. |
| **HTML template** (`invoice_body`) | Edited via the HTML templates tab in [[settings-invoicing]] | Empty → default template renders; populated → custom HTML with placeholder substitution. No syntax validation — broken HTML renders as broken PDFs. |
| **Items default classes** (`invoice_items_default_classes`) | Not configurable — a read-only reference list | The CSS class names the default invoice markup already uses, listed in [[settings-invoicing]] so a template author knows which hooks exist. Nothing is filtered at render time; a custom template may use any class. |
| **External number source** | Set by the installed App when `invoice_number_type = 3` | The external system supplies the number; CloudCart still renders and stores the document. See [[settings-invoicing-external-systems]]. |

In short, only the number, invoice date and Order line data are frozen at issue time; everything sourced from [[settings-invoicing]] is live on every re-render (see [[invoice]]).

## Where it appears

- [[settings-invoicing]] — numbering, company block, payment-method block, header rows, HTML template.
- [[orders-invoice]] — per-order Invoice generation + download.
- [[orders-details]] — the **Convert prices to EUR** button.
- [[api-orders]] — where `invoice_date` can be written.

## Related

- [[invoice]] — hub.
- [[order]] — every Invoice belongs to exactly one Order.
- [[settings-invoicing-external-systems]] — external number source.
- [[settings-translations]] — invoice labels.
- [[credit-note-attributes]] — the Credit Note's equivalent table.

## Open Questions

- ⏸️ The precise list of supported placeholders in the merchant's custom HTML template (`invoice_body`) — documented inline in [[settings-invoicing]] HTML templates tab, but not exhaustively enumerated.
