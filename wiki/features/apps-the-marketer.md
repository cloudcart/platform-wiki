---
type: feature
nav_path: "Apps → theMarketer → Settings"
route_name: apps.the_marketer.settings
route_path: /admin/apps/the_marketer, /admin/apps/the_marketer/settings
aliases: ["theMarketer", "The Marketer", "TheMarketer", "the_marketer", "theMarketer integration", "Send existing subscribers", "Send newsletter subscribers", "Изпращай абонатите за бюлетина", "Allow theMarketer to create discount codes", "MKTR discount codes", "theMarketer feed", "theMarketer Domain validation", "Имейл и SMS маркетинг автоматизация"]
tags: [apps, marketing, email, sms, newsletter, sync, feeds, discounts, dns, tracking]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 6
---

# theMarketer

## Purpose

**theMarketer** connects the store to a theMarketer account, an outside platform for e-mail and SMS campaigns, automated flows, web push, a points loyalty programme and product reviews. The app tracks visitor behaviour on the storefront, sends orders and their status changes, keeps newsletter subscribers in step in both directions, lets theMarketer read the catalogue through three feeds, and lets theMarketer create single-use discount codes in the store. Campaigns themselves are built and sent in theMarketer, not in CloudCart's own [[marketing-campaigns]].

## Where to find it

Sidebar → **Apps** → find **theMarketer** in the catalogue (Marketing category, marked beta) → **Install**. The app is free on every plan and needs a theMarketer account. After install, the app opens at `/admin/apps/the_marketer` (Overview) with the **Settings** tab at `/admin/apps/the_marketer/settings`.

## What the merchant can do here

- Enter the three keys from theMarketer and check them with **Test connection**.
- Choose what the store sends to theMarketer: orders, newsletter subscribers, and whether theMarketer may create discount codes.
- Send the subscribers the store already has with **Send existing subscribers**.
- Copy the four addresses to paste into theMarketer (three feeds and the discount-codes address).
- Add theMarketer's sending-domain DNS records to the store's domain by uploading theMarketer's DNS file.

## Settings & fields

### Connect theMarketer

| Field | What it holds |
|---|---|
| **Tracking key** | Turns on visitor tracking on the storefront. |
| **REST API key** | Lets the store send orders and subscribers, and protects the feeds. After saving, the field shows a mask; leaving the mask keeps the stored key. |
| **Customer ID** | The theMarketer account the store sends to. |

theMarketer shows the keys under its Settings → Technical integration. **Test connection** checks the REST API key and Customer ID as typed, without saving: *"Connected."* or *"theMarketer did not accept the REST API key and Customer ID. Copy them again from Settings → Technical integration in your theMarketer account."*

### Data sent to theMarketer

All three switches are **on** after install.

| Switch | Effect |
|---|---|
| **Send orders and order status changes** | Every new order is sent when it is placed and again at each status change. |
| **Send newsletter subscribers** | Only people who agreed to receive marketing are sent; an unsubscribe in the store is sent too. |
| **Allow theMarketer to create discount codes** | theMarketer can ask the store for a code. With the switch off, it gets none. |

**Send existing subscribers** sits under the switches: *"{count} contacts in your store agreed to receive marketing. New subscribers are sent automatically; this sends the ones you already have. Contacts that were already sent are skipped."* After a confirmation it runs in the background, a few minutes for a large list, and shows its progress and the last run's result. It needs the keys saved and **Send newsletter subscribers** on and saved (*"Turn on "Send newsletter subscribers" and save the settings first."*); a second run while one is going gives *"Existing subscribers are already being sent. Wait for that to finish."*

### Addresses for theMarketer

Shown only once the keys are saved, because every address contains the REST API key: *"Save the keys above first…"*. Each has a **Copy** button and a hint where it goes in theMarketer.

