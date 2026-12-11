---
type: feature
nav_path: "Apps → Google Sheets → OAuth & spreadsheet"
route_name: apps.google_sheets.settings
route_path: /admin/apps/google_sheets/settings
aliases: ["Google Sheets OAuth", "Sheets connect", "Sheets spreadsheet provisioning", "Sheets reconnect", "Worksheet not found", "Spreadsheet not found"]
tags: [apps, google, sheets, oauth, connect, spreadsheet]
plan_gates: ["google_sheets"]
created: 2026-06-10
updated: 2026-12-11
source_count: 7
---
# Google Sheets → OAuth & spreadsheet provisioning

> Part of [[apps-google-sheets]]. See the hub for related aspects (upload, download, sync pipeline, columns & filters).

## Purpose

Explains how the merchant **connects Google**, how CloudCart **auto-creates the spreadsheet** (the merchant never pastes a URL), and how disconnect / revocation / "Worksheet not found" errors behave. This is the foundation every sync depends on — no OAuth, no spreadsheet, no Upload or Download.

## Where to find it

Sidebar → Apps → Google Sheets → **Settings tab** (`/admin/apps/google_sheets/settings`). The OAuth box sits at the top of Settings; the field-level UI is on [[apps-google-sheets-settings]]. The app keeps its own Google connection; the Google Login app ([[apps-google-connect]]) is a different thing, for customers' sign-in.

## What the merchant can do here

- **Sign in with Google** — connect a Google account via OAuth.
- See the connected account (avatar / name / email) once linked.
- **Open the spreadsheet** — a button links straight to the auto-created Google Sheet.
- **Disconnect** — revoke the link (which also wipes job history; below).

### What the merchant CANNOT do here

- Paste or choose an existing spreadsheet — the platform auto-creates one. To use a different sheet the merchant must disconnect and reconnect (which creates a fresh one).
- Edit the Spreadsheet ID or Worksheet name — both are READ-ONLY, auto-populated on connect.
- Pick a different worksheet tab from the same spreadsheet — sync always uses the configured `worksheet_name`.

## Settings & fields

| Field | Notes |
|---|---|
| `oauth` | OAuth tokens (stored on connect; auto-refreshed; wiped on disconnect / revocation). |
| `spreadsheet_id` | Auto-populated on first connect — READ-ONLY. |
| `spreadsheet_url` | Auto-populated — backs the "Open the spreadsheet" button — READ-ONLY. |
| `worksheet_name` | Auto-populated to the auto-created spreadsheet's first tab — READ-ONLY. |

### Validation: "Worksheet not found"

Before starting any sync task, the platform calls Google's API to confirm the configured `worksheet_name` still exists in the spreadsheet (lists the sheets). If the merchant renamed or deleted the tab in Google, the task is never created and the error is *"Worksheet not found"*. The fix is to rename the tab back, or disconnect + reconnect to provision a fresh spreadsheet.

### Validation: "Spreadsheet not found"

If the spreadsheet in the settings was deleted, or the connected Google account can no longer open it (unshared, or a different account connected), starting a task is refused with *"Spreadsheet not found. Check the spreadsheet in the settings and that the connected Google account can open it."* (since 23.11.2026; the admin used to get a failure without a reason). Share the spreadsheet with the connected account again, or disconnect and reconnect to provision a fresh one.

## Business rules

### Auto-creates a fresh spreadsheet on connect

On first connect, when no `spreadsheet_url` is yet stored, the platform automatically creates a new spreadsheet named **"CloudCart Products {site_id}"** via the Sheets API and stores its ID, URL, and first worksheet name on the app. Connecting is enough — the merchant doesn't create or paste anything. If spreadsheet creation FAILS (e.g. an API error), the platform resets the connection so the merchant starts from a clean Connect state. Multi-store merchants get one spreadsheet per site.

### OAuth flows through the centralised `cc_socialite` broker

The "Sign in with Google" button does NOT redirect straight to Google. The connect endpoint builds a URL of the form `{cc_socialite_domain}/redirect/{site_id}/google_sheets?state={signed JSON}`. The broker holds the OAuth client_id + client_secret, forwards the merchant to Google's consent screen, stores the returned tokens back on the store, and redirects to `/admin/apps/google_sheets/settings`.

Practical consequences:

- The consent screen the merchant sees lists "CloudCart Sheets" (or similar), not their own brand.
- Revoking access at google.com/security removes the connection for ALL merchant stores using the same OAuth client identity.
- Access tokens auto-refresh via the Google client's token-refresh callback — the merchant rarely needs to reconnect unless they explicitly disconnect or revoke.

### The spreadsheet belongs to the connected Google account

The spreadsheet is created with the connected account's own access, so it sits in that account's Google Drive and that account owns it. The sync reads and writes it only through that account: no sharing is needed for it to work. Sharing it with colleagues, or giving them view-only access, is done in Google and does not affect the sync, as long as the connected account can still open and edit it and the worksheet keeps its name. Ownership and sharing are managed in Google Drive.

### Disconnect: the old spreadsheet stays in Google

Disconnecting (or uninstalling the app) revokes CloudCart's access and deletes the app's settings, the chosen columns and filter included, and all task history: the Tasks tab is empty afterwards. The spreadsheet itself is not touched: it stays in the account's Drive with its last contents, no longer linked to the store. Reconnecting creates a **new, empty** "CloudCart Products {site_id}" spreadsheet; nothing is carried over from the old one, and the first Upload fills it.

### Other errors from Google

An error that is neither an expired connection nor one of the two "not found" checks is written into the task's **Status Message** as Google returned it, after the task's own text, for example `Total products to upload: 62: ERROR: { "error": { "code": 403, "message": "The caller does not have permission" … } }`. Code 403 is Google refusing the connected account access to the spreadsheet in the settings. Such an error does not clear the connection, so no reconnect prompt appears; the task is marked Failed.

### Revocation is detected reactively

CloudCart detects a revoked / invalid token reactively on the next API call. The merchant sees *"Please, reconnect your google account."* (or *"Invalid Credentials. Please, reconnect your google account."*); the platform clears the `oauth` setting so the Connect button reappears, and flashes the error. The merchant must re-Connect to resume syncing.

## Related

- [[apps-google-sheets]] — hub.
- [[apps-google-sheets-settings]] — the Settings tab UI where the OAuth box lives.
- [[apps-google-sheets-sync-pipeline]] — where auth failures surface as job errors.

## Open questions

(None currently outstanding for this page.)
