---
type: feature
nav_path: "Apps → Google Search Console"
route_name: apps.google_search_console.overview
route_path: /admin/apps/google_search_console
aliases: ["Google Search Console", "GSC", "Search Console", "Google Webmasters"]
tags: [apps, google, seo, verification, search]
plan_gates: []
created: 2026-05-22
updated: 2026-12-11
source_count: 6
---
# Google Search Console

## Purpose

**Google Search Console (GSC)** is Google's portal for a site's indexing status, search queries, crawl errors, sitemaps and security alerts.

The app's one function is **site verification**: it prints Google's verification meta tag on the storefront so Google accepts that the merchant owns the site.

## Where to find it

Sidebar → Apps → install → **Google Search Console**. See [[apps-google-search-console-settings]] for verification setup.

## What the merchant can do here

- Install the app, paste Google's verification meta tag on [[apps-google-search-console-settings]], and switch the app on with **Enable** at the top of its screen. A fresh install starts **disabled**, and the tag is served only while the app is installed and enabled.
- Switch the app off with **Disable**, which removes the tag from the store (and Google then revokes the verification, below).

### What the merchant CANNOT do here

- Read Search Console data, submit sitemaps or request indexing in CloudCart: all of that is done at search.google.com/search-console. The app makes no connection to the merchant's Google account and pulls no data.

## Settings & fields

One field, `meta_tag`: the whole tag Google shows, e.g. `<meta name="google-site-verification" content="ABC123" />`. It is required while the app is enabled (*"Meta tag is required"*) and must parse as HTML in the page head: the bare code (`ABC123`) or random text is refused with *"Code must be a valid HTML"*. The storefront prints exactly what was saved. See [[apps-google-search-console-settings]].

## Business rules

### What the tag verifies

The tag goes into the `<head>` of every page of the classic storefront. Google's rules for this method: it verifies a **URL-prefix** property (for example `https://www.store.com/`), checking the home page a signed-out visitor reaches; a **Domain** property (`store.com`, all hosts and protocols) can be verified only with a DNS TXT record. A DNS record goes wherever the domain's DNS is hosted: **Manage DNS** for a domain on CloudCart's nameservers ([[settings-domains-dns-cloudflare]]), otherwise at the registrar or DNS provider. That DNS route is the one for a Domain property and for any further property.

### Redirects: which host carries the tag

A request on the `www` variant or any other domain of the store gets a 301 to the same path on the **primary domain** ([[settings-domains-primary]]). Google looks for the tag on the page a signed-out visitor is redirected to, and follows redirects within the same domain (the `www` variant to the bare host and back) but not to another domain. So the tag it finds is the one on the primary domain's home page, and a URL-prefix property for another domain of the store that redirects to the primary is verified by DNS instead. The property that matches the store's pages in Search Console is the primary domain's URL prefix, or a Domain property.

### One tag per store

The app stores one tag. A further property that needs a different tag is verified by DNS. A verification file at the store's address root is not possible: the store serves only its own fixed root files ([[storefront-arch-root-files-and-pwa]]).

### Google Analytics and Tag Manager methods

Google's Analytics and Tag Manager verification methods look for Google's own snippet in the page, with the same Google account owning both. On a CloudCart store the Analytics and Tag Manager tags are written by the store's shared app script, not as Google's head snippet ([[apps-google-analytics]], [[apps-google-tags]]); the meta tag of this app is the method the platform provides for.

### Which copy of the page Google checks

Google's verifier identifies itself as a crawler, and crawlers get the store's cached **crawler copy** of a page, kept 1–2 days; guests get a 20-minute copy, and a browser signed in to the admin always gets a fresh page ([[storefront-arch-caching-invalidation]]). So right after the tag is saved, or the app enabled, the merchant's own view shows the tag while Google can still be served an older home page without it, until that copy expires. The Admin GraphQL `purgeStorefrontCache` drops the cached copies at once ([[admin-graphql-api]]).

### Keeping the verification

Google re-checks the tag periodically. Disabling or uninstalling the app removes it from freshly rendered pages; when Google can no longer find it, the property's verification lapses after Google's grace period.

### Indexing does not depend on the app

The app only proves ownership to Google. The store's pages, `robots.txt` and sitemap (`/sitemap.xml`) are served whether or not it is installed, and nothing in CloudCart's indexing waits for it. Search Console adds the reports and the sitemap submission on Google's side ([[seo-search-console-indexing]]).

### Nitrogen storefronts

The tag is printed by the classic storefront's page layout. The Storefront API does not hand it out, so a domain served by a Nitrogen storefront carries it only if the storefront's own code adds the tag to its head; otherwise that domain is verified by DNS ([[headless-legacy-vs-nitrogen]]).

### Language sites (Multilang)

Each language site of [[apps-multilang]] is its own store with its own apps and settings. A sister site carries a verification tag only when this app is installed, enabled and filled on that site's own admin; the master's tag is not copied ([[apps-multilang-create-step]]).

### Marketing setup checklist

The Search Console step of the Marketing setup checklist ([[marketing]]) is marked done when a verification is set, even if the merchant did not tick it.

### Permission

Installing and editing need the **Apps** permission.

## Related

- [[apps]] — App Store.
- [[apps-google-search-console-settings]] — the Meta tag box.
- [[apps-google-shopping]] — Merchant Center has its own verification field.
- [[seo-search-console-indexing]] — what Search Console shows for a CloudCart store.
- [[settings-domains-primary]] — the primary domain and its redirects.
- [[storefront-arch-caching-invalidation]] — cached copies for guests and crawlers.
- [[marketing-seo]] — SEO landing.

## Open questions

(None currently outstanding for this page.)
