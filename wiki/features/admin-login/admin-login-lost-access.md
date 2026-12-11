---
type: feature
nav_path: "Store address → /admin/login → lost access"
route_name: admin.login
route_path: /admin/login
aliases: ["Locked out of the admin", "Lost authenticator", "Lost phone 2FA", "No backup codes", "2FA reset", "Reset two-factor authentication", "Forgot password and lost phone", "Cannot log in to admin", "загубен телефон двуфакторно удостоверяване", "нямам кодове за възстановяване", "не мога да вляза в админ панела", "нулиране на двуфакторното удостоверяване"]
tags: [account, login, security, 2fa, recovery]
plan_gates: []
created: 2026-11-18
updated: 2026-12-11
source_count: 5
---
# Admin login — lost access

> Part of [[admin-login]]. See the hub for the sign-in page and what it asks for.

## Purpose

One place for the question "I cannot get into my admin": which way back in exists for each thing a person can lose (the password, the phone with the authenticator app, the restore codes, the mailbox), who can help from inside the store, and what only CloudCart can reset.

## Where to find it

Everything starts at `https://<store address>/admin/login`. The routes below use that page, the code screen that follows it, the CloudCart account at my.cloudcart.com, and [[settings-staff]].

## What the merchant can do here

| What is lost | Who | The way back in |
|---|---|---|
| The password | Owner or Moderator | **Forgot?** (**Забравена?**) on the sign-in page: a link to the e-mail of the staff record, valid 60 minutes ([[admin-login-password-reset]]). The authenticator or e-mailed code is still asked afterwards. |
| The phone with the authenticator app, restore codes at hand | Owner or Moderator | On the code screen choose **Login with Restore code** (**Вход с Код за възстановяване**) and type one unused code ([[account-cc2fa-codes]]). |
| The phone, and no restore codes | Owner | Enter the store from the CloudCart account: sign in at my.cloudcart.com and open the store from **My stores** (**Моите магазини**). |
| The phone, and no restore codes | Moderator | The Administrator deletes the Moderator's account and adds it again in [[settings-staff]]. The new account has no authenticator and no password; the access rights are ticked again ([[settings-staff-delete]], [[settings-staff-create-moderator]]). |
| The password and the phone together | Owner | The CloudCart account route above. It needs neither the store password nor the code. |
| The password and the phone together | Moderator | The delete-and-add-again route above, then **Forgot?** for the first password. |
| The e-mailed code does not arrive | Owner or Moderator | It goes to the e-mail of the staff record, is valid 60 minutes, and may sit in spam ([[account-cc2fa-email]]). An Administrator can correct a Moderator's e-mail in [[settings-staff]] with no code ([[settings-staff-edit-profile]]). |
| Nothing lost, but the screen says *"Too many wrong attempts. Try again in N minutes."* | Owner or Moderator | Wait the time the message shows, then type the right code. The app's code, the e-mailed code and the restore codes share one count, and a new e-mailed code does not end the wait ([[admin-login-wrong-code-wait]]). |
| The mailbox of the login e-mail | Moderator | The Administrator changes the e-mail on the Moderator's row. |
| The mailbox of the login e-mail | Owner | Enter from the CloudCart account, then change the Email on the owner's own row in [[settings-staff]]. |

### Putting the authenticator on a new phone

Once signed in by any of these routes, the person opens **Two-factor authentication** ([[account-cc2fa]], `/admin/account/cc2fa`). The page shows the QR code and the setup key of their existing setup again. Scanning it with the new phone and confirming one code makes the new phone produce the right codes. The restore codes stay the same.

## What the merchant cannot do here

- **Remove or switch off an authenticator**, their own or anyone else's. No screen in the admin does it. The Administrator has no reset for a Moderator's authenticator either; deleting the account and adding it again is the nearest way.
- **Get new restore codes.** The 12 codes are created once and are never renewed ([[account-cc2fa-codes]]).
- **Use the e-mailed code in place of a lost authenticator.** A person who has set up the app is never sent an e-mail code ([[account-cc2fa-email]]).
- **Use Forgot? to get past the second step.** The reset changes the password only.

## Settings & fields

None of its own. The controls are on [[admin-login]], [[admin-login-password-reset]], [[account-cc2fa]] and [[settings-staff]].

## Business rules

### A reset by CloudCart exists, and it covers the whole store

When none of the routes above is open (for example an owner without restore codes who also cannot sign in to the CloudCart account), CloudCart support can reset two-factor authentication. The reset the platform has is store-wide: it removes the authenticator setup and all restore codes of every staff record in the store, the owner's and each Moderator's. After it:

- Nobody in the store is asked for an app code until they set the app up again.
- Each person who wants the app back sets it up from the start: a new QR code, a new set of 12 restore codes. The old codes in the phone and the old restore codes stop working.
- Passwords and login e-mails are not changed.

### The CloudCart account is the owner's master key

The owner's routes above all rest on the CloudCart account ([[merchant]]): its e-mail and password are separate from the store's, and it opens every store the account owns. An owner who can sign in to that account can enter the store without the phone. The account's own password is reset at my.cloudcart.com, not in the store.

### A Moderator depends on the Administrator

A Moderator has no CloudCart-account route and no Google card. Whatever a Moderator loses beyond the password, the Administrator restores from [[settings-staff]]. Deleting and re-adding frees and takes the same staff seat, so no extra seat is needed.

### Save the restore codes at setup

Every route for a lost phone is slower than a restore code. The codes are shown right after the app is set up and can be downloaded, printed or copied at any time later from `/admin/account/cc2fa/codes`.

## Related

- [[admin-login]] — hub: the sign-in page.
- [[admin-login-password-reset]] — the Forgot? flow.
- [[account-cc2fa]] — the authenticator app.
- [[account-cc2fa-codes]] — restore codes.
- [[account-cc2fa-email]] — the e-mailed code.
- [[admin-login-wrong-code-wait]] — the wait after wrong codes.
- [[settings-staff-2fa]] — the 2FA section on a staff record.
- [[merchant]] — the CloudCart account.

## Open questions

- What exactly CloudCart support asks the owner to supply before a reset, and how long it takes. It is a support procedure, not something the platform's code states.
- Whether my.cloudcart.com still passes every owner into the store without the store's code: read in a copy of that service dated 6 October 2026.
