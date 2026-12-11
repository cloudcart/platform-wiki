---
type: feature
nav_path: "Apps → N18 Audit → Settings"
route_name: apps.n18_audit.settings
route_path: /admin/apps/n18_audit/settings
aliases: ["N18 Audit Settings", "Naredba N-18 settings", "NAP fiscal config", "Virtual POS terminal number", "Payment service provider ID", "proc_id", "pos_n", "Идентификатор на доставчика на платежни услуги", "Номер на виртуален ПОС терминал", "УИН", "Интернет адрес на магазина според това, което сте подали към НАП", "Начин на връщане на сумата"]
tags: [apps, administration, n18-audit, fiscal, compliance, bulgaria, settings]
plan_gates: []
created: 2026-05-21
updated: 2026-12-11
source_count: 4
---
# N18 Audit → Settings

## Purpose

The **Settings** tab is where the merchant configures their **N-18 Annex 38 (Bulgarian monthly audit XML)** integration — enters the NAP-assigned UIN (unique e-shop number), configures the store domain that appears in the XML, and maps payment providers to NAP payment-service-provider identifier types. See [[apps-n18-audit]] for the full feature set.

## Where to find it

Sidebar → Apps → N18 Audit → **Settings tab**. Route: `/admin/apps/n18_audit/settings`.

## What the merchant can do here

The **Settings** tab has three boxes. English labels are as in the admin's code; the Bulgarian strings the app carries in its own code are **УИН** (UIN), **Интернет адрес на магазина според това, което сте подали към НАП** (store address), **Начин на връщане на сумата** (return method: **По платежна сметка** / **По карта** / **В брой** / **Друг**) and **Идентификатор на доставчика на платежни услуги** (provider ID). The labels of the tabs and the other boxes come from the admin's translations.

| Box / field | What it does |
|---|---|
| **N18 audit settings** → **Internet address of the store according to what you submitted to the NRA** | The `domain_name` of the file. Until the tab is first saved, the box shows the store's primary address, and saving stores the shown value; from then on the box keeps it, and a later change of the primary domain does not change it. Only while nothing is stored does a generation take the primary address of that moment. A file already generated keeps the address it was written with. |
| **N18 audit settings** → **UIN** | The NAP-issued e-shop number (`e_shop_n`). Required. |
| **N18 audit settings** → **How to return the amount** | **By bank** / **By credit/debit card** / **Cash** / **Other**: the `r_paym` written on every reversal. |
| **Virtual POS terminal number** (until 2026-11-13 titled **Terminal ID**) | One field per active payment provider whose NAP type (`n18_type`) is 2 or 4, labelled with the provider's name. A type-2 provider whose own settings hold a terminal ID shows it pre-filled and locked. The value feeds `pos_n` (see below). |
| **Payment service provider ID** | One field per the same providers: the identifier of the payment service provider, written to `proc_id`. Left empty, the field shows as a hint the value the file will use instead (see below). |

### What the merchant CANNOT do here
- Choose a payment provider's NAP payment type: `n18_type` is set by CloudCart on each provider and is not editable.
- Submit the file to NAP, or report in real time: the app only builds monthly XML files.
- Get the file in another format: it is XML only (Windows-1251), with no PDF or table view.

## Settings & fields

Per [[apps-n18-audit]]: app key is `n18_audit`.

## Business rules

### Who can open the files

Anyone with the admin's **apps** permission can open the app, its settings and its file list, so an accountant can be given a staff account with that permission ([[settings-staff]]); otherwise the merchant downloads the XML and passes it on.

### Through the Admin GraphQL API

An agent can list, download, create and delete audit files (`n18AuditFiles`, `n18AuditFileDownload`, `createN18AuditFile`, `deleteN18AuditFile`). The settings cannot be read there: the shared app-settings query answers *"Administration app not found: n18_audit"*. The UIN, the return method, the terminal numbers and the provider IDs are seen only on this tab.

### No fiscal-device settings

There are no fiscal-device, operator or real-time reporting fields. Each sale's document number is the order receipt's number — see [[apps-n18-audit-report-contents]].

