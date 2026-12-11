---
type: feature
nav_path: "Store address → /admin/login → the code screen"
route_name: admin.login
route_path: /admin/login
aliases: ["Too many wrong attempts", "Too many wrong attempts. Try again in", "Wrong 2FA code wait", "Locked after wrong codes", "2FA code locked", "Cannot enter code wait minutes", "Прекалено много грешни опита", "Прекалено много грешни опита. Опитайте отново след", "грешен код изчакване", "блокиран след грешни кодове"]
tags: [account, login, security, 2fa]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---
# Admin login — the wait after wrong codes

> Part of [[admin-login]]. See the hub for the sign-in page and what it asks for.

## Purpose

What happens when a person types wrong codes at the second step of the admin sign-in: after a few wrong codes the screen makes them wait before the next try, and the message says how long. This page covers which codes count, what clears the count, and the exact message.

## Where to find it

On the code screens of the sign-in, after `https://<store address>/admin/login`: the authenticator-app screen **Confirm access** ([[account-cc2fa]]), its **Login with Restore code** form ([[account-cc2fa-codes]]), and the screen for the code sent by e-mail ([[account-cc2fa-email]]). The message appears under the code field.

## What the merchant can do here

- Type the code again once the wait in the message has passed.
- Use a different code type on the same screen (the app's code or a restore code). It shares the same count and the same wait, so it is accepted only once the wait is over.

## Settings & fields

None. The wait is the same for every store and cannot be changed in the admin.

### Messages

| Message | Bulgarian | When |
|---|---|---|
| Too many wrong attempts. Try again in N minutes. | Прекалено много грешни опита. Опитайте отново след N минути. | A wrong code has started a wait shorter than an hour, or a code was typed while such a wait runs. |
| Too many wrong attempts. Try again in N hours. | Прекалено много грешни опита. Опитайте отново след N часа. | The same, for a wait of an hour or more. The hours are rounded up. |

Before the wait starts, a wrong code gives the screen's usual message: *"The 'One Time Password' typed was wrong."* for the app, *"Code is invalid"* for the e-mailed code, and the restore-code messages listed on [[account-cc2fa]].

## Business rules

### How the wait grows

The first wrong codes cost nothing. From then on every wrong code makes the person wait before the next try, and each further wrong code makes the wait longer, from a few minutes up to a whole day. The message always shows the time still left, so typing again early only repeats the message with a shorter number.

### While the wait runs, no code is checked

A code typed during the wait is not compared at all: the screen answers with the wait message, even when the code is right. The first try after the wait is checked normally.

### One count for every kind of code

The authenticator app's code, the e-mailed code and the restore codes share **one** count. A wrong app code followed by a wrong restore code is two wrong codes. Asking for a new e-mailed code does not reset the count or end the wait.

### A right code clears the count

A correct code signs the person in and starts the count again from zero. An e-mailed code that has expired is refused with *"Code is expired"* and does not count as a wrong code.

### Per person, per store

The count belongs to one staff record in one store. Other people in the same store are not affected, and the same person signing in to another store has a separate count there.

## Related

- [[admin-login]] — hub: the sign-in page.
- [[admin-login-lost-access]] — every way back in when something is lost.
- [[account-cc2fa]] — the authenticator app and its code screen.
- [[account-cc2fa-email]] — the e-mailed code.
- [[account-cc2fa-codes]] — restore codes.

## Open questions

- Whether CloudCart support can end a running wait for a person before it is over. The code has no control for it in the admin.
