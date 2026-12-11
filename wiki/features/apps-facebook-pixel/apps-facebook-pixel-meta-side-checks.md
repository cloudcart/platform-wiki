---
type: feature
nav_path: "Apps → XML Feed → Facebook → Checking from Meta's side"
route_name: apps.facebook.overview
route_path: /admin/apps/xml_feed/facebook
aliases: ["Meta domain verification", "Facebook domain verification", "Verify domain in Meta Business Suite", "Meta Pixel Helper", "Meta Ads Data Advisor", "Meta Test events", "Check the Facebook Pixel works", "Потвърждение на домейна във Facebook"]
tags: [apps, facebook, meta, pixel, capi, domain-verification, tracking]
plan_gates: []
created: 2026-11-18
updated: 2026-12-11
source_count: 4
---

> Part of [[apps-facebook-pixel]]. See the hub for the events, the server path and the settings.

# Facebook Pixel — checking from Meta's side

## Purpose

What a merchant does at Meta to confirm that the Pixel set up in CloudCart works, and how Meta's domain verification is done for a CloudCart store. Everything on this page outside CloudCart is **Meta's rule**, given with the Meta page that states it (all read 18.11.2026).

## Where to find it

In CloudCart: the Pixel settings ([[apps-facebook-pixel-settings]]), the domain's DNS records ([[settings-domains-dns-records]]) and the head code of the storefront ([[design-custom-assets]]). At Meta: Meta Business Suite and Meta Events Manager.

## What the merchant can do here

- **Verify the store's domain at Meta** with a DNS TXT record or a meta tag (below).
- **Watch the events arrive** in Meta Events Manager → the dataset → **Test events**.
- **See the browser events on a page** with Meta's browser extension.

## What the merchant cannot do here

- **Verify with Meta's HTML file.** Meta's third method is a file uploaded to the root of the domain; a CloudCart store cannot place a file of its own at its root ([[storefront-arch-root-files-and-pwa]]). The TXT record or the meta tag is used instead.
- **Verify the store's `*.cloudcart.net` address.** Meta verifies a domain the merchant owns; a DNS record cannot be added to the CloudCart address ([[settings-domains-dns-outside-services]]).

## Settings & fields

None in CloudCart beyond the places named above.

## Business rules

### Domain verification (Meta's rule)

Meta: *"Go to Domains in the Brand safety section of Meta Business Suite's Settings. Click + Add"*, and enter the root domain (*"enter website.com, not www.website.com"*). Methods: a meta tag on the home page, an HTML file at the root, or a DNS TXT record; *"You only need to use one verification method"* (https://www.facebook.com/business/help/286768115176155, https://developers.facebook.com/documentation/sharing/domain-verification/verifying-your-domain).

In a CloudCart store:

- **DNS TXT record** — when the domain is on CloudCart's DNS, add the TXT that Meta shows in the **Manage DNS** table of the domain (host `@`, the value as Meta gives it): [[settings-domains-dns-outside-services]], which also gives Meta's waiting time. When the DNS is at the merchant's own provider, the record goes there.
- **Meta tag** — paste the tag Meta shows into the head code on [[design-custom-assets]]; it is placed in the head of every storefront page, the home page included.

The Meta pages read do not name verification as a condition for the Pixel or the Conversions API. Meta does say the page address sent with a server event *"should match the verified domain"* (https://developers.facebook.com/documentation/ads-commerce/conversions-api/parameters/server-event). CloudCart sends the store's own page addresses ([[apps-facebook-pixel-event-source-url]]), so the domain to verify is the one the store is visited on.

### Test events (Meta's tool)

Meta Events Manager → **Data sources** → the dataset → **Test events** shows browser and server events as they arrive (https://www.facebook.com/business/help/1624255387706033). For server events Meta gives a test code: it is pasted into **Test event code** in the Pixel settings ([[apps-facebook-pixel-settings]]) and emptied after testing.

### Meta's browser extension

**Meta Ads Data Advisor**, formerly **Meta Pixel Helper**, is Meta's free extension for Chrome and Edge. It shows the number of Pixel events fired on the open page and flags broken events; an ad blocker must be off for it to see them (https://developers.facebook.com/documentation/meta-pixel/support/meta-ads-data-advisor). It sees only the browser events; the server events are seen in Test events.

The app starts its pixel once per page, with the Pixel ID from [[apps-facebook-pixel-settings]]. A second Meta pixel the merchant placed in Google Tag Manager or Custom CSS/JS runs as well, and CloudCart's events are recognised by their fields ([[apps-facebook-pixel-payload-reference]]).

### What a check can show that is not a fault

- **Browser events missing for a visitor who refused cookies.** The browser pixel waits for the visitor's consent to the targeting group ([[apps-facebook-pixel-settings]]).
- **Events CloudCart did not send.** Meta's pixel can add its own automatic events (Meta: *"Automatic events are actions that your pixel receives from your website that don't require you to add any additional code"*; switched in Events Manager → Datasets → the dataset → Settings → **Automatic events**, https://www.facebook.com/business/help/555177831677798).
- **One event counted once though sent twice.** CloudCart sends each event from the browser and from the server with the same event ID; Meta keeps the first and discards the other within 48 hours (https://developers.facebook.com/documentation/ads-commerce/conversions-api/deduplicate-pixel-and-server-events).

## Related

- [[apps-facebook-pixel]] — hub.
- [[apps-facebook-pixel-settings]] — the Pixel ID, token and test code.
- [[apps-facebook-pixel-events]] — the events CloudCart sends.
- [[settings-domains-dns-outside-services]] — adding an outside service's TXT record.
- [[design-custom-assets]] — the head code where a meta tag goes.

## Open questions

None.