### Values with no box here

The company registration number (`eik`) comes from the invoicing company details ([[settings-invoicing-issuer-block]]); the app asks for it in a **Company data** panel before the first generation ([[apps-n18-audit-generation]]). The e-shop type (`e_shop_type`) is always 1, the own-domain indicator ([[apps-n18-audit-file-values]]).

### Where `pos_n`, `trans_n` and `proc_id` come from

How the terminal number, the transaction number and the provider ID of each sale are filled from these boxes, the gateway and CloudCart's built-in identifiers is on [[apps-n18-audit-file-values]].

## Related

- [[apps-n18-audit]] — hub.
- [[apps-n18-audit-file-values]] — how the file's values are filled.
- [[apps-szamlazz]] — Hungarian counterpart (Online Számla).
- [[apps-smart-bill]] — Romanian counterpart (e-Factura).
- [[orders]] — orders that trigger reporting.
- **Regulation source** — Наредба № Н-18/2006, Глава седма "г" "Алтернативен режим" (consolidated, лекс.бг): https://lex.bg/laws/ldoc/2135540645
- **NRA portal page** — *Алтернативен режим за регистриране и отчитане на продажбите*: https://nra.bg/wps/portal/nra/fiskalni-ustroystva-supto-i-e-magazini/page.turgovia-v-internet-i-e-magazini/page.lternativen-rejim-za-registrirane-i-otchitane-na-prodajbite
- **Focused legal text** — [`wiki/resources/naredba-n18-alt-rezhim.txt`](../resources/naredba-n18-alt-rezhim.txt) (Чл. 52о–52у + Приложения 33 и 38, grep-friendly); grep `^Чл\. 52т\.` for the file-submission obligation, `^Приложение № 38` for the audit-file schema description, `^Приложение № 33` for the e-shop registration form.
- **XML schema + sample** — [`wiki/resources/dec_audit.xsd`](../resources/dec_audit.xsd), [`dec_audit.utf8.xsd`](../resources/dec_audit.utf8.xsd), [`dec_audit-sample.xml`](../resources/dec_audit-sample.xml), [`dec_audit-schema-cheatsheet.md`](../resources/dec_audit-schema-cheatsheet.md).

## How it works (verified against backend)

### Actual required setting: UIN only

ONLY `uin` is required (and only when `active = 1`). Everything else is optional:
- `uin` — NAP-assigned unique e-shop number (required).
- `domain` — defaults to the store's primary host URL. Placeholder hints `https://example.com`.
- `return_pay_type` — dropdown: how to return the amount (1 = By bank / 2 = By credit/debit card / 3 = Cash / 4 = Other). Selected value goes into the refund entries of the generated XML.
- `payment` / `payment_four` — the terminal numbers and the provider IDs, per provider (table above).

### Two-tab UI: Settings + List

The N18 Audit Settings view extends the standard app-settings layout with one extra tab — **List** — pointing at the generated-XML list (route `apps.n18_audit.list`). Save behaviour: after the merchant saves the Settings form, the platform pushes them straight to the List tab. The active-switch is hidden (`:show-active-button="false"`) — activation happens implicitly when `uin` is set and the merchant saves.

### NAP registration is prerequisite, not in-app

The merchant must register their e-shop with NAP via Annex 33 BEFORE installing this app. NAP issues the UIN — there's no in-app NAP registration workflow. What the form asks for (the e-shop's name and domain, the merchant's data, platform or own e-shop) is on [[apps-n18-audit-regulation]]; the filing itself is done in NAP's information system. For CloudCart Pay, the payment details Annex 33 asks for (provider, Merchant ID, virtual POS ID, receiving account) are on the **NRA declaration information** card ([[ccpay-onboarding-nra-declaration]]); for another provider they come from that provider.

### No sandbox / test mode

There is no test mode. Generating a file submits nothing to NAP (the merchant uploads it), so files for past periods can be generated freely to check them.

## Open questions

(none — the providers' `n18_type` question is on [[apps-n18-audit-file-values]])
