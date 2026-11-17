---
type: feature
nav_path: "Settings → Store settings → Maintenance status"
route_name: general.settings
route_path: /admin/settings/general
aliases: ["Maintenance visitor view", "Who sees the store during maintenance", "Maintenance bypass", "Maintenance lockout", "Какво виждат посетителите при поддръжка", "Достъп при режим на поддръжка"]
tags: [settings, general, maintenance, storefront-access, ip-whitelist]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 4
---

> Part of [[settings-general-maintenance]] (in [[settings-general]]).

# Store settings — Maintenance: what visitors see and who bypasses it

## Purpose

What the storefront shows while the **Maintenance status** switch is ON, who still reaches the live store, and how existing customer sessions behave when maintenance starts. The switch, landing-page picker and IP whitelist themselves are on [[settings-general-maintenance]].

## Where to find it

Sidebar → Settings → **Store settings** → Maintenance status box.

## What the merchant can do here

- Choose the landing page and the **Allow IP addresses** list on [[settings-general-maintenance]]; this page explains their effect on visitors.
- Open a private window to see what visitors see.

## Settings & fields

The fields (**Enable maintenance mode**, **Select a landing page**, **Allow IP addresses**) are documented on [[settings-general-maintenance]].

## Business rules

### What visitors see

- **Every storefront address** shows the page chosen in **Select a landing page**, rendered the way that page normally renders on the storefront. Only the newsletter sign-up forms stay reachable, so a "coming soon" page with a sign-up form keeps working.
- **No page chosen, or the chosen page is no longer active:** the theme's own short maintenance notice.
- **Browser tab title** (since 13.11.2026): the chosen page's SEO title, or the page's name when it has no SEO title. Without a chosen page it is the store's name. Before that date the tab read "SITE". The page's SEO description is used as its search description.
- Search engines get a normal page with a signal that the store is under maintenance and a request to come back in an hour ([[maintenance]]).
- What visitors get is kept for up to 5 minutes, so a change to the maintenance page can take that long to reach them; turning maintenance **off** is immediate.

Fixed 13.11.2026: a background request on the store could fill that 5-minute copy first, and every visitor then saw a line of raw code (beginning with `{"status":"success","html":`) instead of the maintenance page until it expired. Visitors now always get the page.

### Who still sees the live store

- Visitors from an address in **Allow IP addresses**.
- Anyone signed in to this store's admin in the same browser: the merchant sees the live store, not the maintenance page. To see what visitors see, open a private window.
- Customers signed in to their account on the store also see the live store, not the maintenance page (since 23.06.2026). There is no maintenance rule for them: it comes from a page-cache change of that date, which stopped serving signed-in customers the shared cached copy of a page, and the maintenance check sits behind that step. Before 23.06.2026 they got the maintenance page like any visitor. The merchant has no setting to change this.

The admin panel and its sign-in page are never closed by maintenance, whatever **Allow IP addresses** holds. A wrong or missing address cannot lock the merchant out: they sign in to the admin as usual and switch maintenance off themselves.

### Customer sessions are NOT cleared on maintenance entry

Switching maintenance ON does not log out existing customer sessions — it only changes what happens on the **next request**. Any customer currently inside the checkout flow can complete their order as long as their request hits the server while the maintenance flag flips (race-window behaviour). For a deterministic "all customers locked out at moment T" semantic, the merchant should plan around the inherent eventual-consistency.

## Related

- [[settings-general-maintenance]] — the Maintenance status box (switch, landing page, IP whitelist, storage split).
- [[settings-general]] — hub.
- [[maintenance]] — storefront-page entry documenting what the customer sees during maintenance.

## Open questions

- ✅ Resolved: signed-in customers see the live store since 23.06.2026, as a side effect of the page-cache rule for signed-in customers; maintenance has no rule of its own for them.
- ✅ Resolved: no lockout is possible. Maintenance never closes the admin panel or its sign-in page, so the merchant switches it off without CloudCart's help.
