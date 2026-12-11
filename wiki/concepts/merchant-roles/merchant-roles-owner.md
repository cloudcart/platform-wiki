---
type: concept
nav_path: "Concept → Merchant roles → Owner (root account)"
aliases: ["Owner role", "Store owner", "Root admin account", "Owner unique", "Owner immutable", "Owner cannot be deleted", "Transfer ownership", "Connected social accounts owner"]
tags: [access, staff, owner, admin, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 1
---

> Part of [[merchant-roles]]. See the hub for the other aspects (moderator, permissions tree, API access, force sign-out + 2FA, notifications + audit, storefront contrast).

# Merchant roles — Owner (root account)

## Definition

The **Owner** is the account that **registered the store on CloudCart**. The `type` field on the admin record is set to `owner` at registration and cannot be changed from the admin. There is exactly **one Owner per store**. The Owner is the store's root admin — they can do everything, see everything, change billing, switch plans, manage staff, and force-sign-out everyone. The Owner cannot be deleted, cannot be demoted, and cannot be transferred to a different account without CloudCart support intervention.

## Scope

What this page covers:

- The unique `type = owner` record and how it is set at registration.
- The full Profile dropdown (Plan, Billing, Invoices, My subscriptions) visible only to the Owner.
- The three server-side guards that block edit / delete / password-change of the Owner by anyone else.
- The Owner-only Google account card.
- The ownership-transfer path (support ticket only).

Not covered here:

- The Moderator creation flow and Edit modal — see [[merchant-roles-moderator]].
- The Force sign out button itself — see [[merchant-roles-force-signout-2fa]].
- API-Key / PAT access (separate mechanism, not the Owner) — see [[merchant-roles-api-access]].

## Contrasts

- **Owner `type = owner` vs Moderator `type = moderator`** — the `type` field on the admin record is set at registration and is not editable through the admin UI. The PATCH endpoint rejects type changes.
- **Owner in the admin vs owner in the Terms of Use** — in the admin, the Owner is the admin record with `type = owner`, and the Owner's rights follow that record. The Terms of Use name the holder of the payment card as the owner of the account (§5.8, §6.1), a contractual rule covered on [[terms-of-use-account-support]]. Saving or changing a card does not change which admin record is the Owner.
- **Owner has every permission vs Moderator has granted subset** — the permission check for `type = owner` short-circuits the gate and returns full access without a lookup. Moderators go through the normal intersection check. See [[merchant-roles-permissions-tree]].
- **Owner-only Profile dropdown vs Moderator-visible sidebar** — Plan / Billing / Invoices / My subscriptions are role-gated to Owner only and not exposed through any permission. No combination of Moderator permissions reveals them.

## Where it applies

The Owner role surfaces across:

### Full Profile dropdown (Owner only)

In the profile menu (the name at the bottom of the left menu), the Owner sees:

- **Plan** — current plan + upgrade flow ([[plans]]).
- **Billing** — invoices, payment methods.
- **Invoices** — downloadable PDFs.
- **My subscriptions** — the merchant's CloudCart service subscriptions (SMS packs, Cloudio AI, etc.).
- **Plan features** — feature-pack upsell screen ([[plan-features]]).

Moderators do NOT see these items, regardless of any permission they hold. The **Appearance** (light / dark theme) row is in everyone's profile menu ([[admin-appearance]]).

### Permission short-circuit

The permission check verifies the user's granted set when they try to access an endpoint. For `type = owner`, the platform reads `isOwner` and short-circuits the gate — every endpoint passes, every sidebar entry is visible, every permission node is enabled.

### Force sign out — Owner-only

The **Force sign out** button on [[settings-staff]] header is visible only to the Owner. The action deletes every admin session, invalidates the 2FA session layer, and signs the Owner out as a side effect. See [[merchant-roles-force-signout-2fa]] for the contrast with `sessionKeyGuard` rotation.

### Transfer a bought domain to another registrar (Owner only)

On [[settings-domains]], the **Transfer to another registrar** action on a CloudCart-bought domain, confirmed with the Owner's two-factor authentication (authenticator-app code, or an e-mailed code when no app is set up), is shown and allowed to the Owner only; no staff permission grants it. See [[settings-domains-transfer-out]].

### Google account card (Owner only)

The Owner's Edit modal on [[settings-staff]] shows a card for the linked Google account with a disconnect action, or the Google sign-in button when none is linked. Moderators don't have this card.

## Server-side guards — three rejections

Three guards protect the Owner record from non-Owner modification:

| Action attempted on Owner by non-Owner | HTTP response | Message |
|---|---|---|
| PATCH `/admin/staff/<owner-id>` | 422 | *"You cannot change the owner"* |
| Password-change on Owner | 422 | *"You cannot change the owner password"* |
| DELETE `/admin/staff/<owner-id>` | 422 | *"You cannot delete the owner."* |

No combination of Moderator permissions overrides these. The guards run after the permission check, so even a Moderator with `settings.admins.all` is rejected.

## Ownership transfer — not self-service

There is no UI control to flip the `type` field from `moderator` to `owner` on a different account. The only transfer path is a request to **CloudCart support**, which is reached through the ticket system (Terms §10.1, [[terms-of-use-account-support]]) — used when:

- A business is sold to a new operator.
- The original Owner leaves the company and the account email is no longer accessible.
- The Owner account is compromised and needs to be replaced.

Support handles the swap manually. Downtime during the transfer depends on the support team's process. See the Open Questions on [[merchant-roles]] for the (verify) note.

## What the Owner typically does first

The Owner's first task on a new store is typically to:

1. Configure their own 2FA on [[account-cc2fa]] (authenticator app preferred over email-only).
2. Set the store's billing email + invoice details.
3. Provision a few Moderators via [[settings-staff]] for day-to-day work (see [[merchant-roles-moderator]]).

This sequence minimises the time the store has only one credential pathway.

## Related

- [[merchant-roles]] — hub.
- [[settings-staff]] — where the Owner row appears (top of list, no delete / no edit by non-Owner).
- [[staff-member]] — Staff-Member entity (carries `type = owner`).
- [[account]] / [[account-cc2fa]] — Owner manages their own profile + 2FA here.
- [[plans]] / [[plans-purchase]] / [[plan-features]] — Owner-only screens via the Profile dropdown.
- [[settings-admin-notifications]] — admin lifecycle notifications cover Owner profile edits too.

## Open Questions

None.
