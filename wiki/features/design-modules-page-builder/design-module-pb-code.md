---
type: feature
nav_path: "Design → Static pages → Dynamic page → Page-builder modules → Code"
route_name: admin.pages.builder
route_path: /admin/marketing/pages/builder/{page_id?}
aliases: ["Add Code Snippets", "Добави код", "Code module", "Raw HTML block", "JS embed block", "Модул HTML", "Модул код"]
tags: [design, modules, page-builder, code, embed, marketing]
plan_gates: [storefront_builder]
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

# Code block (`code`)

> Part of [[design-modules-page-builder]]. See the category page for the other page-builder modules.

## Purpose

The **Code** block embeds an arbitrary HTML / JavaScript snippet on a Dynamic page. Use it for third-party modules (chat boxes, marketing pixels, custom forms, embedded videos), A/B test code, custom promo banners not available in the standard module catalogue, or any one-off content that doesn't map to a managed module.

This module is also documented at the utility level in [[design-modules-utility-page-builder]] — this aspect is the page-builder-specific deep dive.

## Where to find it

Open a Dynamic page in [[marketing-landing-pages]] → in a column click **+ Add new widget** (*+ Добави нов модул*) → pick **Add Code Snippets** (*Добави код*) from the block picker.

## What the merchant can do here

- Paste arbitrary HTML / JS into the `code` textarea (rows: 6 by default; the textarea is resizable).
- Toggle the master enable switch.

## What the merchant cannot do here

- The merchant cannot validate the snippet from the form — the textarea is plain text.
- The merchant cannot use the block to inject snippets globally (every page) — use [[design-custom-assets]] for that.
- The merchant cannot use it for analytics tags / pixel codes that need to be in `<head>` — those need a global injection point ([[design-custom-assets]]).

## Settings & fields

| Field | Type | Validation | Default | Notes |
|-------|------|------------|---------|-------|
| `enabled` | toggle | `bool` | `true` | Master on/off. |
| `code` | textarea (rows: 6) | char:1-3,000,000 | `''` | Raw HTML / JS body. Accepts up to 3 million characters. |

### Saving the block

The block's settings open in a modal with **Откажи** (*Cancel*) and **Запази** (*Submit*). **Запази** puts the change on the canvas, which is auto-saved as a draft until **Публикувай** — see [[landing-pages-builder-rules]].

## Business rules

### One text token: `{add-to-cart:<product ID>}`

Before render, the snippet goes through the same token replacement as the Text module. It knows one token: `{add-to-cart:<product ID>}`, replaced by that product's **Add to cart** button (*Out of stock* when its quantity is 0, a quick-view button when the product needs a choice first). There are no order, customer or store tokens. Any other text in braces, such as the braces of a JSON-LD block, is left exactly as typed.

### Written into the page as typed

On the published page, and on the builder's **Прегледай** (*Preview*) link, the snippet is written into the page's own HTML exactly as typed, inside the block's column: no frame, no escaping, no sanitisation. Its scripts run on the page itself and can read and change the whole page, and markup in it (for example a `<script type="application/ld+json">` block) is part of the page's HTML. A broken snippet can therefore break the page around it.

Only the builder's editing canvas shows the block inside a frame (`<iframe srcdoc>`), so a script that works on the page may look different, or do nothing, on the canvas. See also [[design-module-code]].

### Global vs. per-page injection

The Code block is per-page. To inject HTML / JS into EVERY page of the store (e.g., a chat module that should show site-wide), use [[design-custom-assets]] — the global injection point, one field placed in the `<head>` of every page (no body placement).

### Analytics tags need a different surface

Google Analytics, Facebook Pixel, GTM container, and similar tracking tags need to load on every page, typically inside `<head>`. The Code block cannot place content in `<head>` — for those, use [[design-custom-assets]].

## Related

- [[design-modules-page-builder]] — hub.
- [[design-modules-utility-page-builder]] — broader catalogue of utility / page-builder modules.
- [[design-custom-assets]] — global HTML / JS / CSS injection (alternative to per-page Code blocks).
- [[marketing-landing-pages]] — Dynamic pages — the surface this module appears in.

## Open questions

None.
