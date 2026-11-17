---
type: feature
nav_path: "Notifications → Settings"
route_name: notifications
route_path: /admin/notifications/:type?
aliases: ["Toaster notifications", "Real-time notifications", "Configure your real-time notifications", "Notification pop-ups", "Stop notification pop-ups", "Изскачащи известия", "Известия в реално време"]
tags: [base, notifications, alerts, toaster, settings]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 6
---

> Part of [[notifications]].

# Notifications — real-time toaster settings

## Purpose

The **Settings** modal on the Notifications screen decides which kinds of notification pop up as real-time toasters while the merchant works in the admin. It never changes what the inbox keeps.

## Where to find it

- **Sidebar → Notifications** → **Settings** button (gear icon) at the top-right of the page header.

## What the merchant can do here

### Configure real-time toaster pop-ups (Settings modal)

Top-right of the page header is the **Settings** button (gear icon). Clicking it opens a **right-side modal** titled *"Settings"*:

#### Modal: "Configure your real-time notifications"

Body: 7 toggle switches (ActiveSwitch), one per severity bucket.

| Toggle | Default | What it controls |
|---|---|---|
| **Alert notifications** | ON | Toaster pop-ups for `alert` severity (critical platform issues — security, payment-gateway downtime). |
| **Error notifications** | ON | Toaster for `error` (failed jobs, integration errors). |
| **Important notifications** | ON | Toaster for `important` (catch-all for anything tagged high-priority). |
| **Warning notifications** | ON | Toaster for `warning` (low stock, expiring SSL, etc.). |
| **Success notifications** | ON | Toaster for `success` (import completed, backup done). |
| **Info notifications** | ON | Toaster for `info` (general updates). |
| **Orders notifications** | ON | Toaster for new orders specifically. |

Footer of the modal:

- **Cancel** button → discards changes (resets to current `allowedNotifications`) and closes.
- **Save** button → `POST /admin/api/core/settings/notifications` with the seven flags. On success, updates `allowedNotifications` (so the next pop-up obeys the new rules) and toasts *"Successfully updated"*.

The modal cannot be closed by clicking the backdrop (`no-close-on-backdrop: true`) — the merchant must explicitly Cancel or Save.

#### What does this NOT do?

The toaster toggles ONLY affect the real-time pop-up that appears in the bottom-right of every admin page when a fresh notification arrives. The Notifications inbox itself ALWAYS receives every notification regardless of the toggles — the merchant can read suppressed types later from the tabs.

## Settings & fields

The seven toggles in the table above are the modal's only fields.

## Business rules

- **Toaster settings are per-store, not per-admin.** Toggling a severity off in the Settings modal stops the real-time pop-ups for **every** admin, not just the one who changed it.
- **Real-time routing.** Live notifications arrive in real time; only the severities enabled in the Settings modal surface as toaster pop-ups — the rest go to the inbox silently. The inbox always keeps everything, regardless of the toggles.

## Related

- [[notifications]] — the inbox, tabs, app filter and mark-as-read.
- [[settings-admin-notifications]] — admin-level notification *delivery* preferences (email / SMS routing rules).

## Open questions

None.
