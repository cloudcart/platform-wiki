---
type: feature
nav_path: "Apps → N18 Audit"
route_name: apps.n18_audit.overview
route_path: /admin/apps/n18_audit, /admin/apps/n18_audit/list
aliases: ["N18 Audit", "N18 fiscal audit", "Naredba N18", "Регистър Наредба Н-18", "Алтернативен режим за неприсъствени плащания", "Н-18 одиторски файлове", "Alternative regime for absentee payments", "no enable disable button", "app has no active toggle"]
tags: [apps, administration, fiscal, audit, compliance, bulgaria]
plan_gates: []
created: 2026-05-22
updated: 2026-12-11
source_count: 3
---
# N18 Audit (Bulgarian fiscal-compliance register)

## Purpose

**N18 Audit** integration — Bulgaria-specific fiscal-compliance module that generates **monthly XML audit files** per Annex №38 of Ordinance H-18/2006 ("Наредба Н-18"). For merchants applying the **alternative regime for absentee payments** ("алтернативен ред за дистанционни плащания") under Bulgarian tax law.

It generates one XML file per reporting month from the store's **orders** (sales and reversals), in the `dec_audit.xsd` schema (Annex 38), Windows-1251; stores it for re-download; the merchant submits it to NAP through the NAP portal from the 1st to the 15th of the following month.

The merchant must first register their e-shop with NAP per Annex 33; NAP issues a unique e-shop number (UIN / `e_shop_n`) that the integration requires.

**This is NOT real-time fiscal-receipt reporting.** CloudCart does NOT auto-submit to NAP — it produces a monthly file the merchant uploads manually. Under this regime each sale gets CloudCart's sale-registration document (the order receipt, with its QR code) instead of a fiscal receipt — see [[orders-receipt]]. CloudCart has no integration that connects a Bulgarian fiscal device (cash register).

The app's Bulgarian title is **Алтернативен режим за неприсъствени плащания**. Once installed, its file list is also in the sidebar under **Orders** → **H-18 audit files** ([[admin-sidebar-navigation]]).

> **No on/off control — this app has no "active / inactive" state.** Once it is installed it simply works; there is no Enable / Disable button and no "Activate application" switch on its screen. So *"the app is disabled"* is never the explanation for it not working — check its settings instead, and use **Uninstall** to turn it off.
>
> What the merchant controls is the app's own settings (the NAP-assigned `uin` above all).

## Where to find it

Sidebar → Apps → install → **N18 Audit**. See [[apps-n18-audit-settings]] for configuration.

### Aspect pages

- [[apps-n18-audit-report-contents]] — which orders a month's file holds (sales, reversals, partial returns), where the document number comes from, and which month an order lands in.
- [[apps-n18-audit-generation]] — generating a month, the file list, downloading, backfilling and regenerating.
- [[apps-n18-audit-file-values]] — how the header, currency, amounts, payment-type codes and terminal / provider numbers are written.
- [[apps-n18-audit-regulation]] — Чл. 52о – 52у article by article, the dates of the text, and what the NAP registration form (Приложение № 33) asks for.

## What the merchant can do here

- Add a reporting period (single month) and generate its XML audit file.
- Download a generated XML (`apps.api.n18_audit.download` route).
- Delete a generated XML from CloudCart's storage (`apps.api.n18_audit.delete` route).
- Backfill any past month — generate one period at a time (no "earliest period" restriction).

### What the merchant CANNOT do here
- Auto-submit to NAP — submission to the NAP portal is always manual.
- Generate a period in real time — generation is queued; it usually takes a few minutes and may take several hours under load.
- Generate by day or week — the picker accepts whole months only.

## Settings & fields

App key: `n18_audit`. The only required setting is the NAP-assigned `uin`; the domain, the refund method for reversals and the per-provider **Virtual POS terminal number** and **Payment service provider ID** boxes (the `pos_n` and `proc_id` of the file; myPOS has a built-in provider ID, 700880) are optional — see [[apps-n18-audit-settings]].

