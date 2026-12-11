---
type: feature
nav_path: "Apps → N18 Audit"
route_name: apps.n18_audit.overview
route_path: /admin/apps/n18_audit
aliases: ["Наредба Н-18 алтернативен режим", "Чл. 52о", "Чл. 52с", "Чл. 52т", "Приложение № 33", "Приложение № 38", "N18 regulation", "alternative regime articles", "NAP e-shop registration content"]
tags: [apps, administration, fiscal, audit, compliance, bulgaria, regulation]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---

> Part of [[apps-n18-audit]].

# N18 Audit — the regulation behind the app (Наредба Н-18, Чл. 52о – 52у)

## Purpose

What the alternative regime of Наредба № Н-18 says, article by article, and which part of it the N18 Audit app and the store's receipts correspond to. The text is taken from the regulation extract kept with the wiki ([`naredba-n18-alt-rezhim.txt`](../../resources/naredba-n18-alt-rezhim.txt)); it describes the law, and whether a merchant falls under the regime is a matter for the merchant and their accountant.

## Where to find it

The app is at Sidebar → Apps → **N18 Audit** (`/admin/apps/n18_audit`). The regulation is published on lex.bg (https://lex.bg/laws/ldoc/2135540645) and described on the NRA portal page *Алтернативен режим за регистриране и отчитане на продажбите*.

## What the merchant can do here

- Read which article each part of the app answers to.
- See what the e-shop registration form (Приложение № 33) asks for, before registering the e-shop with NAP and entering the UIN on [[apps-n18-audit-settings]].

## Settings & fields

No fields; the app's settings are on [[apps-n18-audit-settings]].

## Business rules

### Dates and status of the text

The regime is **Глава седма "г"** of **Наредба № Н-18 от 13 декември 2006 г.** Its articles Чл. 52о – 52у were added by **ДВ бр. 8 от 2020 г.** and amended by **ДВ бр. 68 от 2020 г.** (in force from **31.07.2020**). The extract follows the consolidated text as of **ДВ бр. 42 от 23 май 2025 г.** (extracted 2026-06-08).

### The articles

- **Чл. 52о** — instead of a fiscal receipt, a sale paid by **absentee payment with a credit or debit card** is registered with a **document for registering the sale**. Its minimum content: name, number and date of the document (a 10-digit number, ascending by 1 for each sale, unique); the merchant's data (for a company: name, EIK, registered address, e-mail or phone); the unique order number; the financial transaction's reference number; goods, tax group, quantity, unit price, total and payment method; and a QR code per Приложение № 18а. When an invoice holding the same data is issued, the document may refer to it or be left out. The document is sent to the customer electronically when the card payment is made. In CloudCart this is the order receipt ([[orders-receipt]]), and its number is the file's document number ([[apps-n18-audit-report-contents]]).
- **Чл. 52п** — the regime applies only when card payments are received on payment accounts held by the merchant, at a bank or payment service provider in the EU (or a jurisdiction exchanging tax information with Bulgaria), linked to the virtual POS; a provider's own account may receive them first if the money is then transferred to the merchant's account.
- **Чл. 52р** — for each e-shop the merchant declares the payment methods offered, the payment service providers with a virtual-POS contract, the payment accounts receiving the money, compliance with Чл. 52с, and the virtual POS numbers. For CloudCart Pay these details are on [[ccpay-onboarding-nra-declaration]].
- **Чл. 52с** — the e-shop software must generate a **unique number for each order** and meet points 2, 3 and 7 of Приложение № 29. When the software's interface is not in Bulgarian, the merchant provides a Bulgarian translation on request; during an inspection the merchant gives the revenue authority full access to the admin panel, its settings and its reports. In the audit file each order's number (`ord_n`) is the CloudCart order number.
- **Чл. 52т** — before selling, the merchant registers the e-shop in NAP's information system under **Приложение № 33** and receives a unique number (the **UIN**); every calendar month the merchant submits the standardized audit file of **Приложение № 38** with the orders delivered in the month, by the 15th of the following month, electronically. The N18 Audit app builds that file ([[apps-n18-audit-generation]]).
- **Чл. 52у** — a merchant who stops meeting any requirement of Чл. 52о – 52т loses the right to this regime, and the revenue authority may remove the e-shop from its list until the requirements are met.

### What the registration form (Приложение № 33) asks for

1. The e-shop's name.
2. The e-shop's **domain name**.
3. The merchant's data (company: EIK, name, registered address, business address, e-mail, phone; individual: names, addresses, e-mail, phone).
4. How the sales are made: **4.1** through an online platform (its name, web address, operator, the seller's name on it and a link to the seller's page), or **4.2** through an own or rented e-shop (the domain owner, where the site is hosted and by whom, who maintains it, and the name of the e-shop software).

The payment items of Чл. 52р are declared with it. The audit file's own header carries the e-shop type as a separate value; what CloudCart writes there is on [[apps-n18-audit-file-values]].

## Related

- [[apps-n18-audit]] — hub.
- [[apps-n18-audit-settings]] — the UIN and the address as registered with NAP.
- [[apps-n18-audit-report-contents]] — what the monthly file contains.
- [[orders-receipt]] — the document for registering the sale.
- [[ccpay-onboarding-nra-declaration]] — CloudCart Pay's payment details for the declaration.
- [[online-sales-without-cash-register]] — the separate rule for cash on delivery, where the courier issues the fiscal receipt.

## Open questions

(none)
