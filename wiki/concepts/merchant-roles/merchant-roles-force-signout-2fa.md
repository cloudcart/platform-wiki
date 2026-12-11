---
type: concept
nav_path: "Concept → Merchant roles → Force sign out + 2FA"
aliases: ["Force sign out", "Mass logout", "sessionKeyGuard rotation", "Two-factor authentication admin", "Email two-factor", "Authenticator app TOTP", "2FA challenge create_moderator"]
tags: [access, security, 2fa, sessions, admin, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 2
---

> Part of [[merchant-roles]]. See the hub for the other aspects (owner, moderator, permissions tree, API access, notifications + audit, storefront contrast).

# Merchant roles — Force sign out + 2FA

## Definition

Two mechanisms protect admin sessions from credential leaks and unauthorised access:

1. **Force sign out** — an Owner-only button on [[settings-staff]] that mass-invalidates **every** admin session in one click. Immediate, audit-friendly. Deletes session records, invalidates the 2FA session layer, and signs the Owner out as a side effect.
2. **Two-factor authentication (2FA)** — per-admin-account verification on sensitive actions. Two channels: **email two-factor** (sent while CloudCart's platform switch is on) and **authenticator-app TOTP** (opt-in).

A third option — `sessionKeyGuard` rotation on [[settings-general-security-key]] — ends every admin session too, the rotating admin's own included.

## Scope

Covered: Force sign out, `sessionKeyGuard` rotation, what the admin does with a session it no longer recognises, the two 2FA channels and the actions that trigger a challenge. Not covered here:

- The 2FA setup UI (QR code scan, recovery codes) — see [[account-cc2fa]], [[account-cc2fa-email]], [[account-cc2fa-codes]].
- API-Key / PAT revocation (not affected by Force sign out) — see [[merchant-roles-api-access]].

## Contrasts

- **Force sign out vs `sessionKeyGuard` rotation** — both end admin sessions: Force sign out is Owner-only and immediate on [[settings-staff]]; the rotation on [[settings-general-security-key]] also signs out the admin who rotates the key.
- **Force sign out vs API-Key revocation** — Force sign out only kills human-facing browser sessions. It does **NOT** revoke API Keys or PAT Tokens — those are separate credentials with their own revocation surfaces ([[settings-api-keys]] / [[settings-pat-tokens]]). See [[merchant-roles-api-access]].
- **Email two-factor vs authenticator-app TOTP** — email two-factor follows a CloudCart platform switch, not a merchant setting. Authenticator-app TOTP is **opt-in** via the Configure button in the Edit modal; once configured, login defaults to the authenticator-app code (faster than email).
- **Fresh 2FA check vs every-action challenge** — once an admin passes a 2FA challenge in the current session, the 2FA check lets the next sensitive action consume the flag instead of triggering a new challenge.

## Where it applies

### Force sign out — Owner-only mass logout

The Owner clicks Force sign out on [[settings-staff]] header. The action:

- Deletes every admin session record from the store's session storage.
- Invalidates the 2FA session layer (every admin must re-pass 2FA on next login).
- Forces a page reload that signs the Owner out too — they re-enter the login flow on next click.

It fits a suspected credential leak, a Moderator leaving in a hurry, or a shared laptop.

**What Force sign out does NOT do:**

- Revoke API Keys or PAT Tokens. See [[merchant-roles-api-access]] — the merchant must walk each list and revoke individually.
- Change passwords. The Owner still has the same password after Force sign out; they just log back in.
- Affect storefront-customer sessions. Those are on a separate cookie / session mechanism — see [[customer]].

### `sessionKeyGuard` rotation — softer alternative

[[settings-general-security-key]] has a session-key-rotation action (`sessionKeyGuard`). After it, the admin no longer recognises any existing admin session. Effect:

- Existing sessions stop working on their next request, the rotating admin's own session included: their next request goes to the login screen.
- No "everyone is signed out right now" page-reload event.

### 2FA channels — email vs authenticator app

The platform supports two 2FA channels for each admin account:

- **Email two-factor** — codes sent to the admin's email on demand. Sent only while CloudCart's platform switch is on; the Edit modal's *"Email two factor authentication is active."* row shows regardless.
- **Authenticator-app TOTP** — the admin scans a QR code with Google Authenticator / Authy / 1Password / etc. Set up via the Configure button in the Edit modal. Once configured, login defaults to the authenticator-app code (faster than email).

The configuration screens live on [[account-cc2fa]], [[account-cc2fa-email]], [[account-cc2fa-codes]].

### Sensitive actions that trigger 2FA

Certain actions trigger an extra 2FA prompt above the standard login challenge:

- **Creating a Moderator** — action `create_moderator`. Where CloudCart's e-mail sign-in is on, the Owner passes a 2FA challenge (no code where it is off); a one-time hash is issued and the create endpoint verifies it. See [[merchant-roles-moderator]] for the full 3-gate Create flow.
- **Changing an admin's password** — typically gated by 2FA on the acting user's side if they have an authenticator app configured.

If the acting user has a fresh 2FA check (just passed a challenge in the current session), the gate is consumed and skipped for the immediately-following sensitive action.

### When a session is no longer recognised

However the session ended (Force sign out, a session-key rotation, a session that lapsed, or a browser that no longer sends its session cookie), the admin answers the next request the same way. Opening or reloading an admin page goes to the login screen (`admin.login`), and after signing in the admin is taken back to that page. A request that an open screen makes in the background is refused, usually with HTTP 401 and the text `handle unauthorized`; an error reading *Request failed with status code 401* on an admin screen is that refusal.

## Why this matters to the merchant

- Without an authenticator app on the Owner, the Moderator-create code comes by email.
- Force sign out leaves API Keys and PAT Tokens working; they are revoked on their own lists ([[merchant-roles-api-access]]).

## Related

- [[merchant-roles]] — hub.
- [[merchant-roles-owner]] — Force sign out is Owner-only.
- [[merchant-roles-moderator]] — Create / Edit flow's 2FA gates.
- [[merchant-roles-api-access]] — explicit note that Force sign out does NOT revoke API Keys / PATs.
- [[settings-staff]] — Force sign out button location (header).
- [[settings-general]] — `sessionKeyGuard` rotation under the Security box.
- [[account-cc2fa]] / [[account-cc2fa-email]] / [[account-cc2fa-codes]] — 2FA configuration screens.

## Open Questions

- ✅ Resolved: a `sessionKeyGuard` rotation also ends the session of the admin who rotates the key.
