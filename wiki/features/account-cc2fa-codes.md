---
type: feature
nav_path: "Account → Two-factor authentication → Backup codes"
route_name: cc2fa.qr.codes
route_path: /admin/account/cc2fa/codes
aliases: ["2FA codes", "Backup codes", "Recovery codes", "Restore codes", "Two-factor recovery codes", "Login with Restore code", "Вход с Код за възстановяване"]
tags: [account, security, 2fa, backup-codes, recovery]
plan_gates: []
created: 2026-05-21
updated: 2026-12-11
source_count: 5
---
# Two-factor authentication — restore codes

## Purpose

The **Two-factor recovery codes** page lists the restore codes of a person who has set up the authenticator app ([[account-cc2fa]]). A restore code replaces the app's 6-digit code once, at sign-in, when the phone is not at hand.

## Where to find it

`https://<store address>/admin/account/cc2fa/codes`. It opens by itself right after the app is set up (the step after **Validate**), and can be opened again at any time while the app is set up. Without a set-up app the page shows no codes.

## What the merchant can do here

- See all 12 codes. A code already used stays in the list, in red and struck through.
- Keep them: **Download** (a CSV file `cc2fa.csv` with each code and whether it was used), **Print**, or **Copy** (all codes to the clipboard).
- **Finish**, shown after one of the three actions, goes to the dashboard.
- At sign-in, use one: on the code screen, **Login with Restore code** (**Вход с Код за възстановяване**), then type or paste one unused code.

## What the merchant cannot do here

- **Get new codes.** There is no regenerate action, here or anywhere in the admin. A person has 12 codes for the life of their setup: each used code stays used, and the list is never topped up or replaced.
- **Use a code twice.** A used code is refused with *"That restore code is already used"*; a code that is not in the person's list with *"This restore code does not exist"*.
- **Use another person's codes.** Each person (the Administrator, each Moderator) has their own 12 codes, valid only for their own sign-in in this store.

The only way to a new set is a reset of two-factor authentication by CloudCart, which removes the setup and all codes of every person in the store; whoever sets the app up again then gets 12 new codes ([[admin-login-lost-access]]).

## Settings & fields

| Element | What it is |
|---|---|
| **Recovery codes** list | 12 codes, two columns. Used ones in red, struck through. |
| **Download** | CSV file `cc2fa.csv`: the code and Yes / No for used. |
| **Print** | Opens the browser's print dialog with the codes. |
| **Copy** | Copies all codes, one per line. Toast *"The text has been successfully copied to the clipboard"*. |
| **Finish** | Appears after Download, Print or Copy; opens the dashboard. |

The page's own warning: the codes are the last resort for getting in when the phone is lost; whoever cannot find them loses access to the account.

## Business rules

### Twelve codes, created once

The 12 codes are created when the app is first confirmed. Using a code marks it used; nothing creates a replacement. A person who has used most of them should treat the rest as the last ones.

### Code format

Two blocks of 10 random letters and digits joined by a hyphen (`XXXXXXXXXX-XXXXXXXXXX`), mixed upper and lower case. Copying and pasting the code avoids mistyping.

### A code is an alternative to the app, not a way to remove it

Signing in with a code passes the second step for that sign-in only. The app stays set up and is asked for at the next sign-in. Putting the setup on a new phone: [[account-cc2fa]].

### Wrong restore codes count with the app's codes

A wrong restore code and a wrong app code add to the same count. After several wrong codes the screen answers *"Too many wrong attempts. Try again in N minutes."* and checks no code, restore code included, until the wait is over ([[admin-login-wrong-code-wait]]).

## Related

- [[account-cc2fa]] — the authenticator app and the code screen at sign-in.
- [[admin-login-wrong-code-wait]] — the wait after wrong codes.
- [[admin-login-lost-access]] — the way back in when the phone, the codes or both are lost.
- [[account]] — account hub.

## Open questions

- Whether a restore code is accepted in different letter case than shown depends on the database comparison, not on the application code.
- Bulgarian labels not in the code: *Two-factor recovery codes*, *Recovery codes*, *Download*, *Print*, *Copy*, *Finish*.
