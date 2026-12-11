---
type: feature
nav_path: "Apps → OLX → Connection model"
route_name: apps.olx.settings
route_path: /admin/apps/olx/settings
aliases: ["OLX connection", "OLX OAuth", "OLX multi-country", "OLX endpoints", "OLX token lifetime", "OLX re-authorize"]
tags: [apps, olx, marketplace, oauth, connection, multi-country]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 2
---
# OLX — connection & authorization model

> Part of [[apps-olx]]. See the hub for the other aspects (sync, advert format, publishing).

## Purpose

How CloudCart connects to OLX: which markets are reachable, how credentials are scoped per country, the two-token OAuth model behind the **Connect** button, and how token expiry silently gates every OLX operation. This is the aspect to read for "why can't I connect my country?", "why did my adverts stop publishing?", and "do I have to re-authorize?".

## Where to find it

Sidebar → Apps → OLX → **Settings tab**. Route: `/admin/apps/olx/settings`. The connection lives on [[apps-olx-settings]]; this page explains the verified mechanics behind that screen.

## What the merchant can do here

- Pick **which country's OLX** to connect (the `endpoint_id` / Country field).
- Authorize CloudCart against the merchant's OLX account via the **Connect** button (OAuth handshake).
- Configure **multiple OLX accounts** in the same integration — one per OLX country — because credentials are per-endpoint.
- Re-authorize when the token has expired.

## Settings & fields

### Multi-country / per-endpoint credential model

Credentials are **per-endpoint** (per OLX country). OLX runs a separate API per country (e.g. `olx.bg`, `olx.ro`, `olx.pl`, `olx.ua`), and the merchant configures credentials per endpoint. This means the **same CloudCart store can publish to OLX BG and OLX RO simultaneously** — multi-country OLX is supported.

**Currently only Bulgaria (`OLX_BG`) and Romania (`OLX_RO`) are active in production.** Other countries (Poland, Ukraine, Portugal, Kazakhstan, Belarus, Angola, Mozambique) are present in the codebase and appear in the country dropdown via language files, but their API credentials are commented out in config — they cannot be connected today.

### Two-token auth model — partner credentials AND merchant user OAuth

OLX needs **both** of two separate, separately-stored tokens:

1. **Partner credentials** — CloudCart's shared `client_id` + `client_secret` per country, used for `client_credentials` flows that fetch OLX-side public data (categories, regions, cities).
2. **Per-merchant OAuth user token** — obtained via the `authorization_code` flow, used to advertise on the merchant's own OLX account. The merchant's user token carries read + write + v2 scope.

### CloudCart Socialite handles the OAuth redirect (external service)

The merchant's OAuth flow does **not** redirect directly to OLX — it routes through `config('url.domains.cc_socialite') . '/redirect/{site_id}/olx/{endpoint_id}'`, a CloudCart-hosted intermediary. The practical effect: CloudCart registers a single OLX developer application centrally, and the redirect URL is identical for all stores. **Merchants do not need to register their own OLX developer app** (verify whether the intermediary domain is configurable per environment).

## Business rules

### Token lifetimes: access token set by OLX, renewal window one month (rolling)

- The **access token** lasts as long as OLX says when it issues it (its `expires_in`); CloudCart does not set that length.
- The **renewal window** is one month: at Connect and at each renewal CloudCart records "now + 1 month" as the last day the refresh token may be used. Each renewal therefore moves the window forward another month; it is a rolling window, not a fixed term from the first Connect.
- A renewal happens only when the OLX app is opened in the admin (its settings load) after the access token has expired. Automatic sync on product changes, the product lists and History use the current access token without renewing it.
- So the connection stays usable while the access token is valid, and can be renewed for one month after the last renewal; after that the merchant must press **Connect** again. If OLX answers any call with "not logged in" (401), CloudCart clears the stored tokens and the merchant must Connect again.

### What an invalid connection looks like

The connection counts as valid while a refresh token is stored and the access token has not expired. Without it:

- The OLX app shows only the **Overview** and **Settings** tabs, and **Settings** shows the **Connect** form again; the other tabs return when the connection is valid and the settings are complete.
- The product, configuration and History lists answer *"You are not logged in!"*.
- Automatic sync on product changes does nothing, with no message; an OLX refusal of an advert call is written to History (for example *"You are not logged in to your account"*).

There is no separate "valid" badge; the tab set and the Connect form are the sign. Pressing **Connect** again re-authorizes the same or another account; it keeps the category, parameter and value mappings and the adverts (only **Disconnect** wipes them — see [[apps-olx-settings]]).

## Related

- [[apps-olx]] — hub.
- [[apps-olx-settings]] — the Settings tab where the merchant connects + re-authorizes.
- [[apps-olx-history]] — operation log; surfaces auth-related rejection responses.
- [[apps]] — App Store.

## Open questions

- Whether the Socialite intermediary domain (`cc_socialite`) is environment-specific or fixed (verify).
