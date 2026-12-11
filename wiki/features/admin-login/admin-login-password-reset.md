---
type: feature
nav_path: "Store address → /admin/login → Forgot?"
route_name: admin.password.reset
route_path: /admin/password/reset
aliases: ["Forgot password admin", "Admin password reset", "Password restore", "Restore my password", "Reset link admin", "Възстановяване на парола", "Възстанови парола", "Забравена?", "Нова парола", "Повтори нова парола", "Промени парола", "забравена парола за админ панела"]
tags: [account, login, password, reset, security]
plan_gates: []
created: 2026-11-18
updated: 2026-11-18
source_count: 3
---
# Admin login — password reset

> Part of [[admin-login]]. See the hub for the sign-in page itself and for the other recovery routes.

## Purpose

Lets an Administrator or a Moderator set a new password for their staff record in one store, through a link sent to that record's e-mail address.

## Where to find it

`https://<store address>/admin/login` → **Forgot?** (**Забравена?**). The link is on the sign-in page only while the page asks for a password; where CloudCart's e-mail sign-in is on, the page has no password and no **Forgot?** ([[admin-login]]).

## What the merchant can do here

- Ask for a reset link for the e-mail of their own staff record.
- Open the link and type a new password twice.
- Set a first password this way: a Moderator who was just added has none.

## What the merchant cannot do here

- Reset the password of the CloudCart account (the sign-in at my.cloudcart.com). That account has its own password and its own reset; this page changes the password of the staff record in this store only.
- Remove or bypass the authenticator app: see the last business rule.

## Settings & fields

### Step 1 — ask for the link

Screen title **Password restore** (**Възстановяване на парола**).

| Control | Bulgarian | What it does |
|---|---|---|
| **Email** | Email (the label is not translated) | The e-mail of the staff record. |
| **Restore my password** | Възстанови парола | Sends the link. |

| Message | Bulgarian | When |
|---|---|---|
| An email with a password reset link has been sent. The link is valid till `<date and time>`. | Имейлът е изпратен успешно и линкът е активен до `<дата и час>` | A staff record with this e-mail exists. |
| There are no administrators with this email address. | Не съществува администратор с този имейл | No staff record in this store has this e-mail. |
| Email is required | Имейлът е задължителен | The field is empty. |
| Email is invalid | Невалиден имейл | Not an e-mail address. |
| Too many requests. Please try again in a couple of minutes | Твърде много заявки. Моля, опитайте отново след няколко минути | More than 5 requests within a minute. |

### Step 2 — the link and the new password

The link opens the form **Password restore** with two fields and one button:

| Control | Bulgarian |
|---|---|
| **New password** | Нова парола |
| **Repeat new password** | Повтори нова парола |
| **Change password** | Промени парола |

| Message | Bulgarian | When |
|---|---|---|
| New password is required | Новата парола е задължителна | The first field is empty. |
| Repeat new password is required | Повторение на новата парола е задължително | The second field is empty. |
| The two passwords mismatch | Паролите не съвпадат | The two fields differ. |
| Restore password code has expired | Кодът е изтекъл | The link is older than 60 minutes. |
| Restore password code is invalid | Кодът е невалиден | The link is damaged, or a newer one replaced it. |

The form sets no minimum length and no required characters: any non-empty password typed the same twice is accepted.

## Business rules

### Who gets the e-mail

The link goes to the e-mail of the staff record that asked for it, never to the store e-mail of [[settings-general]] and never to the owner on behalf of a Moderator. The message is the admin notification `admin_account_password_reset` ([[merchant-roles-notifications-audit]]).

### The link is valid 60 minutes, and a new request cancels the previous link

The success message shows the exact time until which the link works. Asking again makes only the newest link valid.

### The e-mail is not sent while admin notifications are off

This e-mail follows the switches on [[settings-admin-notifications]]. When **Send notifications to administrators** is off, or the password-reset notification itself is off, the page still shows the success message, but no e-mail leaves. A person who never receives the link, with the address correct and nothing in spam, should have an Administrator check those two switches. Whoever is locked out and cannot reach that screen can enter another way ([[admin-login-lost-access]]).

### The page tells whether an address has a staff record

An unknown address gets *"There are no administrators with this email address."* That is the answer when a person types the e-mail of their CloudCart account or of the store instead of the one on their staff record: the right address is the one shown for them in [[settings-staff]].

### Owner and Moderator use the same flow

There is one reset for everyone with a staff record. It does not matter whether the record ever had a password.

### After the new password: signed in, but the second step still applies

Saving the new password signs the person in. What follows is the same as after a normal sign-in ([[admin-login]]):

- A person with an authenticator app is asked for the app's code ([[account-cc2fa]]).
- Where e-mail sign-in is on and the person has no app, a code is e-mailed and asked ([[account-cc2fa-email]]).
- Otherwise the person is in.

The reset changes the password and nothing else. The authenticator setup and the restore codes ([[account-cc2fa-codes]]) stay exactly as they were, and no further e-mail is sent once the password is saved.

## Related

- [[admin-login]] — hub: the sign-in page.
- [[merchant-roles-notifications-audit]] — the four staff-account e-mails and their recipients.
- [[settings-admin-notifications]] — the switches this e-mail follows.
- [[settings-staff-edit-profile]] — where an Administrator corrects a Moderator's e-mail.
- [[account]] — **Change your password** for a person who is signed in.

## Open questions

None.
