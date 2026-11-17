---
type: feature
nav_path: "Settings → Domains → Transfer to another registrar"
route_name: domains.settings
route_path: /admin/settings/domains
aliases: ["Transfer two-factor confirmation", "Who can transfer a domain", "Domain transfer owner only", "Transfer code e-mailed confirmation", "The confirmation has expired", "Moderator cannot transfer domain", "Потвърждение на трансфер на домейн", "За да потвърдите прехвърлянето на домейн към друг регистратор"]
tags: [settings, domains, namecom, registrar, transfer, owner-only, 2fa]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 2
---

> Part of [[settings-domains]]; an aspect of [[settings-domains-transfer-out]].

# Domains — transfer out: who can do it and the two-factor confirmation

## Purpose

Who may move a CloudCart-bought domain to another registrar (the store owner only) and how the owner confirms it with two-factor authentication: an authenticator app, or a code e-mailed to the admin e-mail; one confirmation releases the transfer code once.

## Where to find it

Settings → Domains → the card of a CloudCart-bought domain → **Registered through CloudCart** strip → **Transfer to another registrar** → **Unlock and get transfer code** / **Get transfer code** → the **Two-factor authentication** dialog. Address: `/admin/settings/domains`.

## What the merchant can do here

- As the store owner, confirm the transfer with the 6-digit code from the authenticator app, or the code e-mailed when no app is set up.
- Confirm again for every **Get transfer code**.

## Settings & fields

The **Two-factor authentication** dialog's fields and messages are in the table on [[settings-domains-transfer-out]].

## Business rules

### Who can do it

Only the **store owner**, and only for a domain bought through CloudCart's **Buy a domain** flow. A domain the merchant brought from another registrar was never registered here and needs no transfer from CloudCart; its registrar is the merchant's own. A Moderator with the Domains permission sees the **Transfer pending** badge but not the action. No staff permission unlocks the two-factor confirmation for this action either: it is refused to everyone but the owner.

### How the owner confirms it

The transfer is confirmed with the owner's **two-factor authentication**, the same dialog that guards adding a moderator and restoring a backup. It replaced the earlier password step.

- **Owner with an authenticator app** set up on [[account-cc2fa]]: types the 6-digit code from the app (*"Open your two-factor authenticator (TOTP) app or browser extension to view your authentication code."*).
- **Owner without an authenticator app** (also an owner who signs in with Google or Facebook and never set a password): a code is e-mailed to their admin e-mail. The e-mail says *"To confirm the transfer of a domain to another registrar, please enter the code provided above."* / *"За да потвърдите прехвърлянето на домейн към друг регистратор, въведете кода, посочен по-горе."* The dialog shows when the code expires and suggests setting up an authenticator app ([[account-cc2fa-email]]).
- On a store where CloudCart has not switched on the e-mailed-code check (a platform switch held outside the code, verify), the dialog does not appear and the button goes straight to the code. The action stays owner-only either way.

One confirmation releases the code **once**. Every **Get transfer code** needs a fresh confirmation; an old or already used one is refused with *"The confirmation has expired. Please confirm again."*

## Related

- [[settings-domains]] — hub.
- [[settings-domains-transfer-out]] — the transfer window and its fields.
- [[settings-domains-transfer-out-process]] — what blocks a transfer and what happens after the code is issued.
- [[account-cc2fa]] / [[account-cc2fa-email]] — the owner's authenticator app and the e-mailed code.
- [[merchant-roles]] — owner vs Moderator.

## Open questions

- Whether the e-mailed-code check is switched on for every store in production (verify); where it is off, the transfer needs no code.
