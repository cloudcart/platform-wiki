---
type: feature
nav_path: "Admin profile"
route_name: account
route_path: /admin/account
aliases: ["Admin profile", "Account", "Профил на администратора", "Профил"]
tags: [account, hub]
plan_gates: []
created: 2026-05-21
updated: 2026-12-11
source_count: 6
---
# Admin profile

## Purpose

Hub for everything tied to **the currently signed-in admin's personal account**. From here the merchant can:

- Edit their **profile** (name, email, avatar, address, phone).
- **Change their password** (modal accessed via the profile screen).
- Enable / configure **two-factor authentication** (TOTP via [[account-cc2fa]]) and its **backup codes** ([[account-cc2fa-codes]]) and see the e-mailed sign-in code ([[account-cc2fa-email]]), which is used only by people without the app.
- **Connect / disconnect social accounts** (Google, Facebook).
- See the store's **disk-storage usage** progress bar (shared with [[settings-files]]).
- For the **store owner** editing another admin: the permissions checkboxes (the same tree as [[settings-staff]]).

The profile menu (the name at the bottom of the left menu) does not open this page: its **Staff management** entry opens [[settings-staff]], or, for a Moderator without the Staff permission, the same Edit window for their own record.

The same profile menu also holds **Appearance** (**Външен вид**): the light / dark / system colour theme of the admin, chosen per browser by every Owner and Moderator. See [[admin-appearance]].

## Where to find it

- The own-profile page lives at `/admin/account/profile`: typed in, or through the **Profile** breadcrumb of the two-factor setup and backup-code pages ([[account-cc2fa]]).
- The store owner editing another staff member opens `/admin/account/profile/{admin_id}` from the [[settings-staff]] list.

On the page, **Change your password** (top-right) opens the password modal and **Two-factor authentication → Configure** opens [[account-cc2fa]].

## What the merchant can do here

### Edit own profile (self)

Visible sections of `/admin/account/profile`, in order:

#### Header strip

- **Avatar circle** — clicking opens the file picker; on success the top-bar avatar refreshes too.
- **Display name** — first + last name, else the username, else the e-mail.
- **Change your password** button → opens the password-change modal (see below).
- **Save** button → a confirmation dialog (*"All settings will be applied"*, «Всички настройки ще бъдат подновени»), then the form is saved. Saving asks for **no** two-factor code, also when the Email (the sign-in address) is changed; only the password modal can ask for one.
- **Storage progress bar** — green bar at the top showing `used / total` from the store's disk quota; matches the indicator on [[settings-files]].
- **Hire an expert** (owner-only) — direct link to [[services]] for purchasing CloudCart professional services.

#### Connect social accounts

Two cards: **Google** and **Facebook**. On this page they show for whoever opens it, a Moderator included; the Staff screens of the profile menu show the Google card on the Owner's record only ([[staff-member-profile-fields]]). Each one shows:

- If NOT connected: a `Connect with Google` / `Connect with Facebook` button.
- If connected: shows the linked account's avatar + name + email; clicking the card disconnects it.

#### Two-factor authentication block

Status indicators inline on the profile:

- **Email 2FA** row (*"Email two factor authentication is active"*) — visible when the platform-level `2fa_email` switch is ON (it is on for all stores) AND the person has NOT set up an authenticator app. The Edit modal of [[settings-staff]] shows the same text on one's own record without these two conditions ([[settings-staff-2fa]]).
- **Authenticator-app 2FA** row — always visible. Shows a green checkmark if an authenticator app is set; provides a **Configure** button → [[account-cc2fa]].

#### Name section

| Field | Input | Validation |
|---|---|---|
| Username | text, required, autofocus | required |
| Email | email, required | required, valid email format, unique across admins |
| First name | text | (not required) |
| Last name | text | (not required) |

#### Address section

| Field | Input | Notes |
|---|---|---|
| Country | select2 dropdown of all countries (localized name shown in parens) | defaults to store's `setting('country')` if blank |
| City | text | defaults to `setting('site_city')` if blank |
| Street | text | optional |
| Postal code | text | optional |
| Phone | tel with intl-tel-input (auto-detects ISO2 from country) | optional; validated by `js-phone-intl` format |

#### Settings & Permissions (owner editing OTHER admin only)

These two sections render only when `self.type == 'owner' AND admin_id != site_owner.id`:

- **Moderator type** — a select whose only option is **Moderator**: the platform has two role types, the Administrator (owner) and Moderator, and no role templates ([[settings-staff-roles-list]]). Help text from `account.help.moderator_type`.
- **Permissions checkboxes** — a nested checkbox tree of every permission section (from `App\Helper\SiteCp\Settings\Config::$sections`). Each parent has children grouped under it; toggling a parent affects children via `class="parent-{id}"`.

### Change password (modal)

Triggered by the **Change your password** button.

When a code is required (see Business rules), the modal first asks for the authenticator code, then shows the password form.

Fields in the password modal (when not blocked by 2FA):

| Field | Visible when | Validation |
|---|---|---|
| New password | always | required |
| Old password | editing OWN account AND existing password is NOT empty | required |
| Repeat new password | always | must match `password` |

On submit a toast confirms the change. The modal sets no minimum length or strength rule: any non-empty password that matches its repetition is saved. Errors: *"Новата парола е задължителна"*, *"Повторение на новата парола е задължително"*, *"Паролите не съвпадат"*, *"Старата парола е задължителна"*, *"Старата парола е грешна"*.

Saving a new password does not end the person's other signed-in sessions; to end them, the Administrator uses **Force sign out** ([[settings-staff-force-signout]]). When the password of **another** person is changed, that person gets the `admin_account_password_change` e-mail.

### Upload / change avatar

The avatar changes at once, without a page reload. Choosing the same file twice in a row gives the toast *"Same file chosen"*.

## Settings & fields

See per-section table above. All fields are saved together.

## Business rules

### Owner can edit any admin; staff can edit only themselves

Opened without a staff member in the address, the page edits the signed-in person's own record. The Administrator reaches another person's record through [[settings-staff]].

### When the password change asks for a code

The change-password modal asks for the authenticator code first only when the person changes **their own** password and has set up the authenticator app. A Moderator changing someone else's password is asked for it when the Moderator has the app; the Administrator changing someone else's password is not asked. A code entered once lets the next such action through without asking again. The e-mail sign-in switch plays no part here.

## Related

- [[account-cc2fa]] — TOTP authenticator setup.
- [[account-cc2fa-codes]] — backup codes.
- [[account-cc2fa-email]] — email-2FA fallback.
- [[settings-staff]] — staff list (owner adds / removes admins).
- [[settings-files]] — storage usage breakdown.
- [[services]] — Hire an expert link.
- [[merchant]] — platform-level account-holder / billing identity that owns the store(s).
- [[offers]] — offers from CloudCart and its partners, in the profile menu.
- [[admin-appearance]] — the Appearance (light / dark) switch in the profile menu.

## Open questions

None.
