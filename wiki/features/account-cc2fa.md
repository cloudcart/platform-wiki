---
type: feature
nav_path: "Account → Two-factor authentication"
route_name: cc2fa.qr
route_path: /admin/account/cc2fa
aliases: ["2FA", "Two-factor authentication", "Cc2fa", "TOTP", "Authenticator app", "Google Authenticator", "Confirm access", "Login with OTP Code", "Двуфакторно удостоверяване", "Двуфакторна автентикация", "Потвърдете достъпа", "Вход с OTP код", "Валидиране", "приложение за кодове"]
tags: [account, security, 2fa, cc2factory, authentication]
plan_gates: []
created: 2026-05-21
updated: 2026-12-11
source_count: 8
---
# Two-factor authentication

## Purpose

Lets a person who works in the admin (the Administrator or a Moderator) tie an **authenticator app** on their phone to their own staff record. From then on every sign-in to this store asks for the app's current 6-digit code after the first step. Any standard authenticator works: Google Authenticator, 1Password, Authy, Microsoft Authenticator.

The other second step, a code sent by e-mail, is not set up by the merchant: see [[account-cc2fa-email]].

## Where to find it

`https://<store address>/admin/account/cc2fa`. The usual way in: **Settings → Staff →** your own row **→ Two-factor authentication → Configure**, which opens the same setup in a window ([[settings-staff-2fa]]). The breadcrumb reads "Profile → Two-factor authentication". The restore codes are the next page, [[account-cc2fa-codes]].

## What the merchant can do here

### Set the app up

The card is headed **Setup two-factor authenticator app**.

1. **STEP 1: Scan the QR code** with the app. The link **setup key** under the code shows the key as text, for typing it into the app; **QR Code** switches back. On a phone-width screen the step reads **STEP 1: Enter the code in an authenticator app** and shows the key with a copy button, since a phone cannot scan its own screen.
2. **STEP 2: Verify the code from the app.** Type the 6-digit code the app shows and press **Validate** (or Enter).
3. The page moves on to the restore codes ([[account-cc2fa-codes]]). Save them before pressing **Finish**.

A wrong code shows *"The 'One Time Password' typed was wrong."*; an empty field shows *"One Time Password cannot be empty."*

### Add the same setup to another phone

For a person whose app is already set up, this page shows **the same QR code and setup key again**. Scanning it with a new phone and confirming one code makes that phone produce the right codes too. Nothing is replaced: the old phone keeps working and the restore codes stay the same.

## What the merchant cannot do here

- **Switch two-factor authentication off, or remove the app**, once it is set up. The page has no such control, and no other screen has one. The way a setup is removed is a reset by CloudCart ([[admin-login-lost-access]]).
- **Get a new key.** The key stays the same for the life of the setup.
- **Turn it on for someone else, or require it for all staff.** Each person sets it up on their own record; the Administrator cannot force, see the key of, or reset a Moderator's setup.

## Settings & fields

| Element | What it is |
|---|---|
| QR code | The setup for this person and this store. The app lists it under the store's address and the person's login e-mail. |
| **setup key** / **QR Code** link | Switches between the key as text and the QR code. |
| Code field + **Validate** | Confirms that the app produces the right code. |
| *Learn more about enabling 2FA* | Link to the CloudCart help article. |

Codes are 6 digits and change every 30 seconds. The platform accepts the current code, the one before it and the one after it, so a phone clock that is up to 30 seconds off still works. A phone whose clock is further off produces codes that are refused: set the phone's time to automatic.

## Business rules

### Per person and per store

The setup belongs to one staff record in one store. A person with records in two stores sets it up in each. There is no store-wide setting that requires it. One authenticator app can hold several such setups, one entry each.

### What changes at sign-in

After the first step of [[admin-login]] a person with the app is asked for the app's code. Where CloudCart's e-mail sign-in is on, the app replaces the e-mailed code entirely: a person with the app is never sent an e-mail code ([[account-cc2fa-email]]).

The code is asked once per sign-in and holds until the person signs out. **Force sign out** in [[settings-staff]] signs everyone out, so everyone passes it again ([[settings-staff-force-signout]]).

### The code screen at sign-in

| Element | English | Bulgarian |
|---|---|---|
| Title | Confirm access | Потвърдете достъпа |
| Who is signing in | Signed in as: `<e-mail>` | Влезли сте като: |
| Leave | Exit (not translated) | Exit |
| Heading | Two-factor authentication | Двуфакторно удостоверяване |
| Button | Validate | Валидиране |
| Hint | Open your two-factor authenticator (TOTP) app or browser extension to view your authentication code. | Отворете приложението си за двуфакторно удостоверяване (TOTP) или разширение на браузъра, за да видите кода си за удостоверяване. |
| Switch to a restore code | Login with Restore code | Вход с Код за възстановяване |
| Its field | Restore code | Код за възстановяване |
| Switch back | Login with OTP Code | Вход с OTP код |

| Message | Bulgarian | When |
|---|---|---|
| The 'One Time Password' typed was wrong. | Въведената 'Еднократна парола' е грешна. | The app code is wrong or too old. |
| One Time Password cannot be empty. | Еднократната парола не може да бъде празна. | The field is empty. |
| This restore code does not exist | Този код за възстановяване не съществува | The restore code is not one of this person's. |
| That restore code is already used | Този код за възстановяване вече е използван | Each restore code works once. |
| Too many wrong attempts. Try again in N minutes. (or *N hours*) | Прекалено много грешни опита. Опитайте отново след N минути. | After several wrong codes; the app's code and the restore codes share one count ([[admin-login-wrong-code-wait]]). |

The screen has no "send me an e-mail instead" option.

### Codes before sensitive actions

Adding a Moderator, saving the Merchant profile ([[merchant]]), and the exports and imports that use the same window, open a code window (**Two-factor authentication**, button **Verify**) only in stores where CloudCart's e-mail sign-in is on. There a person with the app types the app's code, and a person without it gets a code by e-mail. In a store where it is off, the window does not open and the action runs without a code.

### The legacy change-password dialog

**Change your password** on the Admin profile page ([[account]]) asks a person with the app for the app's code before it shows the password fields.

## Related

- [[admin-login]] — the sign-in page and what it asks for.
- [[admin-login-lost-access]] — lost phone: a restore code replaces the app once; with no codes left, the routes back in and the reset by CloudCart.
- [[admin-login-wrong-code-wait]] — the wait after wrong codes.
- [[account-cc2fa-codes]] — restore codes.
- [[account-cc2fa-email]] — the e-mailed code.
- [[settings-staff-2fa]] — the 2FA section on the staff record.
- [[account]] — account hub.

## Open questions

- Bulgarian labels of the setup page (**Setup two-factor authenticator app**, **STEP 1 / STEP 2**, **setup key**) are not in the code: the admin's translations are loaded from outside it.