| Address | Path on the store | Paste into theMarketer |
|---|---|---|
| Products feed | `/app/feed/themarketer/products.xml?key=…` | Settings → Products → Product feed |
| Categories feed | `/app/feed/themarketer/categories.xml?key=…` | Settings → Products → Categories feed |
| Brands feed | `/app/feed/themarketer/brands.xml?key=…` | Settings → Products → Brands feed |
| Discount codes webhook | `/app/feed/themarketer/discount-webhook?key=…` | Settings → Coupons → Discounts webhook URL |

The box also says: the **main domain** of the theMarketer account must be the store's primary domain, because theMarketer reads the feeds and creates codes only there (other domains go under Settings → Technical integration → Extra domains); and after a REST API key change, all four addresses must be pasted again.

### Email domain

theMarketer's **Domain validation** step asks for DNS records on the domain it sends from. What the box offers depends on the store's domain:

- **DNS managed in CloudCart** ([[settings-domains-dns-cloudflare]]): download theMarketer's DNS settings file (.csv), upload it here, **Check the file** to see each record's planned change, then confirm. An existing SPF record gets theMarketer added to it instead of a second SPF; an existing DMARC record is kept; CNAME records have the proxy turned off. Nothing changes until the merchant confirms. Then **Verify** in theMarketer. The screen asks not to use theMarketer's "Connect with Cloudflare".
- **DNS hosted elsewhere:** the records are added at that DNS provider, following the same SPF / DMARC / unproxied-CNAME advice. The box shows that advice instead of an upload: *"Your domain's DNS is not managed in CloudCart. Add the records from theMarketer's Domain validation step at your DNS provider:"*
- **Only a CloudCart address:** there is no domain to validate; theMarketer sends from its own domain.

A file that is not theMarketer's gives *"This is not theMarketer's DNS file. Download it again from the Domain validation step in theMarketer (columns Name, Type, Value, Priority)."* Changing DNS from here also needs the staff **Settings** permission.

## Business rules

- **Storefront tracking needs the Tracking key and the app switched on.** It records page, product, category, brand and search views, cart and wishlist changes, checkout start, the order, and the e-mail a visitor gives. With the [[apps-gdpr-overview|GDPR app]] on, tracking waits until the visitor accepts the **targeting** (marketing) cookie group ([[apps-gdpr-cookies-groups]]). A headless storefront (Nitrogen) receives theMarketer among its pixels under the same group ([[headless-analytics-consent]]); the new checkout sends the checkout start and the order ([[checkout-v2-tracking]]).
- **Orders and subscribers are sent in the background,** never holding up checkout or an admin status change.
- **Subscriber consent:** an e-mail counts as subscribed when its marketing subscriber record consents (not unsubscribed, not bounced); for a customer with no subscriber record, the customer's own marketing flag decides ([[marketing-consent-collection]]).
- **Unsubscribes come back hourly.** Contacts who unsubscribed in theMarketer lose e-mail marketing consent in the store: their e-mail channels are unsubscribed and the customer's marketing flag is set to no ([[marketing-subscribers]]).
- **Discount codes:** each code starts with `MKTR`, is usable once, applies to the whole store, starts today, and ends with the expiry date theMarketer sends (valid through that whole day). It is a fixed amount, a percentage (up to 100) or free shipping, and appears in the store's discounts list named "theMarketer MKTR…" ([[marketing-discounts]]). Codes are created whatever the store's plan.
- **Feeds** list active, published products with their variants and stock, the categories with their paths, and the brands. They are built when theMarketer requests them.
- **Uninstalling** removes the app's settings, including the keys.

## Related

- [[apps]] — App Store hub.
- [[marketing-subscribers]] — the subscriber records that are synced.
- [[marketing-consent-collection]] — how marketing consent is collected.
- [[apps-gdpr-overview-script-gating]] — how cookie consent gates tracking scripts.
- [[marketing-discounts]] — the discounts list where the `MKTR` codes appear.
- [[settings-domains]] — the store's domains and DNS.
- [[apps-mailchimp]] — another outside e-mail marketing integration.

## Open questions

None.
