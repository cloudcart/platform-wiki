---
type: concept
nav_path: "Concept → SEO handling → Structured data and image alt text"
aliases: ["Structured data", "JSON-LD", "Schema.org", "Product schema", "Rich results", "GTIN", "MPN", "Organization schema", "Breadcrumb schema", "Image alt text", "Alt текст", "Структурирани данни"]
tags: [seo, structured-data, json-ld, schema-org, alt-text, concepts]
plan_gates: []
created: 2026-11-09
updated: 2026-12-11
source_count: 1
---

> Part of [[seo-handling]]. See the hub for related aspects (canonical / noindex, meta tags, crawlers and AI assistants).

# SEO — structured data and image alt text

## Definition

Structured data is the machine-readable description of a page (schema.org) that search engines and AI assistants read alongside the visible text. This page lists what a CloudCart storefront outputs on a standard (Smarty) theme, what Nitrogen's own product markup carries, and where image alt text comes from.

## Scope

Covered: the product JSON-LD block, the microdata on other pages, what is not output, and image alt text. Not covered: how Google or others use the data for rich results, which is their own rule.

## Contrasts

- **JSON-LD vs microdata.** The product page carries a JSON-LD block; breadcrumbs, the contacts page, category and vendor pages use microdata attributes in the HTML. Both are schema.org.
- **Open Graph vs schema.org.** The `og:` / `product:` meta tags serve social previews ([[marketing-seo-sharing]]); they are not structured data for search.

## Where it applies

### Product page — JSON-LD `Product`

Every Smarty theme outputs one `Product` JSON-LD block on the product page; there is no setting to turn it off. Its fields:

| Field | Filled from |
|---|---|
| `name` | product name |
| `description` | the product's meta description, else its description, else its name |
| `url`, `releaseDate` | product address; date the product was added |
| `sku` | SKU of the default variant, written as stored on the variant (not trimmed or changed); left out when empty |
| `category` | the name of the product's **main** category only (not its path, not its additional categories); left out when the product has no main category. It is not the Google product taxonomy set on the category |
| `brand` | the vendor: name, address, image |
| `image` | the main product image |
| `offers` | one offer for the product: its lowest variant price (with discount when one applies, the same "from" price the page shows), currency, `InStock` / `OutOfStock`, address; a second offer in EUR when a BGN store shows dual prices. Worked out when the page is built, so a page served from the full-page cache carries the price of that moment |
| `weight` | heaviest variant, in kg, for shippable products |
| `aggregateRating`, `review` | only with the Product Review app active and at least one approved review. Both count **approved reviews only**: reviews waiting for approval, hidden reviews and replies are left out of the average, the count and the list. `review` lists up to the **10 newest** of them, each with its author's name as shown on the page (the linked customer account's current name, else the name saved with the review), its rating (of 5), title, text and date; reviews without an author name are left out. The review app's display settings (showing only the overall rating, hiding the rating when there are no reviews) do not change the block |

Until 19.11.2026 `review` held a single made-up review carrying the average rating and the name of the store's first admin as its author.

Not output: `gtin` (any length), `mpn`, `priceValidUntil`, per-variant offers. The product barcode reaches the page only as the `product:retailer_item_id` meta tag, and only when the SKU is empty. So a "missing GTIN" warning in Search Console is expected, and the merchant cannot add GTIN to the block from the admin. The price is omitted when prices are hidden from the visitor.

### Other pages — microdata

- **Breadcrumbs** — `BreadcrumbList`, on theme pages that show a breadcrumb.
- **Blog article page** — `Blog` with one `BlogPosting` (headline, SEO title and description, dates, image, text, author, tags, comments), on every theme. **Blog page** — `Blog` with a `BlogPosting` per listed article.
- **Contacts page** — `Store`, with address, e-mail and phone only when the contacts module shows them ([[design-module-contact-information]]).
- **Category page** — `Offer` items; **vendor page** — `Brand`.

### Not output

- **Organization** and **WebSite** (with a site-search box): the platform contains them but they are switched off in the shared layout, so no store emits them; logo and social links do not appear as Organization data.
- **FAQPage / QAPage**: product questions and answers ([[apps-product-review-qa]]) are shown on the page but not marked up.
- **Shipping details and return policy** are not part of the product block.

### Markup the merchant adds

A `<script type="application/ld+json">` pasted into a page-builder **Code** block lands inside that block's frame, not in the page's own HTML ([[design-module-pb-code]]). Markup pasted into the store-wide head code of [[design-custom-assets]] is part of every page.

### Nitrogen storefronts

A Nitrogen storefront writes its own markup. Nitrogen's product helper (version 2.4) writes a `Product` block with the name, description, address, pictures, brand, the selected or first available variant's SKU (trimmed) and its barcode as `gtin` when it has 8, 12, 13 or 14 digits, the rating (`aggregateRating`) only when the page shows it, and one offer (price, currency, `InStock` / `OutOfStock` / `BackOrder`, and `priceValidUntil` when a discount with an end date applies). A product sold on request or with no price gets no offer, and a product with neither offer nor rating gets no block. It writes no `category` and no individual reviews ([[nitrogen-vs-themes]]).

### Image alt text

| Image | Where alt text is set | When empty |
|---|---|---|
| Product images | Product → the image's edit dialog, field **Image alt text** (stored as the image's name) | Pre-filled with the product name on upload; the storefront falls back to the product name |
| Category and vendor images | No field | The theme writes the category or vendor name (as in `flair`; other themes (verify)) |
| Banners and carousel slides | The banner's or slide's caption | Empty alt |
| Page Builder images | Same rules as the banner / carousel blocks they use | — |

[[apps-image-health]] can write AI-generated alt text into the same product-image name field. The Bulgarian label of the **Image alt text** field lives in the admin's translation database, not the code.

## Related

- [[seo-handling]] — hub.
- [[seo-ai-visibility]] — crawlers, AI assistants, verification, feeds.
- [[seo-meta-tags]] — titles and meta descriptions.
- [[apps-product-review-qa]] — product questions and answers.
- [[apps-image-health]] — image checks and AI alt text.

## Open Questions

- None.