Audit data is per `site_id`: each store has its own UIN and its own list of generated XML files.

## Business rules

### What enters the report, and in which month

Sales are orders that reached **paid / completed / fulfilled** in the month; reversals are already-sold orders that moved to a reversing status in the month, plus partial returns. Each order is reported once, in the month its status changed, not the month it was placed. Each sale's document number is the order's sale-registration document (receipt) number; an order without one stays out of the file. Amounts are in BGN before January 2026 and in EUR from then on. The full selection rules and the month attribution table are on [[apps-n18-audit-report-contents]]; amounts, payment-type codes and the header on [[apps-n18-audit-file-values]].

### Bulgarian-specific

Only relevant for Bulgarian-operating merchants. Other countries have their own regulations (e.g., Romania's e-Factura via [[apps-smart-bill]], Hungary's Online Számla via [[apps-szamlazz]]).

### Receipts, invoicing and plan

The receipt that supplies each document number is issued only while this app is installed, and has no plan-feature gate of its own ([[orders-receipt-eligibility]]). It is the active invoicing provider's receipt: the platform's own, or Számlázz.hu's when that app is the provider ([[settings-invoicing-activation-modes]]). No separate invoicing app is needed for the file.

### Uninstall and reinstall

Uninstall has no confirmation step. It deletes the app's settings (UIN, store address, return method, terminal numbers, provider IDs); a reinstall starts with empty settings. The generated files and the per-order month stamps are store data and stay, so the file list and the "reported once" rule come back on reinstall. While the app is not installed, no new receipts are issued, so orders paid in that time have no document number and stay out of any file generated later.

### B2B-only stores

The Annex 38 file belongs to the alternative regime for absentee payments; whether a B2B-only merchant is under it depends on their NAP registration. The app is opt-in.

### Permission

Standard apps permission scope.

## Related

- [[apps]] — App Store.
- [[apps-n18-audit-settings]] — settings sub-page.
- [[apps-n18-audit-report-contents]] — what the monthly file contains.
- [[apps-n18-audit-generation]] — generating and downloading the file.
- [[apps-n18-audit-regulation]] — the regulation article by article.
- [[ccpay-onboarding-nra-declaration]] — CloudCart Pay's payment details for the separate Electronic Store Declaration (Appendix №33).
- [[orders-receipt]] — the sale-registration document that supplies each document number.
- [[settings-invoicing]] — invoicing provider configuration.
- [[apps-szamlazz]] — Hungarian counterpart with similar NAV reporting.
- [[online-sales-without-cash-register]] — the Наредба Н-18 regime where the courier issues the fiscal receipt for COD online orders (no merchant cash register).
- **Regulation source** — Наредба № Н-18/2006, Глава седма "г" "Алтернативен режим" (consolidated, лекс.бг): https://lex.bg/laws/ldoc/2135540645
- **NRA portal page** — *Алтернативен режим за регистриране и отчитане на продажбите*: https://nra.bg/wps/portal/nra/fiskalni-ustroystva-supto-i-e-magazini/page.turgovia-v-internet-i-e-magazini/page.lternativen-rejim-za-registrirane-i-otchitane-na-prodajbite
- **Legal text and schema** — [`naredba-n18-alt-rezhim.txt`](../resources/naredba-n18-alt-rezhim.txt) (Чл. 52о–52у, Приложения 33 и 38), [`dec_audit.xsd`](../resources/dec_audit.xsd), [`dec_audit-sample.xml`](../resources/dec_audit-sample.xml), [`dec_audit-schema-cheatsheet.md`](../resources/dec_audit-schema-cheatsheet.md).

## How it works (verified against backend)

### Regulatory context

The app implements the monthly file of **Чл. 52т, ал. 2** of Наредба № Н-18 (Глава седма "г", Чл. 52о – 52у, Приложения № 33 and № 38). Each article, the dates of the text and the registration form's contents are on [[apps-n18-audit-regulation]].

## Open questions

(none — questions about merchant-facing behaviour have been resolved against backend)
