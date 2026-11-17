---
type: feature
nav_path: "Apps → Google Shopping → Settings"
route_name: apps.google_shopping.settings
route_path: /admin/apps/google_shopping/settings
aliases: ["Google Shopping connect Google account", "Google Shopping Sign in with Google", "Google Shopping logout", "Google Shopping disconnect", "GMC OAuth", "switch Google account Google Shopping", "свързване на Google акаунт Google Shopping"]
tags: [apps, google, shopping, settings, oauth, merchant-center]
plan_gates: ["google_shopping"]
created: 2026-11-17
updated: 2026-11-17
source_count: 2
---
# Google Shopping → Settings: connecting the Google account

> Part of [[apps-google-shopping]], an aspect of [[apps-google-shopping-settings]].

## Purpose

The OAuth card at the top of the Settings tab connects the store to a Google account, which every other Google Shopping tab depends on. This page covers the card, what connecting and disconnecting do, how the connection is shared and refreshed, and where the sign-in flow goes. The five settings boxes are on [[apps-google-shopping-settings]].

## Where to find it

Sidebar → Apps → Google Shopping → **Settings tab** (`/admin/apps/google_shopping/settings`), the card at the top.

## What the merchant can do here

- **Connect a Google account** (Sign in with Google) and grant CloudCart access to push products to Merchant Center.
- **Disconnect** the account (Logout, with a *"Are you sure you want to logout?"* confirmation).

## Settings & fields

### OAuth card (top)
- When **not connected**: a Google-branded **Sign in with Google** button (`btn-google-signin`). Clicking starts the OAuth flow and redirects to Google's consent screen; a small spinner shows while the redirect is in flight.
- When **connected**: shows the linked Google account's **avatar**, **name**, and **email**, plus a **Logout** button (confirmation modal, confirm label *"Logout"*).

## Business rules

### Single Google account per store
The OAuth tokens and the Merchant Center ID are stored at **store level** (one each, not per-admin). After one admin connects, all admins use that connection. To switch accounts, disconnect and reconnect. Multiple Merchant Center connections per store are not supported.

### Token refresh
Google access tokens expire (~1 hour) and refresh automatically using the stored refresh token. If the merchant revokes CloudCart's access in their Google account, all Google Shopping operations fail until reconnected.

### Connect / disconnect side effects
On a successful connect, Merchant Center account info is fetched and the [[apps-google-shopping-status]] tab begins polling for feed status. Disconnecting revokes the Google tokens (best-effort), removes the local OAuth data and Merchant Center ID, **and clears ALL of the app's settings** — filters, status mapping, condition, defaults, and verification. On the next connect the merchant reconfigures everything from scratch. The existing Merchant Center feed itself continues (Google keeps the data on their side), and the other tabs become non-functional until re-authenticated.

### Central OAuth service
The Sign-in flow routes through CloudCart's central authentication service rather than per-store Google credentials. The merchant returns to this Settings page once consent is granted.

## Related

- [[apps-google-shopping]] — hub.
- [[apps-google-shopping-settings]] — the five settings boxes.
- [[apps-google-shopping-status]] — starts polling after a connect.
- [[apps-google-connect]] — shared OAuth foundation.

## Open questions

(None currently outstanding for this page.)
