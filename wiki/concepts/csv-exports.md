---
type: concept
aliases: ["CSV exports", "Export files", "Exported CSV", "Tab before the value in the export", "Phone number with a tab in the export", "Formula in exported CSV", "CSV injection", "null in the export", "Not enough permissions granted", "Export code", "Export two-factor code", "Who can export", "Експорт в CSV", "Експортиран файл", "Код за експорт", "Права за експорт", "Таб пред стойността в експорта"]
tags: [export, import, csv, 2fa, permissions, security, concepts]
created: 2026-11-17
updated: 2026-11-18
source_count: 4
---

# CSV exports

## Definition

The admin panel's file exports share three things: a **code step** before the file is made, a **permission check** per export, and the same rules for what a cell holds. This page collects them. The content of each file (its columns, its filters, when it is queued) is on the export's own page.

## Scope

### Exports and imports behind the code step

Each of these asks for a code first, while CloudCart's two-factor step for exports is switched on, and checks the permission together with the code. A moderator needs **any one** of the boxes listed, from the permission tree in [[settings-staff-permissions-tree]]. The store owner passes every check.

| Action | Where | Staff boxes (any one) |
|---|---|---|
| Export customers | [[customers-export]] | **Customers**, the **Customers** → **Customers** group, **Customers Export** |
| Export Virtual Wallet customers | [[virtual-wallet-customers]] | the same as customers |
| Import customers | [[customers-import]] | **Customers**, the **Customers** → **Customers** group, **Customers Import** |
| Export orders | [[orders-export]] | **Orders**, the **Orders** → **Orders** group, **Orders Export** |
| Export ordered products | [[orders-ordered-products-export]] | **Orders**, the **Ordered Products** group, **Ordered Products Export** |
| Export invoices | [[orders-invoices-export]] | **Orders**, the **Invoices** group, **Invoices Export** |
| Download invoices | [[orders-invoices-download]] | **Orders**, the **Invoices** group, **Invoices Download** |
| Download credit notes | the credit notes list | **Orders**, the **Credit notes** group, **Credit notes Download** |
| Export returns | [[orders-returns]] | **Orders**, **Returns** |
| Export CloudCart Pay transactions | [[cloudcart-pay-transactions-export]] | **Settings**, **Payment providers** |
| Import subscribers | [[marketing-subscribers]] | **Marketing**, the **Subscribers** group, **Subscribers Export** |
| Export analytics | [[analytics-details]] | **Reports**, **Reports Export** |
| GDPR export | [[apps-gdpr-acceptance]] | **Applications** |
| Restore a backup, full or partial | [[settings-backups]] | **Settings**, **Backups** |

The buttons show to everyone who can open the screen. Without a listed box the code window answers *"Not enough permissions granted"* and nothing runs.

Since 3 November 2026 each action checks its own boxes. Before, every one of them checked the **Customers** list rights, so a moderator with **Orders** alone could not export orders, while one with the Customers list row could export anything; the returns export, the GDPR export and backup restores had no check at all; and none of it ran while the code step was switched off.

### The code

- An admin with an authenticator app set up ([[account-cc2fa]]) enters its code, valid 2 minutes.
- Any other admin gets a code by e-mail at their own address, valid 60 minutes. Nothing has to be set up.
- Each run needs a new code; a used code does not open a second export.
- Wrong codes answer *"OTP Code is invalid or expired"* (app) or *"Code is invalid"* (e-mail); a code past its time answers *"Code is expired"*.
- The step is a switch CloudCart holds, not a store setting: off in the code's defaults, set by CloudCart for all stores and, if needed, for a single store. While it is off, the button runs the action at once, without a window; the permission boxes are checked either way. Whether it is on for a store shows on the screen: with it on, every export opens the code window.

### What a cell holds

These CSV files are written the same way: customers, Virtual Wallet customers, orders, ordered products, invoices, returns and CloudCart Pay transactions.

- **Commas between cells, every cell in double quotes**, a quote inside a value doubled, lines ending in CRLF.
- **UTF-8 with a byte-order mark**, so Excel opens Cyrillic correctly by double-click. The direct download of a small export has it since 4 November 2026; the queued files always had it.
- **An empty value is an empty cell.** Until 3 November 2026 a direct download wrote the word `null` where a value was missing.
- **A cell that looks like a formula gets a tab in front.** The values come from customers and staff, so a text cell starting with `=`, `+`, `-` or `@` (also after spaces, and the full-width forms of the signs) is written with an invisible tab character first, inside the quotes. Excel then shows the text instead of running it as a formula.

What the merchant notices:

- In Excel the cell looks the same, but it starts with a tab. Pasting it elsewhere or importing the file into another system carries the tab.
- **Phone numbers written with spaces or dashes that start with `+`**, such as `+359 88 123 4567`, get the tab. Plain numbers stay exactly as they are, also with a sign or decimals: `+359881234567`, `-5`, `12.50`.
- Inside a cell, each part after a `;` or a line break is checked on its own.
- A value that already starts with a tab gets one more, so removing one tab from the start of each part gives back every value exactly.

The GDPR export is an Excel file with typed cells, so it gets no tab.

## Contrasts

- **Export permission vs list permission** — the box that opens a list (for example the **Customers** row) does not allow its export. The export has its own row, or comes with the group or the section above it.
- **Code step vs signing in** — the export code is asked per export, on top of the admin's sign-in. Signing in with two-factor ([[account-cc2fa-email]]) does not skip it.
- **No export of the product catalogue** — products have no file export in the admin. The catalogue leaves through the Google Sheets app or an XML product feed: see [[products]].
- **CSV vs the API** — the [[admin-graphql-api]] runs the customers export and import with the same code step and the same file; [[json-api-v2]] reads records page by page with no code and no file.

## Where it applies

- [[customers-export]], [[customers-import]], [[virtual-wallet-customers]]
- [[orders-export]], [[orders-ordered-products-export]], [[orders-invoices-export]], [[orders-invoices-download]], [[orders-returns]]
- [[payment-providers-cloudcart-pay-transactions]], [[marketing-subscribers]], [[analytics-details]], [[apps-gdpr-acceptance]], [[settings-backups]]

## Related

- [[settings-staff-permissions-tree]] — the boxes named above.
- [[settings-staff]] — where a moderator's boxes are set.
- [[account-cc2fa]] — the authenticator app.
- [[customers-export-csv-schema]] — the customers file, with its metafield columns.
- [[settings-files]] — where queued export files are kept.

## Open Questions

- Whether CloudCart has the code step switched on in production, for all stores or for some: the code's default is off, and the value CloudCart set lives only in its platform settings (production database), with no migration or seeder for it. For one store, the screen answers it (the code window opens or not).
