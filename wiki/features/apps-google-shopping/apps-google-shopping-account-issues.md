---
type: feature
nav_path: "Apps → Google Shopping → Overview / Products → Your products in Google"
route_name: apps.google_shopping.overview
route_path: /admin/apps/google_shopping, /admin/apps/google_shopping/products
aliases: ["Your products in Google", "What to fix", "Google Shopping account issues", "Merchant Center account status", "Google is not showing your products yet", "Shopping ads are not turned on", "initial review Merchant Center", "products not showing in Google Shopping", "Open Merchant Center"]
tags: [apps, google, shopping, merchant-center, account-status, issues]
plan_gates: ["google_shopping"]
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---
# Google Shopping → Your products in Google (account status)

> Part of [[apps-google-shopping]]. See the hub for the other aspects (settings, products, status, auto-sync, feed formatter, batch upload).

## Purpose

Two blocks at the top of the Google Shopping app report what Google itself says about the connected **Merchant Center account**: a warning while Google has not finished the account's **initial review**, and the **Your products in Google** card with how many products are active, pending, disapproved or expiring per program, and the account-wide problems that block them (**What to fix**). Most of what keeps a store's products out of Google is a Merchant Center account setting (shipping, currency, the website) that Google reports only product by product; the card shows each such problem once, with the number of products it affects and what to do.

## Where to find it

Sidebar → Apps → **Google Shopping**. The initial-review warning shows above the tabs on every tab once a Google account is connected. The **Your products in Google** card shows on the **Overview** tab (`/admin/apps/google_shopping`) and the **Products** tab (`/admin/apps/google_shopping/products`).

## What the merchant can do here

- Read whether Google has finished reviewing the Merchant Center account, per program.
- See the product counts per program (and per country, for a store Google shows in several).
- Read **What to fix**: each blocking problem, how many products it affects, what to do, and a **Learn more** link to Google's help.
- Open Merchant Center with the **Open Merchant Center** button to make the change there.

## Settings & fields

### Initial-review warning

While Google has not finished the initial review of the Merchant Center account, a warning names the program still waiting:

| Waiting | Heading |
|---|---|
| Free listings and Shopping ads | *Google is not showing your products yet* |
| Free listings only | *Google is not showing your products in free listings yet* |
| Shopping ads only | *Google is not showing your products in Shopping ads yet* |

For both programs the text adds that until the review is done Google does not check or show any of the products, and that it removes products it has not checked after about a week. Every variant ends with the steps: *"Open Merchant Center and complete the steps Google lists there, such as business details, website, shipping and returns. Once Google approves the account, your products are checked automatically."* The **Open Merchant Center** button opens the account. Only the merchant can complete the review; nothing in CloudCart speeds it up.

### Your products in Google

| Part | What it shows |
|---|---|
| Program rows | One row per program, as Merchant Center reports it for the whole account: **Active**, and when not zero **Pending**, **Disapproved** and **Expiring** counts. With several target countries the row also names the country. Programs: Shopping ads, Free listings, Dynamic remarketing, YouTube ads, Demand Gen ads, Free local listings, Local inventory ads. |
| Shopping ads note | *"Shopping ads are not turned on, so your products can show only in free listings. To show them in Shopping ads, link a Google Ads account in Merchant Center."* — shown when no Google Ads account is linked. |
| **What to fix** | Each issue Google reports, with a badge such as *12 products*, a line on what to do, the programs it affects and **Learn more**. |
| No issues | *"Google reports no issues that block your products."* |
| Footnote | *"The numbers cover the whole Merchant Center account, including products not sent from this store. They are refreshed every hour."* |

The card is hidden when Google reports no counts, no issues and nothing about Shopping ads.

### Plain-language issue titles

Google words its issues for a feed file and only in English, so the most frequent ones get their own title and instructions in the admin's language. Examples:

| Title | What it says to do |
|---|---|
| *Shipping costs in Merchant Center are in a different currency than your prices* | In Merchant Center, Settings › Shipping and returns: set the shipping costs in the currency of the product prices. |
| *No shipping is set up in Merchant Center* | Add a shipping service with delivery times and costs for the country sold to. |
| *Products have no weight* | Set a weight on the products, or a default weight in the app settings, then send them again. |
| *Google cannot open the product pages* | Check the products are active and visible and the store is open to visitors. |
| *Product links do not match the store website in Merchant Center* | Set the online store website in Merchant Center to the store's primary domain. |
| *Products have a price of 0* | Set a price, or leave them out of the products sent to Google. |
| *The price in Google differs from your store* / *The availability in Google differs from your store* | Send the products to Google again. |
| *Google has not processed the product image yet* | No action; Google tries again within 3 days. |
| *Product images are too small* | Upload images of at least 500 × 500 pixels. |

A policy issue Google does not name here gets *"Google does not allow these products in Shopping. Leave them out of the products sent to Google, or ask Google for a review in Merchant Center if you think this is a mistake."* Any other issue shows Google's own English text. The same titles appear per product in **Show details** ([[apps-google-shopping-products-disapprovals]]).

## Business rules

### Account-wide, not this store's upload only

The counts and issues come from Google for the whole Merchant Center account. A merchant who also feeds the same account from elsewhere sees those products counted too. The per-product view of what CloudCart sent is the table on [[apps-google-shopping-products]].

### Refreshed hourly

The account status is read from Google at most once an hour; a change made in Merchant Center shows on the card within the hour.

### Shopping ads need a linked Google Ads account

Without a linked Google Ads account, products can show only in free listings, whatever destinations the products carry.

## Related

- [[apps-google-shopping]] — hub.
- [[apps-google-shopping-products]] — the per-product table on the same tab.
- [[apps-google-shopping-products-statuses]] — how each row's status is set and refreshed.
- [[apps-google-shopping-products-disapprovals]] — per-product **Show details**.
- [[apps-google-shopping-settings]] — default weight and the Merchant Center ID.
- [[apps-google-shopping-feed-formatter-payload]] — the shipping weight sent per product.

## Open questions

None.
