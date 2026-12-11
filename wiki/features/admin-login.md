---
type: feature
nav_path: "Store address → /admin/login"
route_name: admin.login
route_path: /admin/login
aliases: ["Admin login", "Admin sign-in page", "Store login", "Log in to the admin panel", "Login with Google", "Remember me", "Вход към магазина", "Вход в Моя магазин", "Вход с Google", "Запамети", "Забравена?", "вход в админ панела", "не мога да вляза в админ панела"]
tags: [account, login, sign-in, security, 2fa]
plan_gates: []
created: 2026-11-18
updated: 2026-12-11
source_count: 4
---
# Admin login

## Purpose

The sign-in page of a store's admin panel. The Administrator (owner) and every Moderator sign in here with the e-mail of their own staff record in that store. The page also starts the password reset and the Google sign-in, and decides which second step follows.

## Where to find it

The store's own address followed by `/admin/login`, for example `https://<store address>/admin/login`. **Logout** in the profile menu of the admin returns here.

## Sub-pages (in this cluster)

- [[admin-login-password-reset]] — **Forgot?**: the reset e-mail, its link, the new-password form, what follows it.
- [[admin-login-lost-access]] — the way back in for each case: lost password, lost phone, no backup codes, both lost, and what only CloudCart can reset.
- [[admin-login-wrong-code-wait]] — the wait after wrong codes at the second step: one count for the app, e-mailed and restore codes, and the message *"Too many wrong attempts. Try again in N minutes."*
- [[admin-login-session]] — how long a sign-in lasts, what **Remember me** keeps, when the second step is asked again, what ends a sign-in.

## What the merchant can do here

- Sign in with e-mail and password, or with e-mail only where CloudCart's e-mail sign-in is on for the store.
- Tick **Remember me** (**Запамети**) so the browser keeps the sign-in.
- Open **Forgot?** (**Забравена?**) to set a new password by e-mail.
- Use **Login with Google** (**Вход с Google**).

## What the merchant cannot do here

- Sign in with Facebook: the page has a Google button only.
- Sign in with the e-mail of the CloudCart account when the staff record in this store holds a different address.

## Settings & fields

The page title is **Store login** (**Вход към магазина**). Beside the form the page shows the latest release note of the platform.

| Control | Bulgarian | What it does |
|---|---|---|
| **Email** | Email (the label is not translated) | The e-mail of the person's staff record in this store, as shown in [[settings-staff]]. |
| **Password** | Password (not translated) | The password of that staff record. Not shown when e-mail sign-in is on. |
| **Remember me** | Запамети | Keeps the sign-in in this browser. Not shown when e-mail sign-in is on. |
| **Forgot?** | Забравена? | Opens the password reset ([[admin-login-password-reset]]). Not shown when e-mail sign-in is on. |
| **Log me in to My store** | Вход в Моя магазин | Submits the form. |
| **Login with Google** | Вход с Google | Sign-in with a connected Google account. |

### Messages

| Message | Bulgarian | When |
|---|---|---|
| All fields are required | Всички полета са задължителни | A field is empty. |
| Invalid login credentials | Данните за вход са невалидни | No staff record has this e-mail, or the password is wrong. The message is the same for both. |
| Too many requests. Please try again in a couple of minutes | Твърде много заявки. Моля, опитайте отново след няколко минути | More than 10 sign-in attempts within a minute. |

## Business rules

### Two forms of the page: with a password, or e-mail only

CloudCart keeps an e-mail sign-in switch (`2fa_email`). CloudCart sets it, either for all stores at once or for a single store; the merchant cannot change it. The page itself shows its state:

- **Off:** Email, Password, Remember me and Forgot? are shown.
- **On:** only Email is shown. The person types the address, and the code that proves it is them comes next.

### What is asked after the button

| E-mail sign-in | The person has set up an authenticator app | Asked for |
|---|---|---|
| Off | No | E-mail and password. Nothing more. |
| Off | Yes | E-mail and password, then the app's 6-digit code ([[account-cc2fa]]). |
| On | No | E-mail, then a 6-digit code sent to that address ([[account-cc2fa-email]]). |
| On | Yes | E-mail, then the app's code. No e-mail is sent. |

The e-mailed code is sent as soon as the address is submitted. The second step is passed once per sign-in and holds until that sign-in ends; a sign-in made again by **Remember me** asks it again ([[admin-login-session]]).

Wrong codes at the second step are counted, and after a few of them the screen makes the person wait before the next try ([[admin-login-wrong-code-wait]]). That count is separate from the limit on the sign-in form above.

### Which e-mail and which password count

The e-mail is the one on the person's own staff record in this store. The owner's record is the row **Edit admin** in [[settings-staff]]; it is a different record from the CloudCart account on the [[merchant]] screen, and the two addresses can differ.

The password is the staff record's own. A staff record with no password of its own accepts the password of the CloudCart account registered with the same e-mail address.

The CloudCart Admin app finds the stores by the CloudCart account's e-mail, then uses the staff record with that e-mail ([[mobile-admin-app-sign-in]]).

A newly added Moderator has no password. Their first sign-in is through **Forgot?**, or with the e-mailed code where e-mail sign-in is on ([[settings-staff-create-moderator]]).

### Login with Google

The button signs a person in when their Google account is connected to their staff record: the Google card on the owner's own row in [[settings-staff]] ([[settings-staff-edit-profile]]). A Google account linked with the CloudCart account owning the store is tied to the owner's record on its first use here. Any other Google account returns the person to this page, with no message.


### Entering from the CloudCart account

An owner signed in to their CloudCart account at my.cloudcart.com opens the store from **My stores** (**Моите магазини**) and arrives signed in as the owner, with no password and no code. The link is single-use and lasts 30 seconds: a used one gives *"This login code is expired or has already been used"* (**Този код за вход е изтекъл или вече е бил използван**), an older one *"This login code is no longer valid"* (**Този код за вход вече не е валиден**). Opening the store from the list again gives a fresh link.

### The password reset does not remove the second step

After a new password is saved the person is signed in, and the second-step code is still asked ([[admin-login-password-reset]]).

## Related

- [[account-cc2fa]] — the authenticator app and its challenge screen.
- [[account-cc2fa-email]] — the e-mailed code and its screen.
- [[account-cc2fa-codes]] — restore codes.
- [[settings-staff]] — the staff records whose e-mails sign in here.
- [[merchant]] — the CloudCart account.
- [[mobile-admin-app-sign-in]] — the CloudCart Admin app.
- [[account]] — the admin's own profile.

## Open questions

- Which language the page is shown in for a person who is not signed in yet.
