---
type: feature
nav_path: "Apps → Image Health → Health score → Image credits"
route_name: apps.image_health.settings
route_path: /admin/apps/image_health/settings
aliases: ["Image credits", "Image Health credits", "Image Health price", "Image Health packs", "Image Health plans", "Image scan, whole catalog", "Image scan plan", "AI image checks per month", "Images are locked", "This image is not included in the free plan", "Waiting for an AI check", "images without AI check", "Image Health free plan", "Кредити за „Здраве на снимките“", "Кредити за снимки", "Сканиране на снимки, целият каталог", "AI проверки на снимки на месец", "Заключени снимки", "Тази снимка не е включена в безплатния план", "Тази снимка все още няма AI проверка", "Цена Здраве на снимките"]
tags: [apps, products, images, credits, plan-gate, billing]
plan_gates: ["image_health"]
created: 2026-11-03
updated: 2026-11-17
source_count: 6
---

> Part of [[apps-image-health]]. See the hub for scans, the automatic re-check and uninstalling.

Aspect pages:

- [[apps-image-health-credits-locked]] — why an image is **locked** or **waiting for an AI check**, the notices shown, and what changes when a plan ends or is bought.

# Image Health — plans, credits and what is free

## Purpose

What Image Health gives for free, what a plan opens, what a credit buys, and why an image can be **locked** or **waiting for an AI check**. Plan feature *"Image Health credits per month"* / *"Кредити за „Здраве на снимките“ на месец"*.

## Where to find it

**Apps → Image Health → Health score**, the **Image credits** card: *"{used} / {limit} used this month"*, the current plan's name or **Free plan**, and **Choose a plan** / **Change plan**, which open the purchase panel with the current prices. The same **Choose a plan** button sits on the locked / waiting notice shown on the Health score tab, the Issues tab and a product's panel.

## What the merchant can do here

- See the credits used this month and the renewal date (*"Renews on {date}."*).
- Choose a plan (the flat image scan plan or an AI pack) or change to another.

## Settings & fields

### Free, scan plan, AI pack

Technical checks (size, proportions, format, alt text, image count, colours without an image) cost nothing and always run on the **whole catalog**. Only the AI check of an image costs a credit. Card text: *"Any plan shows the technical checks for your whole catalog. One credit is one AI check of an image, best sellers first, and an image that has not changed is not checked or charged again. Part of the credits stays free for AI fixes."*

| | No plan (free) | Image scan plan | AI pack |
|---|---|---|---|
| Store score, counts per severity, most common problems | Whole catalog | Whole catalog | Whole catalog |
| An image's score, technical problems, recommendations and fixes | The **50 best-selling images** only | **Every image** | **Every image** |
| AI checks a month | 50 credits | 50 credits | 1 000, 5 000 or 20 000 credits |
| AI results on show | This month's best sellers, up to 50 | Same as free | **Every image already checked**, at no further cost |

### The plans

| Plan (name in the purchase panel) | Credits a month | Monthly (seeded) | Yearly (seeded) |
|---|---|---|---|
| *"Image scan, whole catalog"* / *"Сканиране на снимки, целият каталог"* | 50 (the free allowance) | 5 EUR | 50 EUR |
| *"1 000 AI image checks per month"* / *"1 000 AI проверки на снимки на месец"* | 1 000 | 9 EUR | 90 EUR |
| *"5 000 AI image checks per month"* | 5 000 | 29 EUR | 290 EUR |
| *"20 000 AI image checks per month"* | 20 000 | 79 EUR | 790 EUR |

The prices are the ones the platform's setup seeds into the plan catalog: the three AI packs since 26 October 2026, the scan plan since 5 November 2026. The code marks the AI-pack prices as a proposal awaiting product sign-off. The live price is the one the purchase panel shows.

Each name ends in *"— monthly"* / *"— месечно"* or *"— yearly (2 months free)"* / *"— годишно (2 месеца безплатно)"*; a year costs ten months. All plans are one ladder: buying one **replaces** the previous one (moving from the scan plan to an AI pack does not charge for both). The free 50 is not added to a pack: the limit is the pack's value, or 50 without one.

## Business rules

### One credit is one AI check of one image

- An image that has not changed is **never sent to the AI, or charged, again**. On the free allowance a best seller already checked in an earlier month comes back into the month's 50 without spending a credit.
- Credits go to the best sellers first (by revenue, main image first). What does not fit this month waits for the next one, so with a pack smaller than the catalog the AI part catches up month by month while the technical part is complete from the first scan.
- **10% of the month's credits are kept for AI fixes** and are out of reach of the checks (5 of the free 50), so a fix is always possible early in the month.
- Turning off **Check images with AI** ([[apps-image-health-checks]]) sends no image to the AI and spends nothing on checks; the technical checks keep working and nothing counts as waiting.
- The month is the store's calendar month in its time zone, and credits renew on the 1st. The new month's credits are handed out the next time the app's results are opened (not while a scan runs), and images waiting for their AI check are then picked up in the background.

### When the AI fails

The credit pays for the AI check alone, so an AI failure **gives the credit back**; the image is sent again at the next scan.

### Locked and waiting images

Without any plan, an image outside the 50 best sellers is **locked** (no score, problems or fixes on show); any plan, the 5 EUR scan plan included, opens every image. An image whose details are shown but whose AI check has not run yet is **waiting for an AI check**. The notices, how the Issues tab lists them, and what happens when a plan ends or is bought are on [[apps-image-health-credits-locked]].

### Credits for AI fixes

AI fixes ([[apps-image-health-fixes]]) spend the credits left this month, the 10% kept for them included, and work only on images whose details are shown. With none left: *"You have no credits left this month. Choose a bigger plan to use this fix."* / *"Нямате оставащи кредити за този месец. Изберете по-голям план, за да използвате тази поправка."*

## Related

- [[apps-image-health]] — hub.
- [[apps-image-health-fixes]] — what fixes cost.
- [[apps-image-health-checks]] — the technical and AI checks.
- [[apps-image-health-credits-locked]] — locked and waiting images.
- [[plan-vs-feature-pack]] — plan features and packs.

## Open questions

- Live plan prices: the table gives the seeded prices. The setup only creates a pack that does not exist yet, so a price changed later in CloudCart's plan catalog (production database) is not in the code; the purchase panel, or the billing catalog, shows the current one.
