---
type: feature
nav_path: "Sidebar → Marketplace"
route_name: marketplace.home
route_path: /admin/marketplace
aliases: ["Marketplace", "Partner Marketplace", "CloudCart partners", "Partners directory", "Hire an expert", "Hire an agency", "Find a partner", "Marketplace services", "Маркетплейс", "Партньори на CloudCart"]
tags: [marketplace, partners, services, offers, experts]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---
# Marketplace

## Purpose

The **Marketplace** is where a merchant finds and hires **CloudCart partners**: agencies and experts who do work for the store, such as ad campaigns, SEO, migrations, custom development or legal work. In one place the merchant browses partners by service, reads their profiles and reviews, chats with them, receives their offers, pays or declines those offers, and follows the work on each paid service.

The page's own line: *"Hire vetted experts to grow your store — from ad campaigns and SEO to migrations, custom development and legal work."*

The work is done by the partner, not by CloudCart. A partner's offer is an ordinary offer to the store: it is the same offer that appears on [[offers]] and arrives by e-mail, and it is paid under the CloudCart Ecosystem Client Terms.

This is the **hub page** of the Marketplace cluster. The detail is on the sub-pages below.

## Where to find it

Sidebar → **Marketplace** (handshake icon, with a **new** mark), between **Apps** and **Design**. Address: `/admin/marketplace` (route `marketplace.home`). The menu item is on the Vue admin and on the older screens alike.

| Page | Address | Route |
|---|---|---|
| Home | `/admin/marketplace` | `marketplace.home` |
| Partners (browse and search) | `/admin/marketplace/partners` | `marketplace.browse` |
| A partner's profile | `/admin/marketplace/partners/{id}` | `marketplace.partner` |
| Offers, **Offers** tab | `/admin/marketplace/offers` | `marketplace.offers` |
| Offers, **Services** tab | `/admin/marketplace/offers/services` | `marketplace.offers.services` |

An offer opens in a side panel over the page it was opened from; the address then ends in `?offer={number}`, so a reload or a shared link keeps it open.

## Who sees it

The Marketplace has its own row in the staff permissions, **Marketplace** ([[settings-staff-permissions-tree]]).

- The **store owner** always has it.
- A **moderator** has it only when the owner ticks the **Marketplace** row. A moderator created before the row existed does not have it until the owner ticks it.
- Without it the menu item is hidden and the Marketplace addresses open the admin's 404 page.

The Marketplace opened to merchants on 27.11.2026. It needs no app and no particular plan.

## What the merchant can do here

- **Browse partners** by service category, search by name, service or category, and filter by service, country, language, price range and billing — see [[marketplace-partners]].
- **Read a partner's profile**: services with prices, team, specialties, featured work and client reviews — see [[marketplace-partners]].
- **Chat with a partner** and send attachments; the partner can send an offer in the chat — see [[marketplace-partners]].
- **Review a partner** (Quality, Communication, Timeliness) — see [[marketplace-partners]].
- **See every offer from partners**, filter it by status, open it, pay it, decline it, or cancel a recurring one — see [[marketplace-offers]].
- **Follow each paid service**: where the work stands, and approve the delivered work or request changes — see [[marketplace-offers]].

## Settings & fields

The Marketplace has no settings of its own. Its only control is the **Marketplace** permission row (above). The fields of each screen are on the sub-pages.

## Sub-pages (in this cluster)

- [[marketplace-partners]] — the home page, browsing and filtering partners, a partner's profile, ratings and reviews, and the chat with a partner.
- [[marketplace-offers]] — the Offers page: the offer statuses, paying, declining and cancelling, and the Services tab with each service's job stage, Approve and Request changes.

## Business rules

- **Paying is what starts the work.** A partner's offer is paid in the offer panel, the same offer page as on [[offers]], after ticking the CloudCart Ecosystem Client Terms.
- **Recurring services keep billing** until the merchant cancels them. Paid recurring items appear in [[subscriptions]] as well.
- **Questions about the work go to the partner**, through the chat or by replying to the partner's offer e-mail. Payment and checkout belong to CloudCart.

## Related

- [[offers]] — the store's offers list, CloudCart's and partners' alike; the offer page the Marketplace opens in its panel.
- [[settings-staff-permissions-tree]] — the **Marketplace** permission row.
- [[subscriptions]] — recurring partner services after payment.
- [[services]] — CloudCart's own services catalogue (different from partner services).
- [[terms-of-use-third-parties-data]] — the Terms of Use on Experts and partner work.
- [[dashboard]] — the panel that shows the newest open offer.

## Open questions

- The Bulgarian labels of the Marketplace screens come from the production translation table; the menu label is "Marketplace" in Bulgarian as well (verify the screen labels).
