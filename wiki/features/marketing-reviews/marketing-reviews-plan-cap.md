---
type: feature
nav_path: "Marketing → Apps → CloudCart Reviews → Reviews → (plan feature)"
route_name: apps.product_review.reviews
route_path: /admin/apps/product_review/reviews
aliases: ["product_reviews_added_rating", "Review plan cap", "Reviews paid feature", "Review feature pack", "Add review by hand"]
tags: [marketing, apps, reviews, plan-gates, billing]
plan_gates: ["product_reviews_added_rating"]
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

# Reviews — plan feature for adding reviews by hand (`product_reviews_added_rating`)

> Part of [[marketing-reviews]]. See the hub for related aspects (queue, modals, arrival flows, submission rules, replies, Q&A tab).

## Purpose

What the plan feature `product_reviews_added_rating` controls in the Product Reviews app: whether the merchant may **add a review or a question by hand** in the admin. It is an on / off feature; nothing is counted. Reviews and questions that customers send from the storefront are not checked against it. The plan-gate model in general is on [[plan-gates]] and [[plan-vs-feature-pack]].

## Where to find it

Sidebar → **Marketing** → **Apps** → **CloudCart Reviews** → **Reviews** tab → **+ Add new review** (and the **Questions** tab's add button). When the store's plan does not include the feature, the add modal opens with a *"Paid feature"* banner on top — see [[marketing-reviews-modals]].

## What the merchant can do here

- Add reviews and questions by hand when the plan includes the feature.
- Without it, unlock it from the banner in the add modal (the plan / feature-pack offer), after which the form unlocks in place without a page reload.
- Read, moderate (Publish / Hide / Delete) and answer existing reviews on any plan.

## Settings & fields

| Mapping | Shape | What it controls |
|---|---|---|
| `product_reviews_added_rating` | On / off | Adding a review or a question by hand: the admin's add modals and the Admin GraphQL API's create mutations. |

The feature is off unless the store's plan or a feature pack includes it. Which plans include it is on the CloudCart pricing page.

## Business rules

### What is checked

- **Admin Add new review / add question** — refused when the plan does not include the feature, with the error notice *"To add a product review you need to purchase additional functionality."* (Bulgarian: *"За да добавите отзив за продукт е нужно да закупите допълнителна функционалност."*). Nothing is saved.
- **Admin GraphQL API** — the review and question create mutations are refused with a plan error ([[plan-gates-every-path-checks]]).

### What is not checked

- **Storefront reviews and questions** — a customer's review from the product page, from an order's review link or from a campaign review link ([[apps-product-review-campaign-link]]), and a customer's question, are accepted on any plan and then follow the moderation settings ([[marketing-reviews-arrival-flows]]).
- **Answers** to reviews and questions, and moderating existing ones.

There is no count and no period: a store whose plan includes the feature can add any number of reviews by hand.

## Related

- [[marketing-reviews]] — hub.
- [[apps-product-review]] — parent app.
- [[marketing-reviews-modals]] — the add modal and its unlock banner.
- [[marketing-reviews-arrival-flows]] — the state a storefront submission lands in.
- [[marketing-reviews-submission-rules]] — the validation of storefront submissions.
- [[plan-gates]] — generic plan-gate documentation.
- [[plan-gates-every-path-checks]] — the same check on the Admin GraphQL API.
- [[plan-vs-feature-pack]] — feature packs.
- [[plan-features]] — the catalogue of plan features.

## Open questions

None.
