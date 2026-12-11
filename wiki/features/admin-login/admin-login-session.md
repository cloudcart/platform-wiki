---
type: feature
nav_path: "Store address → /admin/login"
route_name: admin.login
route_path: /admin/login
aliases: ["Admin session length", "How long does the admin sign-in last", "Admin signed out automatically", "Remember me admin", "Remember me 2FA", "Does Remember me skip the code", "Admin logged out after", "Запамети", "колко време остава вписан", "изписва ме от админа", "сесия на админ панела"]
tags: [account, login, sign-in, security, 2fa, sessions]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---
# Admin login — how long a sign-in lasts

> Part of [[admin-login]]. See the hub for the sign-in page and what it asks for.

## Purpose

How long a person stays signed in to the admin panel after [[admin-login]], what **Remember me** (**Запамети**) adds, when the second step (the authenticator code or the e-mailed code) is asked again, and which events end a sign-in. The same rules apply to the Administrator (owner) and to every Moderator.

## Where to find it

There is no screen for it: the behaviour follows the sign-in at `https://<store address>/admin/login`. The events that end a sign-in early are on their own screens: **Logout** in the profile menu, **Force sign out** on [[settings-staff-force-signout]], and the security-key rotation on [[settings-general-security-key]].

## What the merchant can do here

- Stay signed in by using the admin: the sign-in lasts as long as the browser is active in the admin at least once every 7 days.
- Tick **Remember me** on the password form so the browser signs the person back in after the 7 days have passed.
- End the sign-in at any time with **Logout**.

## What the merchant cannot do here

- Change the length of an admin sign-in: it is the same for every store and there is no setting for it.

## Settings & fields

| Item | Value |
|---|---|
| Sign-in without activity | Ends after 7 days with no request to the admin. Each visit starts the 7 days again. Closing the browser does not end it. |
| **Remember me** (**Запамети**) | Shown only on the password form (the store's e-mail sign-in is off, see [[admin-login]]). Keeps the browser recognised for 400 days. |
| E-mailed code | Valid for 60 minutes. When it has expired, the code screen sends a new code on its next load ([[account-cc2fa-email]]). |
| Authenticator code | Asked once per sign-in ([[account-cc2fa]]). |

## Business rules

### The second step belongs to one sign-in

The second step is passed once and then holds until that sign-in ends. It is not stored on the browser. When the 7 days without activity pass and **Remember me** signs the person back in, the store treats it as a new sign-in and asks the authenticator code again before any admin page opens.

### What ends a sign-in

- **Logout** in the profile menu.
- 7 days with no activity in the admin.
- **Force sign out** by the owner ([[settings-staff-force-signout]]): every open admin sign-in in the store, the owner's included. A browser that holds **Remember me** signs back in afterwards, as a new sign-in with its own second step.
- The security-key rotation ([[settings-general-security-key]]): every admin sign-in and every remembered browser.
- A change of the store's primary domain: the sign-in is kept per address, so the admin reloads on the new address and asks for a sign-in there ([[domain-relationships]]).

### Browsers and addresses

The sign-in is kept in the browser that made it, for the address it was made on.

- Clearing the browser's cookies ends it; the next visit starts at the sign-in page.
- A private window, another browser or another device starts its own sign-in, with its own second step.
- A sign-in on the store's `cloudcart.net` address does not carry over to its custom domain, and the other way round.

## Related

- [[admin-login]] — hub: the sign-in page and the second step it asks for.
- [[admin-login-wrong-code-wait]] — the wait after wrong codes.
- [[account-cc2fa]] — the authenticator app.
- [[account-cc2fa-email]] — the e-mailed code.
- [[settings-staff-force-signout]] — sign everyone out.
- [[settings-general-security-key]] — rotate the admin security key.
- [[domain-relationships]] — why a primary-domain change signs the admin out.

## Open questions

- None.
