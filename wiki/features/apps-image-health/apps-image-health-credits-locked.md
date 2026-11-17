---
type: feature
nav_path: "Apps → Image Health → Health score → Image credits"
route_name: apps.image_health.settings
route_path: /admin/apps/image_health/settings
aliases: ["Images are locked", "This image is not included in the free plan", "Waiting for an AI check", "images without AI check", "Image Health locked images", "Image Health plan expired", "Заключени снимки", "Тази снимка не е включена в безплатния план", "Тази снимка все още няма AI проверка"]
tags: [apps, products, images, credits, plan-gate, billing]
plan_gates: ["image_health"]
created: 2026-11-17
updated: 2026-11-17
source_count: 6
---

> Part of [[apps-image-health]], an aspect of [[apps-image-health-credits]].

# Image Health — locked and waiting images

## Purpose

Why an image shows no details (**locked**, outside the free plan) or shows only its technical problems (**waiting for an AI check**), the notices the merchant sees for each, and what happens to the results when a plan ends or is bought. What is free, the plans and what a credit buys are on [[apps-image-health-credits]].

## Where to find it

The locked / waiting notice, with its **Choose a plan** button, is shown on the **Health score** tab, the **Issues** tab and a product's panel under **Apps → Image Health**. The **Image credits** card is on the Health score tab ([[apps-image-health-credits]]).

## What the merchant can do here

- Read which images are locked or waiting, and how many.
- Choose a plan from the notice to open every image, or to check more of them with AI each month.

## Settings & fields

No fields of its own; the plans are on [[apps-image-health-credits]].

## Business rules

### Locked: outside the free plan

Without any plan, an image outside the 50 best sellers has no score, problems or fixes on show: *"This image is not included in the free plan."* (server message *"This image is not included in the free plan. Choose a plan to see its problems."* / *"Тази снимка не е включена в безплатния план. Изберете план, за да видите проблемите ѝ."*). The notice reads: *"Your score covers the whole catalog, but {locked} of {total} images are locked. Choose a plan to see their problems and how to fix them."*

- On the Issues tab, products whose images are all locked are listed last (clean ones too) and marked **Locked** / *"{count} images locked"*; the severity, problem and channel filters match only images whose details are shown.
- A product with no image is never locked: its problem is not about an image.
- Any plan, the 5 EUR scan plan included, opens the details of every image.

### Waiting for an AI check

An image whose details are shown but which has not had its AI check yet shows its technical problems (or *"No technical problems found."*) plus *"Waiting for an AI check."* (server text *"This image has not had its AI check yet."* / *"Тази снимка все още няма AI проверка."*). The Issues list shows *"{count} images without AI check"*. When every image's details are open but the AI is behind, the notice reads: *"Technical checks cover your whole catalog. {locked} of {total} images are still waiting for an AI check. Choose a plan to check more of them each month."*

### When a plan ends or is bought

- A pack that expires or is downgraded mid-month hides the AI results above the new allowance at once, lowest revenue first. Without any plan, the details shrink back to the 50 best sellers.
- Results are kept. Buying a plan again shows them, and unchanged images are not sent to the AI again.
- Buying a pack also resumes the images a scan left waiting for credits.
- The ledger survives an uninstall, so reinstalling does not reset the month.

## Related

- [[apps-image-health]] — hub.
- [[apps-image-health-credits]] — what is free, the plans, what a credit buys.
- [[apps-image-health-checks]] — the technical and AI checks.
- [[apps-image-health-fixes]] — fixes, which need an image's details on show.

## Open questions

None specific to this aspect; see [[apps-image-health-credits]].
