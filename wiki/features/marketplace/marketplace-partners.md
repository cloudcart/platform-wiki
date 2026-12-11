---
type: feature
nav_path: "Sidebar → Marketplace → Partners"
route_name: marketplace.browse
route_path: /admin/marketplace/partners
aliases: ["Marketplace partners", "Browse partners", "Partner profile", "Partner reviews", "Contact partner", "Chat with a partner", "Send a review", "Top rated partners", "My active engagements", "Browse services by category", "Verified merchant", "Local partner"]
tags: [marketplace, partners, reviews, chat, services]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---
# Marketplace — finding and contacting partners

## Purpose

> Part of [[marketplace]]. See the hub for who sees the Marketplace and for the offers pages.

How a merchant finds a CloudCart partner in the Marketplace: the home page, browsing and filtering the partners, a partner's profile with its services and reviews, the chat with the partner, and reviewing a partner.

## Where to find it

Sidebar → **Marketplace**. The home page is `/admin/marketplace`; the partner list is `/admin/marketplace/partners`; a partner's profile is `/admin/marketplace/partners/{id}`.

## What the merchant can do here

- See the **home page**: service categories, top-rated partners, their own active engagements and the latest offers.
- **Browse and search** the partners and filter them.
- **Open a partner's profile** and read its services, prices and reviews.
- **Contact the partner** in a chat, with attachments.
- **Send a review** of the partner.

## Settings & fields

### Home page

The home page is titled **Marketplace services**. Its blocks, top to bottom:

| Block | What it shows |
|---|---|
| **My active engagements** | *"Your latest offers from partners."*: the 3 newest partner offers that are awaiting a decision, accepted, partly paid or declined, as cards. A card shows the partner, the first 3 services (*"+ {count} more"*), the total, how long the offer is still valid (*"Expires in {days} days"*, *"Expires today"*), a **Review offer**, **Pay offer** or **View offer** button and **Contact partner**. **All** opens the Offers page. The block is hidden when there are no such offers. |
| No active engagements | Shown instead when the store has only paid or expired partner offers: *"No active engagements right now"* and *"You have {count} past requests with partners you've worked with — invoices, contracts and threads stay accessible."*, with **View past requests** (the Offers page filtered to paid and expired offers). |
| **Top rated partners** | *"Agencies with the strongest delivery record on the platform."*: a scrolling row of featured partners, hidden when there are none. |
| **Browse services by category** | Category cards (*"Find the right expert for your specific need."*), plus **All services**. A card opens the partner list filtered to that category. **Browse all {count} partners** opens the full list. |

A store that never received a partner offer sees no engagements block at all.

### Partner list and filters

The list (*"Pick a category, filter by subcategory, then send a brief."*) shows partner cards with the partner's logo, rating, starting price (**From**), and a **Local partner** mark for partners in the store's country. A partner without reviews reads **No reviews yet**.

| Control | What it does |
|---|---|
| Search | *"Search by partner name, service or category…"*. Searches from 2 characters. |
| Category buttons, **Subcategory** chips, **Service** | A category button at the top narrows the list to that category (*"Filtering by {category}"*, **Clear filter**); its **Subcategory** chips and the **Service** filter narrow it further. |
| **Country** | Starts as the store's own country, shown as a visible selection that can be widened or cleared. |
| **Language** | The partner's working languages. |
| **Price range** | The service's starting price. |
| **Billing** | **One-time**, **Monthly** or **Yearly** services. |
| **Clear all** | Removes every filter, the country included. |

**Load more** adds the next partners. With nothing found: *"No partners found"*.

### Partner profile

The profile shows the partner's name and tagline, rating and review count, **Years in market**, the languages it speaks (*"Speaks {languages}"*), **About us**, **Specialties**, **Team**, **Clients** and **Featured work**. **Services** lists each service with its billing (**One-time**, **Monthly**, **Yearly**) and **Starting from {price}**. A partner without services reads *"This partner has not published any services yet."*

When the store already works with the partner, the profile says *"You have an ongoing engagement with {name}"* or *"{name} sent you an offer"*, with **Open chat**, **Review offer** or **Pay offer**.

### Chat with the partner

**Contact partner** (or **Open chat**) opens the **Messages** panel. The merchant types a message (*"Type a message…"*), can **Attach a file** (up to 5 files per message), and can switch to **Full screen**. A new conversation starts with the merchant's first message (*"Send the first message to start the conversation."*); files can be attached once the conversation has started. The partner's offers appear in the chat as *"Sent you an offer."*, as a card with **Accept offer** and **Decline** while the offer awaits an answer, then **Pay offer** or **View offer**; declining asks *"Are you sure you want to decline this offer? You will not be able to pay it afterwards."* The offer opens in the offer panel ([[marketplace-offers]]).

## Business rules

### Ratings show from 3 reviews

A partner's score (out of 5, with **Quality**, **Communication** and **Timeliness**) is shown only once it has **at least 3 reviews**. Below that, the card and the profile show only the number of reviews ("1 review", "2 reviews"), with no score and no breakdown.

### Reviewing a partner

**Send a review** on the profile opens a form: a score from 1 to 5 for each of **Quality**, **Communication** and **Timeliness** (all three are required), an optional **Service** (*"e.g. Technical SEO"*) and an optional text.

- A review is **published only after CloudCart's team approves it**. After sending: *"Thanks! Your review will appear once our team approves it."*
- A store reviews each partner **once**: *"You have already reviewed this partner."*
- A failed send: *"The review could not be sent. Please try again."*
- Published reviews are signed **Verified merchant** unless they carry an author name.

### The partner works directly with the merchant

The chat is between the merchant and the partner. CloudCart is not a party to the work ([[terms-of-use-third-parties-data]]).

## Related

- [[marketplace]] — hub.
- [[offers]] — the offer page a partner's offer opens on.
- [[terms-of-use-third-parties-data]] — the Terms of Use on Experts and partner work.

## Open questions

- Bulgarian labels of these screens are in the production translation table (verify).
