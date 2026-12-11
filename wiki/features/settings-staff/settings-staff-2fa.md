---
type: feature
nav_path: "Settings → Staff → Two-factor authentication"
route_name: staff.settings
route_path: /admin/settings/staff
aliases: ["Staff 2FA", "Two-factor authentication", "Authenticator app", "QR setup", "TOTP", "Email 2FA"]
tags: [settings, staff, 2fa, security, authenticator]
plan_gates: ["administrators"]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[settings-staff]]. See the hub for the other aspects (roles & list, create, edit, permissions, delete, force sign out).

# Staff — two-factor authentication

## Purpose

Documents the **Two-factor authentication** section on the Edit modal: the email channel (a status row, not a toggle), the configurable authenticator-app channel (TOTP via QR code), the nested QR Setup modal.

## Where to find it

Sidebar → Settings → **Staff** → click **your own row** → **Two-factor authentication** section on the Edit modal (second section, below Profile Summary).

This section is **Edit-only** and **own-account-only** — it does not appear in the Create modal or on someone else's row, because setup always acts on the signed-in admin.

## What the merchant can do here

- See the row *Email two factor authentication is active*. The modal shows it on every account; whether an e-mailed code is actually asked follows CloudCart's e-mail sign-in switch ([[admin-login]]).
- Open the QR Setup modal via **Configure** to enable authenticator-app TOTP on your account.
- Scan the QR with Google Authenticator / Authy / 1Password / etc., enter the 6-digit confirmation code.

## Settings & fields

### Two-factor authentication section (Edit modal)

| Row | Content | Type |
|-----|---------|------|
| **Email two factor authentication is active** | Indicator with a green check badge, shown on every account in this modal | Status indicator (not a toggle); the e-mailed code itself follows CloudCart's e-mail sign-in switch |
| **Use authenticator app for faster login** | Laptop-mobile icon + **Configure** button | Action — opens nested QR Setup modal |

### QR Setup nested modal

Opened by the **Configure** button. Implementation: a `b-modal` nested inside the Edit modal, size `xl`, no footer.

| Element | Content |
|---------|---------|
| **Title** | *"Two-factor authentication"* |
| **Body** | A `QrSetup` component (shared) — displays a QR code generated server-side; the merchant scans it with Google Authenticator / Authy / 1Password / etc. and enters the 6-digit confirmation code. On verify, the merchant gets a success toast: *"Two-factor authentication setup completed"*. |
| **Close** | Standard X / Cancel — discards if not yet verified. |

This modal is OPENED from within the Edit modal. When open, the parent Edit modal's backdrop is locked (`no-close-on-backdrop`).

## Business rules

### The email channel follows a platform switch

Email codes, at sign-in and for 2FA-protected actions, are sent only while CloudCart's email sign-in switch (`2fa_email`) is on. CloudCart sets it for all stores or per store, and it is on for all stores; the merchant cannot change it. The "Email two factor authentication is active" row shows on your own Edit modal whatever the switch.

**But it stops being used once the authenticator app is configured.** The platform only generates and sends an email code for a staff member who has **no** authenticator secret; with one configured, no email is produced at all and the app's code is what satisfies the challenge. The two channels do not run side by side — see [[account-cc2fa-email]].

### Authenticator-app 2FA is set up by each person on their own account

The configurable bit is the **authenticator-app 2FA**:

1. The staff member opens the Edit modal for their own row.
2. Clicks **Configure** on the "Use authenticator app for faster login" row.
3. Scans the QR in their authenticator app.
4. Enters the 6-digit confirmation code.
5. The secret is saved on the staff record.

From then on, the user can use the app for faster 2FA (no email round-trip).

### Create flow — separate gate

Creating a new moderator has its own gate: the `create_moderator` 2FA action on the [[settings-staff-create-moderator]] Add button. The code window opens only where CloudCart's e-mail sign-in is on; where it is off, the one-time hash is issued without a code ([[account-cc2fa]]). The create endpoint always requires a valid one-time hash.

### Force sign out is owner-only and uses a different mechanism

The **Force sign out** button on the page header is owner-only and wipes admin sessions server-side — it asks for no code, but does require owner privileges. See [[settings-staff-force-signout]].

### The authenticator app is per-staff, not per-store

Each staff member configures their own authenticator-app secret independently. A moderator with an authenticator app configured will be prompted for the 6-digit code; one without it will get the email channel instead. No screen removes a configured authenticator: a person keeps the app's code once it is set up ([[account-cc2fa]]); a Moderator who lost it is deleted and added again by the owner ([[admin-login-lost-access]]).

### Verification code character lengths

| Channel | Code length |
|---|---|
| Authenticator app (TOTP) | 6 digits |
| Email channel | 6 digits |

## Related

- [[settings-staff]] — hub.
- [[settings-staff-create-moderator]] — the `create_moderator` 2FA gate at moderator creation.
- [[settings-staff-edit-profile]] — where the 2FA section appears.
- [[account-cc2fa]] — generic Cc2FaAction modal mechanics and the 2FA check.
- [[settings-admin-notifications]] — `two_factor_action` email is emitted by the admin-notification system when email-channel verification is required.

## Open questions

None.
