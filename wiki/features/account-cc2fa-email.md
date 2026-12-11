---
type: feature
nav_path: "Account → Two-factor authentication → Email fallback"
route_name: admin.account.cc2fa-email.send
route_path: /admin/account/cc2fa-email
aliases: ["Email 2FA", "2FA Email", "Cc2fa email", "Email-based 2FA", "2FA code not arriving", "did not receive the login code", "verification code not received", "2FA email in spam", "cannot log in code not coming", "не получавам код за вход", "кодът за потвърждение не идва", "двуфакторен код по имейл", "как да ползвам приложение за кодове"]
tags: [account, security, 2fa, cc2factory, email-2fa]
plan_gates: []
created: 2026-05-22
updated: 2026-12-11
source_count: 4
---
# Two-factor authentication — Email fallback

## Purpose

The **Email 2FA** flow delivers the login code by e-mail instead of from an authenticator app ([[account-cc2fa]]). It is the channel used by an admin who has **not** set up an app.

Weaker security than authenticator-app 2FA (it is only as safe as the mailbox, and an e-mail can be delayed or filtered), but better than no 2FA.

> **It is not a rescue path for someone who already uses the app.** An account with an authenticator configured gets **no** e-mail code — see the first business rule below. Someone in that position who loses their device recovers with a [[account-cc2fa-codes|backup code]], which is why those must be saved at setup time.

## Where to find it

There is no button to request the code: it is e-mailed as soon as the person submits their address on [[admin-login]], and the code screen (**Confirm access**) opens. When the code has expired (60 minutes), loading the code screen again sends a new one. The route `admin.account.cc2fa-email.send` (GET `/admin/account/cc2fa-email/send`) is used by the store-creation flow on the CloudCart account to send a new owner into the store; it is not an option on the code screen.

## What the merchant can do here

### Receive the e-mailed code

1. The person types their e-mail on [[admin-login]] and submits it.
2. The code is generated and e-mailed to that address at once, and the code screen opens.
3. The person enters the code; a valid code completes the sign-in.

The code screen has no "send by e-mail" or "resend" button. A new code is sent when the person signs in again (**Exit**, then the e-mail again) or loads the code screen after the code expired.

### Setup / activate email-2FA fallback

Email-2FA is **platform-level**, not per-admin self-service. It is activated by the `2fa_email` functionality flag. When that flag is ON for the store:

- The login form **hides the password input** (it becomes email-only).
- Submitting the email automatically logs the merchant in temporarily and sends a 6-digit code to their registered email.
- The merchant is redirected to the email-2FA code-entry page (the platform code).
- On the [[account]] page, an extra row appears confirming Email-2FA is enabled (green checkmark + envelope icon).

The merchant cannot toggle email-2FA from the admin UI: CloudCart sets the flag, either for all stores at once or for a single store. It is switched on for all stores, so every admin without an authenticator app signs in with the e-mailed code.

### Code-entry page (what the merchant sees)

The code-entry page shows:

- Lock-icon header.
- Avatar + *"Signed in as `<email>`"* with **Exit** link → logout.
- **Envelope icon** centered.
- Page title: *"Two-factor authentication"*.
- Subtext: *"Your code expires at `<datetime>` `<timezone>`"* (rendered from `two_factor_expires_at` formatted in the store's date-time format).
- One **number input** for the 6-digit code (`name="code"`) — autocomplete off, spinner arrows hidden, displays as masked dots (`text-security: disc`).
- **Validate** button → `POST /admin/api/core/cc2fa-email/verify`.
- Footer hint: *"If you don't receive the code, check your spam folder."*

### What the merchant CANNOT do here
- Use email-2FA without a verified email address on the admin account.
- Use email-2FA if the merchant's email account is compromised — that defeats the purpose.

## Settings & fields

The available routes:
- `GET /account/cc2fa-email/send` — triggers email code dispatch.

## Business rules

### Configuring the authenticator app stops the email code entirely

The email channel is **not** a parallel path that keeps running. The platform generates and sends an email code **only for an account with no authenticator secret configured**; once the app is set up, no email code is produced at all and the app's 6-digit code is what satisfies the challenge.

This is the answer when the email code is the problem — not arriving, landing in spam, delayed, or going to a mailbox the person can no longer open. **The app generates its codes on the device, with no message to deliver**, so nothing about mail routing, filtering or delivery delay can affect it. Setting it up removes the dependency rather than working around it.

Setup is a one-off: **Configure** in the 2FA section, scan the QR with any authenticator (Google Authenticator, Authy, 1Password and the rest), enter the confirming code. Per person, not per store — see [[settings-staff-2fa]]. Save the [[account-cc2fa-codes|backup codes]] at the same time, since they are the way back in if the device is lost.

### Time-limited codes, one at a time

An email code is valid for **60 minutes** from the moment it is sent, in the browser and in the CloudCart Admin app alike (the app asks for the same code). The admin holds **one** code at a time: sending a new code replaces the earlier one, which is then no longer accepted.

### Wrong and expired codes

| Message | When |
|---|---|
| Code is invalid | The code does not match the one sent. |
| Code is expired | The code is older than 60 minutes. It does not count as a wrong code. |
| Too many wrong attempts. Try again in N minutes. / Прекалено много грешни опита. Опитайте отново след N минути. (or *N hours* / *N часа*) | After several wrong codes. Asking for a new code does not reset the count or end the wait ([[admin-login-wrong-code-wait]]). |

## Related

- [[account-cc2fa]] — main 2FA setup (authenticator-app).
- [[account-cc2fa-codes]] — backup codes.
- [[admin-login-wrong-code-wait]] — the wait after wrong codes.
- [[account]] — account hub.

## How it works (verified against backend)

### Email code is a 6-digit number, valid for 60 minutes

The email-code flow:

- The platform generates a random 6-digit number (between 100000 and 999999) and stores it on the admin record as `two_factor_code`.
- The code is valid for **60 minutes** (`two_factor_expires_at = now + 60 minutes`).
- The e-mail is prepared at the moment of the request, without waiting in the admin-notification queue, and handed to CloudCart's own mail service (never the store's [[apps-smtp|SMTP app]]), which sends it like the store's other mail.

When the merchant enters the code, the platform clears both `two_factor_code` and `two_factor_expires_at` — codes are single-use.

### Email 2FA is a fallback, not the primary mechanism

The code is generated only if the platform-side `2fa_email` feature flag is true. If the flag is OFF, no e-mailed code is asked: a person without an authenticator app signs in with e-mail and password only, and a person with one is asked the app's code ([[admin-login]]).

## Open questions
