---
type: feature
nav_path: "Orders → Export → Permissions + plan"
route_name: admin.core.export
route_path: /admin/api/core/export-import/export_orders
aliases: ["Orders export permission", "orders.export grant", "Export plan gate", "export_orders plan feature", "Orders export staff role"]
tags: [orders, export, permissions, staff, plan-gates]
plan_gates: ["export_orders"]
created: 2026-06-10
updated: 2026-11-17
source_count: 3
---

> Part of [[orders-export]]. See the hub for related aspects (trigger / 2FA, sync vs async, CSV schema, delivery, filter scope).

# Orders export — permissions + plan gating

## Purpose

Documents **who can trigger the export** — the staff permission boxes (**Orders**, the **Orders** group, or **Orders Export**) and the plan-feature mapping (`export_orders` — registered but NOT effective due to a URL-pattern mismatch with the live route). The takeaway: every plan tier can run the orders export; gating is purely permission-based.

## Where to find it

- Staff permission: [[settings-staff]] → edit moderator → tick **Orders**, the **Orders** → **Orders** group, or **Orders Export**; any one of them is enough.
- Plan-feature: registered in the platform's plan configuration under the key `export_orders` — but see "Business rules" for why it is not enforced.

## What the merchant can do here

- Grant / revoke the `orders.export` permission to moderators from [[settings-staff]].
- View / verify the moderator's effective permissions on their staff edit page.

The merchant CANNOT change the plan-feature registration (it's a platform-level config), nor escalate `orders.export` from anywhere outside the staff permission framework.

## Settings & fields

### Permission grants required

The export is allowed by **any one** of these boxes ([[settings-staff-permissions-tree]]):

| Box | What it covers |
|---|---|
| **Orders** (section) | Everything under Orders. |
| **Orders** → **Orders** (group) | The orders list and its export. |
| **Orders** → **Orders** → **Orders Export** | The export alone. |

Without one of them the export is refused with *"Not enough permissions granted"* when the code is sent (or at once, when the code step is switched off). The orders list does not hide the **Export** button: it shows to every admin who can open the list, and the boxes are checked only when the export is sent.

Since 3 November 2026 the export checks these boxes. Before, it checked the **Customers** rights for every export, so a moderator with Orders but without Customers was refused, and with the code step switched off nothing was checked. See [[csv-exports]].

### Plan-feature mapping — `export_orders`

The platform's plan-feature configuration registers `export_orders` under `restrict.access` mapped to the URL pattern `orders/export/orders`. However, the actual export endpoint is `/admin/api/core/export-import/export_orders` — after the plan middleware strips `/admin/`, the URI it checks is `api/core/export-import/export_orders`, which does **NOT** match the registered `orders/export/orders` pattern.

So **the middleware never matches this route and never gates the export**. The `export_orders` mapping appears to be a legacy / placeholder entry pointing at a URL that no longer corresponds to a live route. If the URL ever matched, `export_orders` would behave as a boolean access gate; it does NOT extend via feature packs (see [[plan-vs-feature-pack]]).

## Business rules

### Plan gating is NOT effective

In practice the orders export is **NOT plan-gated** — every plan tier can run it. The only real gate is staff permission (**Orders**, the **Orders** group, or **Orders Export**). The `export_orders` mapping is a platform-config artefact that does not actually enforce anything against the live export endpoint.

This is a known quirk surfaced to support when a merchant on a lower plan asks "why can I export?" — the answer is "the gate isn't wired up; this is intentional behaviour at the platform-config level." If the platform ever realigns the URL pattern, the feature could become enforced.

### Permission applies to the endpoint, not just the button

The server checks the boxes when the code is sent, whatever the screen shows: a moderator without one of them is refused with *"Not enough permissions granted"*, also when the request is sent outside the admin. Since 3 November 2026 this check also runs while the code step is switched off.

### 2FA is independent of permission

The 2FA modal (see [[orders-export-trigger-2fa]]) is driven by the admin's personal 2FA configuration (an authenticator app for TOTP, `2fa_email` platform flag for email-2FA), **NOT** by the staff permission grant. When CloudCart's code step (the `2fa_email` switch) is OFF, every admin runs the export without a verification window; the permission is still checked.

### Per-admin permission, per-admin 2FA

Both layers are per-admin:

- **Staff permission** — granted per moderator from [[settings-staff]].
- **2FA configuration** — set per admin (TOTP, email-2FA via the store flag + admin enrollment).

A team with multiple moderators may have different export experiences: one moderator may face the 2FA modal, another may not — even though both can hit the same Export button.

## Related

- [[orders-export]] — hub.
- [[orders-export-trigger-2fa]] — the 2FA layer that runs on top of the permission check.
- [[settings-staff]] — where the `orders.export` grant is administered.
- [[plan-gates]] — plan-feature framework overview.
- [[plan-features]] — the registry where `export_orders` is defined.
- [[plan-vs-feature-pack]] — contrast: this feature would be a boolean access gate (if it were enforced), NOT a feature-pack extension.

## Open questions

None.
