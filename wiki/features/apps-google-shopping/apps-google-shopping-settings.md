---
type: feature
nav_path: "Apps → Google Shopping → Settings"
route_name: apps.google_shopping.settings
route_path: /admin/apps/google_shopping/settings
aliases: ["Google Shopping Settings", "GMC settings", "Google Shopping config", "Merchant Center setup"]
tags: [apps, google, shopping, settings, oauth, merchant-center]
plan_gates: ["google_shopping"]
created: 2026-05-21
updated: 2026-12-11
source_count: 2
---
# Google Shopping → Settings

> Part of [[apps-google-shopping]]. See the hub for the other aspects (attributes, products, status, auto-sync, feed formatter, batch upload).

Aspect pages:

- [[apps-google-shopping-settings-connection]] — the OAuth card: connecting and disconnecting the Google account, what a disconnect clears, token refresh, one account per store.

## Purpose

The **Settings** tab is where the merchant **connects their Google account** to the integration, picks the **target Google Merchant Center store**, completes Google **site verification**, and configures the feed-export behaviour (status mapping, product condition, default dimensions, automatic updates).

## Where to find it

Sidebar → Apps → Google Shopping → **Settings tab**. Route: `/admin/apps/google_shopping/settings`.

## What the merchant can do here

- **Connect a Google account** (Sign in with Google) and grant CloudCart access to push products to Merchant Center.
- **Disconnect** the account (Logout, with a *"Are you sure you want to logout?"* confirmation).
- Enter the **Merchant Center ID** and complete **site verification**.
- Map each CloudCart product status to a Google availability value.
- Set the default product **condition** and **adult-content** flag.
- Set **default dimensions / weight** used when a product has none.
- Turn on **Automatic product updates** so product saves reach Google.
- **Save** all settings with one Save action.

### What the merchant CANNOT do here
- Use more than one Merchant Center account or target country per store — see Business rules.
- Set tax or shipping for the feed — the offer carries neither; both are set in Merchant Center.

## Settings & fields

The tab shows an **OAuth card** at the top, then **five settings boxes**, each opened via its own Edit slide-over panel. A single Save bar at the bottom (visible only once connected) submits all boxes together.

### OAuth card (top)

**Sign in with Google** when not connected; the linked account and a **Logout** button when connected. One connection per store, shared by all admins; disconnecting clears all of the app's settings. Details on [[apps-google-shopping-settings-connection]].

### Box 1 — Google shoppings (`settings`)
- **Merchant center ID** — text input. **Always required** (*"Merchant ID is required"*). On save it is checked with Google through the connected account; an ID that Google does not know or that the account cannot reach is refused with *"Invalid Merchant ID"*.
- **Merchant API only.** Products go to Google through the Merchant API; there is no API choice. Saving the settings with a connected account creates CloudCart's product data source in the chosen Merchant Center account (a new one when the account changed); a product write creates it too when it is missing. If it cannot be created, the admin gets the notification *"The product data source in Merchant Center could not be created: …"* with Google's reason.
- **The site is verified on Google Shopping** — switch (1/0), set by the merchant; nothing turns it on automatically. When OFF, the next field appears.
- **Insert the HTML tag** — text input, visible and **required** (*"HTML Tag is required"*) while the switch is OFF. Paste the whole tag Google gives, `<meta name="google-site-verification" content="…">`: it is printed into the `<head>` of the storefront pages exactly as typed, and its format is not checked, so the bare `content` value alone does not work. The tag is printed only while the switch is OFF; turning the switch ON stops printing it.

### Box 2 — Mapping statuses (`settings_mapping`)
Four tag-style multi-selects, each mapping one Google availability to one or more **CloudCart product statuses**:
- **In stock** → `in_stock`
- **Out of stock** → `out_of_stock`
- **Preorder** → `preorder`
- **Backorder** → `backorder`

One Google availability accepts **multiple** CloudCart statuses (e.g., both "Available" and "Active" map to `in_stock`). At feed time the integration looks up the variant's status; if nothing matches, it falls back to the calculated availability (in_stock when quantity meets the minimum or continue-selling is on, otherwise out_of_stock).

### Box 3 — Other settings (`settings_other`)
- **The condition of your products** — dropdown `New` / `Refurbished` / `Used` (`google_default.condition`, default `New`).
- **Products contains adult content** — switch 1/0 (`google_default.adult`, default 0).

### Box 4 — Default settings (`settings_default_sizes`)
Four number inputs used as fallbacks when a product/variant has no value of its own:
- **Default weight for one item** — unit `g` (per variant; useful for digital/virtual products).
- **Default width for one item** — unit `mm`.
- **Default height for one item** — unit `mm`.
- **Default depth for one item** — unit `mm`.

Dimensions are stored in **millimetres** and auto-converted to **centimetres** when sent to Google; weight is sent in **grams**.

### Box 5 — Update settings (`settings_update`)
- **Automatic product updates** — switch. Marked **Paid service** (gated by plan feature `google_shopping_update_products`).
- **Select columns to update** — multi-select, visible only when Automatic product updates is ON. Eight fixed options: Product name, Product description, Product images, Product price, Discount, Product availability, Vendor, Category. Saved, but every update sends the whole product ([[apps-google-shopping-auto-sync-fields]]).

## Business rules

### Site verification required before first save
`merchant_id` is always required; `html_tag` is required while `is_verified = 0`. The merchant must paste the verification tag before the first successful save. Google confirms the site in Merchant Center itself; CloudCart is not told, and the switch stays as the merchant set it. A disconnect clears the Merchant Center ID, the tag and the switch ([[apps-google-shopping-settings-connection]]).

### Content API for Shopping has ended
Google ended the Content API for Shopping on 18 August 2026. Every store now uses the Merchant API; a store that was still set to the Content API sent nothing to Google after that date until the switch. Products missing in Merchant Center are sent again with the **Re-send already uploaded products** switch of a bulk upload ([[apps-google-shopping-batch-upload]]).

### One target country per store
The integration uses the store's operating country for every product in the feed, and the product data source is created with that country as its target, which Google needs before it evaluates any product. Multiple target countries (or different countries per product group) from one site are not supported.

### Defaults are store-wide, not per-category
Condition, adult flag, and the default weight/width/height/depth are single store-level values, with no per-category defaults; per-product variation comes from the product's own fields.

### Automatic product updates — what re-syncs
Automatic product updates is gated by the `google_shopping_update_products` plan feature. When ON, every product or variant save re-sends the **whole product** to Google: the Merchant API replaces the stored product on each write, so the selected columns do not narrow what is sent ([[apps-google-shopping-auto-sync-fields]]). Without the plan feature, field updates are skipped (only new products and deletions sync automatically).

### Catalog feed only — no real-time inventory feed
The integration sends the product (catalog) data only, with `availability` and `quantity` per variant; there is no separate inventory feed. Stock reaches Google with the product's next write ([[apps-google-shopping-auto-sync]]).

## Related

- [[apps-google-shopping]] — Google Shopping hub.
- [[apps-google-shopping-settings-connection]] — connecting and disconnecting the Google account.

## Open questions

(None currently outstanding for this page.)
