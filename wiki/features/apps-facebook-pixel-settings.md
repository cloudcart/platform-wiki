---
type: feature
nav_path: "Apps → XML Feed → Facebook → Settings"
route_name: apps.facebook.settings
route_path: /admin/apps/xml_feed/facebook/settings
aliases: ["Facebook Pixel Settings", "Meta Pixel Settings", "Facebook CAPI Settings"]
tags: [apps, facebook, meta, pixel, capi, settings]
plan_gates: ["facebook.capi"]
created: 2026-06-08
updated: 2026-12-11
source_count: 4
---
# Facebook Pixel + CAPI → Settings

## Purpose

The **Settings** tab is where the merchant enters the **Pixel ID** + **Access Token** + **Test Event Code** and toggles the server-side **Conversions API (CAPI)** on/off. See [[apps-facebook-pixel]] for the full feature set.

## Where to find it

Sidebar → Apps → XML Feed → Facebook → **Settings tab** (`/admin/apps/xml_feed/facebook/settings`). The Pixel has no app of its own: it is part of the Facebook catalogue feed app, so the merchant installs **XML Feed → Facebook** to set it.

## What the merchant can do here

### Configuration

The Settings UI exposes these fields for the Pixel + CAPI half of the integration:

| Field | Stored as | Notes |
|---|---|---|
| **Facebook Pixel ID** (BG: *Facebook Pixel ID*) | `pixel` | Numbers only, e.g. `432543676657523`; not the whole Pixel code. |
| **Access token** (BG: *Access token*) | `token` | The Conversions API token from Meta Events Manager → the Pixel → Settings → Conversions API → *Generate access token* (Meta shows that link only to users with developer rights for the business). Required for the server path. |
| **Test event code** (BG: *Test event code*) | `test_event_code` | Optional: the code from Meta Events Manager → Test events. While it is filled, every server (Conversions API) event carries it; browser-pixel events never do. Meta still counts tagged events for ads, so empty it after testing. |
| **Enable CAPI** (BG: *Enable CAPI*) | `capi_status` | Switches the server path on. |
| **Enable Extended ViewContent** (BG: *Активиране на разширен изглед на съдържанието*) | `product_group` | Help: *"Enable custom ViewContent event for products listings pages"*. On: category, collection, vendor and tag pages also send a ViewContent event (content type `product_group`). Off: only product pages send ViewContent. |

The same Settings page also carries the **product catalogue feed** fields (the included-products filter); the feed has no currency field and no category-mapping tab ([[apps-xml-feed-facebook]]). Pixel, Conversions API and catalogue feed are one configuration: they share the app key `app.xml_feed.facebook`.

### Advanced matching

There is no advanced-matching field here. The pixel itself is started with a signed-in customer's e-mail and phone, and the events carry the customer fields listed on [[apps-facebook-pixel-payload-reference]]. Meta's own Automatic Advanced Matching is a setting of the pixel in Meta Events Manager.

### What the merchant CANNOT do here

- View Pixel analytics inside CloudCart (Meta Events Manager does that), toggle single events or add custom ones ([[apps-facebook-pixel-events]]).

## Settings & fields

App key: `app.xml_feed.facebook`, shared with the catalogue feed.

## Business rules

### Plan gate

The server path (CAPI) needs the plan feature `facebook.capi`. Saving with **Enable CAPI** on and a token filled, on a plan without it, is refused with *"The Facebook Conversions API (CAPI) service is paid"* (*"Услугата Facebook Conversions API (CAPI) е платена"*) and a button to buy the feature ([[plan-features]]). Without it only the browser pixel sends events. When a paid feature lapses for a missed payment, **Enable CAPI** is switched off and the admin shows an important alert: *"The "…" functionality for the "…" application has been disabled due to a missed or delayed payment."* (*"Функционалността "…" за приложението "…" е деактивирана поради пропуснато или забавено плащане."*); after payment the merchant switches it on again.

With the feature, the save sends Meta one server event named `testCustomEvent` with the token; when **Test event code** is filled in, the event carries that code, which routes it to that code's test view in Meta's Events Manager. If Meta refuses it, the save is refused and Meta's own message is shown under **Access token**. The fields have no length check of CloudCart's own.

### Access Token

CloudCart does not refresh the token: if Meta invalidates it, the merchant pastes a new one; meanwhile only the browser pixel sends.

### Test Event Code workflow

1. Open Meta Events Manager → Test Events and copy the code shown (it changes per session).
2. Paste it into **Test Event Code** and save.
3. Trigger events on the storefront: the **server** events appear in Meta's Test Events panel tagged with the code. Browser-pixel events never carry it, so with **Enable CAPI** off nothing is tagged.
4. Empty the field and save; the tag stops from the next event on. Meta counts events sent with the code for ads too (*"Events sent with test_event_code are not dropped"*, https://developers.facebook.com/documentation/ads-commerce/conversions-api/using-the-api, read 18.11.2026).

### Switching the Pixel off

- **Empty the Facebook Pixel ID** and save: the browser pixel no longer loads, and with it the Conversions API leg, which is sent from the same storefront script.
- **Uninstall** the Facebook sub-feed of XML Feed: Pixel, Conversions API and catalogue feed all stop.
- **Stop task** on the Status tab ([[apps-xml-feed-status-tab]]) stops only the feed's generation; the Pixel and Conversions API keep running.
- **Enable CAPI** off stops only the server leg.

### Other pixels on the page

The app's pixel is independent of any Meta pixel the merchant places in Google Tag Manager or Custom CSS/JS: each runs, and emptying the Pixel ID here stops only the app's. The app's pixel waits for the Targeting group; a Tag Manager container waits for the Performance group and the tags in it follow the consent settings made in Tag Manager ([[apps-google-tags]]). A Nitrogen storefront loads its pixels itself ([[headless-analytics-consent]]).

### Cookie consent gating — Targeting group

Both legs wait for the `targeting` cookie group; when the GDPR app is off nothing gates them. Before any answer it counts as the group's saved **Default state**: accepted as shipped; saved off, nothing fires until the visitor accepts ([[apps-gdpr-cookies-groups]]). See [[apps-gdpr-overview-script-gating]].

### One Pixel ID per store

One Pixel ID per store; further pixels go through [[apps-google-tags]].

## Related

- [[apps-facebook-pixel]] — hub (event vocabulary, dedup, page address on server events).
- [[apps-xml-feed]] — the product catalog feed half (same app key, same settings page).
- [[apps-facebook-comments]] — sister Facebook integration (different scope).
- [[apps-gdpr-cookies]] — Targeting cookie group gating.
- [[headless-analytics-consent]] — server-side reports from a Nitrogen storefront.
- [[plan-features]] — `facebook.capi` plan-feature definition.

## How it works (verified against backend)

### When the server leg sends

With the plan feature, a token, **Enable CAPI** on and the visitor's consent to the Targeting group; never for a browser signed into the store's admin. Details on [[apps-facebook-pixel-capi]].

### Page address on server events

Every server event carries a full page address since 8 June 2026; nothing on this page affects it ([[apps-facebook-pixel-event-source-url]]).

### Errors never surface to the storefront

A server event that fails (time-out, an error from Meta, a token that stopped working) is recorded as *Facebook CAPI error* in the store's error records, which CloudCart support can read; nothing is retried, and the shopper sees nothing. The admin shows no alert. The merchant sees the effect in Meta Events Manager (the dataset's Overview and Test events).

## Open questions

- What an App Store search for "Facebook Pixel" returns: the catalogue's search words are not in the platform's code.
