---
type: feature
nav_path: "Settings → Invoicing → Proforma invoice"
route_name: proforma.settings
route_path: /admin/settings/invoicing/proforma
aliases: ["Proforma invoice settings", "Proforma settings", "Issue a proforma invoice", "proforma_enabled", "Proforma number prefix", "Note on the proforma", "Proforma bank account", "Проформа фактура", "Издаване на проформа фактура", "Настройки на проформа", "Префикс на номера на проформата", "Бележка върху проформата"]
tags: [settings, invoicing, proforma, bank-transfer]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 3
---

> Part of [[settings-invoicing]]. See the hub for the other tabs (invoice template, credit note template, HTML templates).

# Invoicing — Proforma invoice tab

## Purpose

The tab where the merchant switches proforma invoices on and fills in what a proforma prints: the supplier, the bank account the customer pays to, the number prefix and a note. A proforma is the payable document a customer who pays by **bank transfer** gets with the order, before any tax invoice exists. What a proforma is and when one is issued: [[proforma-invoice]].

## Where to find it

Sidebar → **Settings** → **Invoicing** → tab **Proforma invoice** (*Проформа фактура*), at `/admin/settings/invoicing/proforma`. It is the third of the four tabs: **Invoice template**, **Credit note template**, **Proforma invoice**, **HTML templates**.

## What the merchant can do here

- Turn proformas on or off with **Issue a proforma invoice** (*Издаване на проформа фактура*).
- Install or activate the bank transfer payment method from the tab, when it is missing or inactive.
- Set the supplier name and the materially responsible person printed on the proforma.
- Set the bank, IBAN and BIC / SWIFT printed for the customer to pay to.
- Set the number prefix and a note printed on every proforma.

The proforma's own HTML template is on the **HTML templates** tab ([[settings-invoicing-html-templates]]).

## Settings & fields

All fields except the switch appear only while the switch is on.

| Field | Key | Rules |
|---|---|---|
| **Issue a proforma invoice** | `proforma_enabled` | Switch, off by default. Saving it on needs the bank transfer method installed and active. |
| Bank transfer notice | — | Under the switch. With bank transfer installed and active: *"Proformas are issued for orders paid by bank transfer."* Not installed: a notice and an **Install bank transfer** (*Инсталирай банков превод*) button that opens the add-payment-method dialog with only bank transfer. Installed but inactive: a notice and **Bank transfer settings** (*Настройки на банковия превод*), a dialog with the method's header and its Activate / Deactivate button, plus a link **All bank transfer settings**. |
| **Company or business name** | `proforma_company_name` | Required, up to 255 characters. Pre-filled with the invoicing company name ([[settings-invoicing-issuer-block]]) while the merchant has set none. |
| **Materially Responsible Person** (*МОЛ*) | `proforma_company_mol` | Required, up to 255 characters. Pre-filled from the invoicing MOL. |
| **Bank** (*Банка*) | `proforma_bank_name` | Required, up to 255 characters. |
| **IBAN** | `proforma_bank_iban` | Required. Checked as a real IBAN: the country's length and structure and the check digits. Stored without spaces in capitals; the PDF prints it in groups of four. |
| **BIC / SWIFT (optional)** | `proforma_bank_bic` | 8 or 11 letters and digits. |
| **Proforma number prefix** (*Префикс на номера на проформата*) | `proforma_number_prefix` | Pre-filled with the store language's default: `ПФ-` in Bulgarian, `PF-` in English. |
| **Note on the proforma** (*Бележка върху проформата*) | `proforma_note` | Free text printed on the proforma, e.g. a payment deadline, how long it is valid, or what to write as the transfer reference. |

The help text under the bank fields says the account is printed only on the proforma, not at checkout: at checkout the customer sees the bank transfer method's own description ([[payment-providers-bwt]]).

### Validation messages

| Message | When |
|---|---|
| *"Proformas are issued only for orders paid by bank transfer. Install the bank transfer payment method first."* | Saving with the switch on while bank transfer is not installed. |
| *"Proformas are issued only for orders paid by bank transfer. Activate the bank transfer payment method first."* | Saving with the switch on while bank transfer is inactive. |
| *"This field is required for the proforma invoice."* | A required supplier or bank field is empty. |
| *"The text is too long (up to 255 characters)."* | Name, MOL or bank over 255 characters. |
| *"Enter a valid IBAN."* | The IBAN fails the check. |
| *"Enter a valid BIC / SWIFT code (8 or 11 characters)."* | The BIC has the wrong form. |

A validation error on any of these fields opens this tab, as errors on the other tabs open theirs.

## Business rules

- **Independent of invoicing.** Proformas work with the **Invoicing** switch on or off: a store that issues no invoices can still send proformas. They never use the invoice number counter ([[settings-invoicing-numbering]]).
- **Bank transfer only.** The proforma is issued only for orders whose payment method is bank transfer. Other payment methods never get one ([[proforma-invoice]]).
- **One save for all tabs.** Like the other tabs, this one is saved with the page's single **Save** button, together with the other three ([[settings-invoicing]]).
- **A later prefix change** applies to proformas sent from then on. A proforma already sent keeps the number it was sent with.
- **The menu item follows the switch.** While the switch is on, **Orders → Proforma invoices** appears in the sidebar for staff with the Orders or invoices permission ([[orders-proformas]]).
- **The bank details are read when the proforma is produced.** A changed IBAN or note shows on every proforma opened or sent after the save, old orders included, because a proforma is rendered from the order and the current settings each time.

## Related

- [[settings-invoicing]] — hub.
- [[proforma-invoice]] — who gets a proforma, its number, the e-mail, the resend, the customer's download.
- [[orders-proformas]] — the list of proformas sent.
- [[settings-invoicing-html-templates]] — the proforma's custom HTML template.
- [[settings-invoicing-issuer-block]] — the invoicing company data the supplier fields start from.
- [[payment-providers-bwt]] — the bank transfer method proformas depend on.

## Open questions

None.
