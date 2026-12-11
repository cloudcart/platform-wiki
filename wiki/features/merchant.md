---
type: feature
nav_path: "Merchant"
route_name: merchant
route_path: /admin/merchant
aliases: ["Merchant profile", "Account holder", "Billing contact", "Please confirm the change with two-factor authentication", "To confirm the changes to your merchant profile", "За да потвърдите промените в профила на търговеца"]
tags: [base, merchant, owner-only]
plan_gates: []
created: 2026-05-21
updated: 2026-12-11
source_count: 2
---
# Merchant

## Purpose

The **Merchant** screen shows the personal contact details and invoicing identity of the human person who owns the CloudCart account — first name, last name, email, phone, country, language — alongside the invoicing entity (company name, VAT ID, etc.) and the current default payment method tied to the account for monthly platform billing. It is distinct from [[settings-staff]] (per-store admin users), distinct from [[settings-general]] (store-wide settings), and distinct from [[account]] (the currently-signed-in admin's profile). The Merchant record is the CloudCart-platform-level identity that owns one or more stores.

## Where to find it

Profile menu (name at the bottom of the left menu) → Merchant profile. URL: `/admin/merchant`.

## What the merchant can do here

- Edit the account holder's first name, last name, email, phone, country, and language, and confirm the save with two-factor authentication (below).
- View and edit the invoicing identity CloudCart bills: the **Invoice details** card of the **current store** — its pencil (or **Add invoice details**) opens the form in place and **Confirm** saves it ([[billing-invoicing]]); each store has its own.
- See the default stored payment method and whether the invoicing record is flagged invalid.

## Settings & fields

| Field | What it does | Notes |
|-------|--------------|-------|
| First name | Account holder's given name. | Plain text. |
| Last name | Account holder's family name. | Plain text. |
| Email | Account holder's primary contact email. | Used for platform notices. CloudCart's invoice emails go to the Email of the **Invoice details** card, which falls back to this address when it is empty ([[billing-invoicing]]). |
| Phone | Account holder's contact number. | Plain text. |
| Country | Account holder's country. | ISO country code; affects available payment methods. |
| Language | The account holder's language for CloudCart's own messages, such as billing notices. The admin panel's language is the store-wide **Admin Panel Language** ([[settings-general-language]]). | Drop-down of supported locales. |

The profile fields sit in the **Profile details** card of the page **Merchant profile**. There is no password field: the save is confirmed with a code instead.

| Message | When |
|---|---|
| First name is required / Last name is required / Email is required / Phone is required / Country is required / Language is required | The field is empty. |
| Email is not valid email address | The e-mail is not a valid address. |
| Email is already taken | Another CloudCart account uses this e-mail. |
| Phone is not valid | The phone is not in international form: `+`, the country code, then 6–12 digits. |
| The confirmation has expired. Please confirm again. | The confirmation was already used or has expired; the code window opens again. |

## Business rules

### Saving asks for a two-factor code

Saving the **Profile details** opens the **Two-factor authentication** window before anything is saved, the same window that confirms adding a Moderator and a domain transfer. The **Invoice details** card keeps its own **Confirm** and does not open this window ([[billing-invoicing]]). Which code the window asks for:

- **Owner with an authenticator app** ([[account-cc2fa]]): types the app's 6-digit code and presses **Verify**.
- **Owner without an app**: a code is e-mailed to the admin e-mail of the owner's staff record. The e-mail says *"To confirm the changes to your merchant profile, please enter the code provided above."* (*"За да потвърдите промените в профила на търговеца, въведете кода, посочен по-горе."*). The window shows when the code expires and links to setting up the app ([[account-cc2fa-email]]).
- In a store where CloudCart's e-mail sign-in is off, the window does not open and the save goes ahead without a code.

One confirmation covers **one** successful save. When the save is refused for a field (an empty name, a bad phone), the confirmation is kept and the corrected save goes through without a new code. The next change after a successful save asks for a new code. The confirmation replaced the earlier **Current password** field.

### Owner-only — moderators have no access

**Only the store owner can view or edit the Merchant record.** Staff/moderators — regardless of their [[settings-staff]] permissions — are blocked (they get a "forbidden" response) and the Merchant entry is hidden from their account area. This gate is binary and **cannot be delegated** through the [[settings-staff]] permission tree (there is no permission row for it): owner vs everyone else.

### The Merchant is the platform-level account, not a store admin

A CloudCart Merchant can own multiple stores. Editing the Merchant updates the account that owns the **current** store, and the change reaches platform-level (account) communications. This is distinct from [[settings-staff]] (per-store admin users), [[settings-general]] (store-wide settings), and [[account]] (the signed-in admin's own profile).

### The owner under the Terms of Use

The Terms of Use treat as a store's owner the holder of the payment card that pays its plan (§5.8, §6.1). Only one card can be linked to an account, so paying for different stores with different cards needs separate accounts (§6.2). See [[terms-of-use-account-support]].

## Related

- [[terms-of-use-account-support]] — the Terms' rules on the owner, the card and support.
- [[account]] — the signed-in admin's own profile (a moderator's profile is not the account owner).
- [[account-cc2fa]] / [[account-cc2fa-email]] — the authenticator app and the e-mailed code that confirm a save.
- [[settings-staff]] — per-store admin users & permissions.
- [[settings-general]] — store-wide settings.
- [[account-plan]] — the subscription plan billed to this merchant account.
- [[details-billing]] — billing transactions for the account.
- [[contracts]] — long-term-agreement surface for accounts on a negotiated contract.

## Open questions

_None._
