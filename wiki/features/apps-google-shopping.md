---
type: feature
nav_path: "Apps → Google Shopping"
route_name: apps.google_shopping
route_path: /admin/apps/google_shopping
aliases: ["Google Shopping", "Google Merchant Center", "GMC", "Google Shopping feed", "Гугъл Шопинг", "no enable disable button", "app has no active toggle"]
tags: [apps, google, marketing, feed, merchant-center, plan-gated]
plan_gates: ["google_shopping"]
created: 2026-05-22
updated: 2026-12-11
source_count: 2
---
# Google Shopping (Merchant Center feed)

## Purpose

**Google Shopping** integration — pushes the merchant's product catalog to Google Merchant Center so products appear in **Google Shopping search results, Google Ads (PLA / Performance Max), Buy on Google, YouTube Shopping**, and other Google surfaces. Without this integration, products are invisible to Google Shopping shoppers regardless of how good the storefront's SEO is.

This is one of the most-installed apps. Plan-gated under the `google_shopping` feature key; automatic product updates additionally require the `google_shopping_update_products` plan-feature.

> **No on/off control — this app has no "active / inactive" state.** Once it is installed it simply works; there is no Enable / Disable button and no "Activate application" switch on its screen. So *"the app is disabled"* is never the explanation for it not working — check its own settings, credentials, or plan access instead, and use **Uninstall** if the merchant genuinely wants it off.
>
> What governs whether products flow is the **Google Merchant Center connection** (Connect / Disconnect) plus the per-product Sync toggles, see [[apps-google-shopping-settings]] and [[apps-google-shopping-products]].

## Sub-pages (in this cluster)

This feature is split into aspect pages, each covering one well-scoped slice. The Assistant should drill into the aspect that matches the question, not read every page.

- [[apps-google-shopping-settings]] — Google account connection; Merchant Center ID + verification, status mapping, condition + adult defaults, default dimensions / weight, automatic updates; Merchant API data source created on save.
- [[apps-google-shopping-attributes]] — mapping variant parameters / category properties to Google's category-driven attributes (`color` / `material` / `pattern` / `size`).
- [[apps-google-shopping-products]] — the uploaded-products table: search, Status / Has error / Destination filters, bulk destinations, **Re-send to Google**, **Refresh status**, delete; **+ Add products**. Aspects: [[apps-google-shopping-products-statuses]] (status values, daily refresh) and [[apps-google-shopping-products-disapprovals]] (**Show details**).
- [[apps-google-shopping-account-issues]] — the initial-review warning and the **Your products in Google** card: account-wide counts per program and **What to fix**.
- [[apps-google-shopping-status]] — progress of the current upload with **Stop**, and the **Upload history** of earlier runs.
- [[apps-google-shopping-auto-sync]] — product and variant events that reach Google (create, update, delete, variant delete); the `update_products` switch + `google_shopping_update_products` plan gate.
- [[apps-google-shopping-feed-formatter]] — one offer per variant grouped by product; content language, target country, sale price, weight, dimensions, labels, unit pricing; field table on [[apps-google-shopping-feed-formatter-payload]].
- [[apps-google-shopping-batch-upload]] — the bulk upload in 10-product jobs, the **Re-send already uploaded products** switch, one run at a time.

## Where to find it

Sidebar → Apps → install → **Google Shopping**.

Five sub-tabs (all under route prefix `/admin/apps/google_shopping`):

| Sub-tab | Route name | Visible when |
|---|---|---|
| Overview | `apps.google_shopping.overview` | Always |
| Settings | `apps.google_shopping.settings` | Always |
| Attributes | `apps.google_shopping.attributes` | OAuth connected (`auth = true`) |
| Products | `apps.google_shopping.products` | OAuth connected |
| Status | `apps.google_shopping.status` | OAuth connected |

Before OAuth, the Attributes / Products / Status tabs are hidden from navigation. Visiting their routes directly lands the merchant on Settings with the Connect button.

## What the merchant can do here

