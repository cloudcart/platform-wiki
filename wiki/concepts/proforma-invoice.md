---
type: concept
aliases: ["Proforma invoice", "Proforma", "Pro forma", "Bank transfer proforma", "Payment request document", "proforma_invoice", "Проформа", "Проформа фактура", "Проформа за банков превод", "Към проформа", "Виж проформа", "Изпрати проформата отново"]
tags: [invoicing, proforma, bank-transfer, orders, documents, concepts]
created: 2026-12-11
updated: 2026-12-11
source_count: 4
---

# Proforma invoice

## Definition

A **proforma invoice** (*проформа фактура*) is the document a customer who pays by **bank transfer** receives with the order, so they have something to pay against before the tax invoice exists. It shows the order's lines and totals, the store's bank account, the payment reference and the merchant's note, and it states *"Not a tax document"* (*Не е данъчен документ*). The PDF carries the watermark **PROFORMA INVOICE** (*ПРОФОРМА ФАКТУРА*).

A proforma is not an invoice: it enters no VAT ledger, no NRA audit file and no accounting export, it never takes an invoice number, and an unpaid one is not cancelled with a credit note. The tax invoice is issued later through the normal flow ([[orders-invoice-single-eligibility]]).

## Scope

### Which orders get one

An order gets a proforma while all of these hold:

- proformas are switched on (**Settings → Invoicing → Proforma invoice**, [[settings-invoicing-proforma]]);
- the order's payment method is **bank transfer**;
- the order has **no invoice number** yet;
- it is not a wallet top-up or gift card purchase (those get no invoice document at all, [[virtual-wallet-vat-documents]]).

The **Invoicing** switch does not matter: a store that issues no invoices can still send proformas. Once the order is invoiced, the invoice is the document and the proforma actions disappear everywhere.

### Number and date

- **Number:** the prefix from the settings (default `ПФ-` in Bulgarian, `PF-` in English) followed by the **order number**, e.g. `ПФ-4614`. There is no separate counter. The same number is printed as the **payment reference** (*Основание за плащане*), so a transfer can be matched to its order.
- The number is fixed the first time the proforma is sent; a later prefix change does not change it.
- **Date:** the order's date for the first proforma; after a resend, the date of the resend.

### The proforma is rebuilt each time

No copy is stored. Each download, e-mail and resend renders the proforma from the order **as it is now** and the current settings. After the merchant edits the order (a proforma does not lock it, unlike an invoice), the next proforma shows the new amounts; the merchant resends it so the customer has the right total. Amounts are in the order's currency.

### When it is sent

After a bank transfer order is placed, the customer gets the usual new-order e-mail and then a **separate e-mail** with the proforma PDF attached, label `proforma_invoice` ([[omnichannel-mails-labels]]). It is queued shortly after the order e-mail. The attachment is named `proforma_<order number>.pdf`. Once that e-mail has gone out, the proforma counts as sent: its number is fixed and the order appears on **Orders → Proforma invoices**.

### On the order page

On the order page ([[orders-details-header]]), while the order gets a proforma, the toolbar shows:

- **View proforma** (*Виж проформа*) — opens the PDF in a new tab; its tooltip reads *"Latest proforma of <date>"* once one was sent.
- **Send the proforma again** (*Изпрати проформата отново*), a paper-plane icon — confirmation *"The proforma will be issued with today's date and sent to the customer. Continue?"*, then *"The proforma was sent to the customer."* The resent proforma carries today's date and keeps its number.

### For the customer

The customer's order page in their account and the thank-you page after checkout show **Download proforma invoice** (*Изтегли проформа фактура*) and **Print proforma invoice** (*Принтирай проформа фактура*) while the order gets a proforma ([[customer-orders]], [[checkout-return]]). The links work for guests too, like the invoice links. The new checkout's Thank you page offers the proforma as well ([[checkout-v2-order-thank-you]]), and a Nitrogen storefront reads it from the order with `Order.proforma` ([[headless-email-link-pages]]).

### After payment

The tax invoice is issued as usual once the order is paid, fulfilled or completed ([[orders-invoice]]). From then on the order has no proforma. If a proforma was sent, the default invoice template prints *"Related to proforma no. <number> of <date>"* (*Към проформа № … от …*); a custom invoice template can use the `{$proforma_number}` and `{$proforma_date}` placeholders ([[settings-invoicing-html-templates]]).

### The document's template

Without a custom template the proforma uses the default invoice layout in proforma mode: the proforma title, number and date in the header, the supplier from the proforma settings, then a payment block (payment reference, bank details, note, *"Not a tax document"*). There is no tax-event date, no issuer and signature block and no fiscal footer. A merchant can replace it with their own HTML on **Settings → Invoicing → HTML templates**. Texts come in the order's language.

### Admin API

The admin GraphQL API exposes the order's proforma under `documents` (`proformaAvailable`, `proformaNumber`, `proformaDate`), returns its PDF with `getOrderProformaPdf` and sends it again with `sendProformaEmail`.

## Contrasts

- **Proforma vs invoice** — the invoice is a tax document with its own gap-free number, issued once the order is paid, fulfilled or completed; the proforma is a payment request numbered after the order ([[invoice]]).
- **Proforma vs the bank transfer order e-mail** — the bank transfer confirmation mail (`order_payment_via_bwt`) carries the bank details from the payment method's own description ([[payment-providers-bwt]]); the proforma carries the account entered on the proforma tab, which customers do not see at checkout.
- **Proforma vs accounting-app proformas** — Számlázz, SmartBill and FGO have their own proforma documents in their own systems ([[apps-szamlazz]], [[apps-smart-bill]], [[apps-fgo]]). This page is CloudCart's built-in proforma.

## Where it applies

- [[settings-invoicing-proforma]] — switch, supplier, bank account, prefix, note.
- [[orders-proformas]] — **Orders → Proforma invoices**, the list of proformas sent.
- [[orders-details-header]] — **View proforma** and **Send the proforma again**.
- [[settings-invoicing-html-templates]] — the proforma's custom HTML and its placeholders.
- [[omnichannel-mails-labels]] — the `proforma_invoice` customer e-mail.

## Related

- [[invoicing-and-accounting]] — invoicing concept hub.
- [[settings-invoicing]] — invoicing settings hub.
- [[orders-invoice]] — the tax invoice that follows payment.
- [[payment-providers-bwt]] — the bank transfer method.
- [[order]] — the order entity.

## Open Questions

None.
