---
type: feature
nav_path: "Customers → Export customers → Trigger & 2FA"
route_name: admin.core.export
route_path: /admin/api/core/export-import/export_customers
aliases: ["Export customers button", "Customer export 2FA", "Export 2FA modal", "Two-factor export gate", "Експорт на клиенти — 2FA"]
tags: [customers, export, 2fa, trigger]
plan_gates: ["customer_export"]
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[customers-export]]. See the hub for the other aspects (filter scope, sync vs async, CSV schema, plan & permissions).

# Export customers — trigger & 2FA

## Purpose

This aspect covers **how the merchant launches a customer export and the two-factor authentication gate that guards every export**. The Export customers action is not a sidebar page — it is a header button on the Customers list. While CloudCart's e-mail sign-in switch (`2fa_email`) is on, clicking it opens a code window before any data leaves the store.

## Where to find it

Sidebar → **Customers** → **Export customers** button in the page header (top-right, next to **Import** and **+ Add customer**).

The button is in the header of the Customers list at `/admin/customers`; it opens the 2FA modal and sends the export with the list's current filters. **Import** beside it is a working button too.

## What the merchant can do here

### Trigger an export

- Click the **Export customers** button in the Customers list header.
- A **Two-factor authentication** window opens before the export runs, for every export, also repeated ones in the same session.
- Enter the code from the authenticator app (valid 2 minutes) when the admin has one set up ([[account-cc2fa]]). Otherwise the window e-mails a code to the admin's own address (valid 60 minutes); nothing has to be set up for that.
- When that switch is off, there is no window: the click runs the export at once. The code window of exports, imports and the other protected actions follows the same `2fa_email` switch as the e-mailed sign-in code ([[admin-login]]); CloudCart sets it for all stores or for one, and it is not a store setting. Whether it is on for a store shows on the screen, as the window opens or not. See [[csv-exports]].
- On a valid code, the export runs against the current filter state (see [[customers-export-filter-scope]]) and either downloads directly or is queued (see [[customers-export-sync-vs-async]]).

### What the merchant CANNOT do here

- Skip the 2FA modal while the two-factor step is on — there is no "remember this device" or "skip for 5 minutes" option.
- Reuse a previous code — each export creates a new authentication task.
- Run the export without the export permission: the code is refused with *"Not enough permissions granted"* ([[customers-export-plan-permissions]]).

## Settings & fields

### 2FA gate

| Field | Value |
|-------|-------|
| **Authentication code** | 6-digit numeric code, required |
| **Authentication type** | `cc2fa` (authenticator app) OR `cc2fa_email` (email fallback) |
| **TOTP code expiry** | 2 minutes |
| **Email code expiry** | 60 minutes |
| **Modal title** | *"Two-factor authentication"* |

The modal shows the signed-in admin's avatar and email plus the help text *"Open your two-factor authenticator (TOTP) app or browser extension to view your authentication code."* (or the email equivalent when on email-2FA).

## Business rules

The same export runs through the Admin GraphQL API: see [[customers-export-plan-permissions]].

### Every export needs a fresh 2FA code

While the two-factor step is on, each click on **Export customers** opens the 2FA modal — there is no "remember this device" or "skip 2FA for 5 minutes" option. The platform creates a new authentication task each time, valid for 2 minutes (authenticator) or 60 minutes (email). After the code is verified and the export starts, the task is marked verified and cannot be reused.

### Which code the admin gets

An admin with an authenticator app set up enters the code from the app. Any other admin gets the code by e-mail at their own address, so no setup is needed to export. Wrong codes answer *"OTP Code is invalid or expired"* (app) or *"Code is invalid"* (e-mail); a code past its time answers *"Code is expired"*.

### The permission is checked with the code

The export also needs the export permission ([[customers-export-plan-permissions]]). Without it the window answers *"Not enough permissions granted"*. Since 3 November 2026 this check runs also when the switch is off.

### Each export is recorded

Each export opens a verification record for the admin, marked verified once the code is accepted, so a code is used once. The export itself modifies no customer record and fires no webhook — see [[customers-export-plan-permissions]] for the full side-effect list.

## Related

- [[customers-export]] — hub.
- [[customers]] — the parent list page that hosts the **Export customers** button.
- [[account-cc2fa]] — authenticator-app 2FA setup; required to authorise exports.
- [[account-cc2fa-email]] — email fallback for 2FA; required if the merchant has no authenticator app.
- [[settings-staff]] — moderator permission grants (the button shows to everyone; the export is refused without the grant).
- [[csv-exports]] — the same code step on the other exports.

## Open questions

(All resolved.)