- **Connect a Google account** + pick the target Merchant Center store — see [[apps-google-shopping-settings]].
- **Map CloudCart fields to Google's required attributes** for the categories sold — see [[apps-google-shopping-attributes]].
- **Push the catalog** via the bulk batch upload — see [[apps-google-shopping-batch-upload]] (launched from [[apps-google-shopping-products]]).
- **Monitor the upload** + cancel it if needed, and read past runs — see [[apps-google-shopping-status]].
- **See what blocks products in Merchant Center** — see [[apps-google-shopping-account-issues]].
- **Fix disapproved products** by reading Google's per-product reason + re-syncing — see [[apps-google-shopping-products]].
- **Enable auto-update** so admin saves propagate to Google in real time — see [[apps-google-shopping-auto-sync]].

### What the merchant CANNOT do here

- Edit individual product data on the Google side — fix issues in [[products-products]], then re-sync.
- Bypass site verification — Google requires it before accepting product uploads.
- Use Google Shopping without a Google Merchant Center account.
- Run multiple concurrent batch uploads — the platform enforces ONE at a time.
- Send the same feed to multiple target countries — use separate sites per country (see [[apps-google-shopping-feed-formatter]]).

## Settings & fields

Plan gates: see Purpose.

Five distinct settings boxes are exposed on [[apps-google-shopping-settings]]: Merchant Center ID + verification, status mapping (CloudCart status → Google availability), other settings (condition + adult), default sizes (weight / width / height / depth), and update settings (`update_products` toggle + `update_columns` checklist).

All operations require an active OAuth session. Google access tokens expire (~1 hour) and the integration auto-refreshes with the stored refresh token; if the refresh token is revoked (admin removed CloudCart from their Google permissions), all operations fail until reconnected.

## Business rules

### One concurrent batch upload at a time

See [[apps-google-shopping-batch-upload]] for the warning banner, the disabled **+ Add products** button while a batch is active, and the cooperative Stop semantics.

### Site verification required before product upload

Google rejects product uploads from unverified domains. Verification uses an HTML meta tag stored on the app's `html_tag` setting — see [[apps-google-shopping-batch-upload]] for the full handshake and [[apps-google-shopping-settings]] for the merchant-facing field.

### Per-product approval cycle

After upload to Merchant Center, Google checks each product against its policies and approves / disapproves with a specific reason. Common reasons (missing required attributes, restricted category, image quality, price mismatch, landing page errors) surface on [[apps-google-shopping-products]]. The merchant fixes the underlying data + re-syncs.

### Attribute taxonomy enforced by Google

Some Google attributes are REQUIRED for specific product categories (Apparel → Color / Size / Gender / Age group; Electronics → GTIN / MPN / Brand; etc.). Without these, products are disapproved. The merchant maps via [[apps-google-shopping-attributes]] to satisfy Google's requirements.

### OAuth tokens stored at store level

The OAuth flow uses the admin's Google account but the tokens are stored at the STORE level (not per-admin). Once any admin connects, the integration works for all admins. Disconnect wipes ALL app settings — the merchant has to reconfigure filters, defaults, and verification on next connect.

### No manual activate toggle

The app is auto-active once Settings are saved with a valid OAuth connection + `merchant_id`. The top section just reports the active/configured state.

### Permission

Standard apps permission scope.

## Related

- [[apps]] — App Store.
- [[multichannel-selling]] — the concept of selling / advertising the catalog on external channels (Google Shopping is one such channel).
- [[apps-google-shopping-settings]] — settings sub-tab.
- [[apps-google-shopping-attributes]] — attribute mapping sub-tab.
- [[apps-google-shopping-products]] — products sub-tab with sync status.
- [[apps-google-shopping-status]] — overall status sub-tab.
- [[apps-google-shopping-auto-sync]] — real-time event sync.
- [[apps-google-shopping-feed-formatter]] — per-Variant offer payload mapping.
- [[apps-google-shopping-batch-upload]] — async catalog push pipeline.
- [[apps-google-tags]] — sister Google integration for tracking.
- [[apps-google-analytics]] — sister Google integration for measurement.
- [[apps-google-dynamic]] — sister Google integration for dynamic remarketing.
- [[apps-xml-feed-generator]] — alternative manual XML feed generation for Google Shopping.
- [[products-products]] — products synced from here.
- [[products-categories]] — category taxonomy maps to Google's taxonomy.
- [[products-vendors]] — vendor maps to Google's Brand attribute.
- [[plan]] — plan-gating governs access.

## Open questions

None for the hub — see individual aspect pages for outstanding items.
