---
type: feature
nav_path: "Apps → XML Feed → Facebook → Events & dedup"
route_name: apps.facebook.overview
route_path: /admin/apps/xml_feed/facebook
aliases: ["SubscribedButtonClick", "Meta automatic events", "double AddToCart", "AddToCart fires twice", "duplicate add to cart event", "Meta over-counts AddToCart", "events I did not send", "Microdata event", "auto-collected events Meta", "двойно AddToCart", "събития, които не сме изпратили"]
tags: [apps, facebook, meta, pixel, capi, events, tracking]
plan_gates: ["facebook.capi"]
created: 2026-11-17
updated: 2026-12-11
source_count: 4
---

> Part of [[apps-facebook-pixel]], an aspect of [[apps-facebook-pixel-events]].

# Facebook Pixel — events that look duplicated

## Purpose

Answers the recurring report *"the store sends AddToCart twice"* or *"Events Manager shows events we never set up"*: which entries come from Meta's own pixel rather than from CloudCart, why one add to cart is one `AddToCart` from the platform, and where Meta's automatic events are switched off. The fixed list of events CloudCart sends is on [[apps-facebook-pixel-events]].

## Where to find it

No admin screen: the events are read in **Meta Events Manager**. The Pixel itself is configured on [[apps-facebook-pixel-settings]].

## What the merchant can do here

- Compare the entries in Events Manager with the fixed list of events CloudCart sends ([[apps-facebook-pixel-events]]).
- Have whoever administers the Meta Business account switch Meta's automatic events off in Events Manager.

## Settings & fields

No fields in CloudCart; Meta's automatic events are set in Meta Events Manager (below).

## Business rules

### Meta Events Manager also shows events CloudCart never sent

The Meta pixel does **its own automatic tracking** on top of whatever the store sends. Once the pixel script is on the page, Meta can record interactions by itself — most visibly **`SubscribedButtonClick`**, which fires when a visitor clicks a button, including the **Buy / Add to cart** button.

So an event appearing in Events Manager is **not** proof that CloudCart sent it. The store's own vocabulary is the fixed list on [[apps-facebook-pixel-events]]; anything outside it (`SubscribedButtonClick`, `Microdata`, other auto-collected signals) originates in Meta's pixel, not in the platform.

**Merchant-visible consequence:** a click on *Buy* can show **two entries** around the same moment — CloudCart's `AddToCart` and Meta's automatic `SubscribedButtonClick`. That reads like the store fired twice, and is a recurring report from merchants and their ad agencies. It is not double-sending: they are two different events, one of which the platform did not send.

**Where it is controlled:** these automatic events are switched on and off in **Meta Events Manager** (the pixel's automatic / auto-collected event settings), by whoever administers the Meta Business account. There is no CloudCart setting for them — the merchant or their agency turns them off on Meta's side.

### One add to cart = one `AddToCart` from the platform

The storefront fires a **single** `AddToCart` per add. (An earlier defect in which two listeners — the product-added and the product-updated hooks — each fired one has been fixed; the deployed listener is single and idempotent.)

Every CloudCart `AddToCart` carries `content_ids`, `contents[]` (with `item_price` and `title`), `value`, `currency`, `content_type` = `product` and an `eventID` ([[apps-facebook-pixel-payload-reference]]). An `AddToCart` in Events Manager without product IDs or value was therefore not sent by CloudCart; it comes from Meta's own pixel features or from another pixel on the page.

When judging a suspected duplicate, note that `AddToCart` carries a **per-event generated** `event_id`, not a deterministic one like `Purchase` (see *Dedup via `event_id`* on [[apps-facebook-pixel-events]]). Two `AddToCart` calls therefore carry two different ids, and Meta cannot dedupe them — so a real double-fire would genuinely double-count, while Meta's own automatic events are simply a different event type and never dedupe against `AddToCart` at all.

## Related

- [[apps-facebook-pixel]] — hub.
- [[apps-facebook-pixel-events]] — the fixed event vocabulary and the `event_id` dedup rules.
- [[apps-facebook-pixel-capi]] — the server-side leg.
- [[apps-facebook-pixel-settings]] — Pixel ID and Test Event Code.

## Open questions

- A reported Meta PCM plugin `event_id` mismatch is an open question on [[apps-facebook-pixel-events]].
