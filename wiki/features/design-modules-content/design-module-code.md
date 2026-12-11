---
type: feature
nav_path: "Design → Modules → Content → Code"
route_name: admin.storefront.widget
route_path: /admin/storefront/widgets
aliases: ["Code module", "Raw HTML module", "HTML/JS module", "Custom code module", "extra.code", "code", "Модул код", "HTML блок", "JavaScript блок"]
tags: [design, modules, content, code, html, javascript, page-builder]
plan_gates: ["storefront_builder"]
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

# Code module (`extra.code`)

> Part of [[design-modules-content]]. See the category page for the other content modules.

## Purpose

The **Code** module is a raw HTML / JS block — the escape hatch for embedding third-party modules, analytics fragments, affiliate snippets, iframes, and any code the platform's other modules don't directly support. It is exposed primarily inside the Dynamic page builder (see [[marketing-landing-pages]]) — not as a standalone module INSTANCE on the storefront Modules screen. The merchant drops it onto a page in the builder, pastes the code, and the storefront writes it into the page as typed.

Because the module renders the code AS IS — no sanitisation, no escaping — it is also the most dangerous module. A broken `<script>` block can hang the page; an unclosed tag can cascade into the layout.

## Where to find it

The Code module is available in the Dynamic page builder — see [[marketing-landing-pages]]. Open a Dynamic page in the builder, drag the **Code** block from the module palette, and paste the code into the textarea.

The Page Builder URL is gated by the `storefront_builder` plan feature — lower plans see a plan-upgrade prompt at the per-page builder URL. See [[plan-gates]].

The module is also available as a backing INSTANCE for any theme that registers a `code` slot (rare — most themes don't), surfaced under the **Others** tab on the Modules screen.

## What the merchant can do here

- Paste raw HTML / JS into a large textarea.
- Toggle the block on / off (enable / disable).
- Save (regenerates the page-builder render) / Reset / Cancel.

What the merchant CANNOT do here:

- Have CloudCart sanitise the code — it is rendered exactly as pasted.
- Use this module to drop in store-wide analytics tags. For that, use [[design-custom-assets]] — that code goes into the `<head>` of every page.

## Settings & fields

| Field | Type | Restriction | Default | What it controls |
|-------|------|-------------|---------|------------------|
| `enabled` | toggle | `bool` | on | Master on / off. When off, the block renders empty. |
| `code` | textarea | `char:1,3000000` | empty | The raw HTML / JS content. Up to ~3 MB of code. |

### Save / Reset / Cancel

| Button | Action | Confirmation | Success message |
|--------|--------|--------------|------------------|
| **Save widget** | Persists the code; regenerates page-builder render | None | *"Widget successfully edited"* |
| **Reset widget** | Clears the code field back to empty | *"Are you sure you want to reset this widget?"* | *"Widget successfully reset"* |
| **Cancel** | Closes the panel without saving | None | — |

## Business rules

### NO server-side sanitisation

The module stores the merchant's input verbatim and renders it verbatim. There is no HTML sanitiser, no JavaScript checker, no tag stripping. Everything the merchant pastes ends up in the page. This means:

- A typo in a `<script>` block can crash the page.
- An unclosed `<div>` can cascade into the rest of the layout.

This is intentional — the module's whole purpose is to be the escape hatch.

### Written into the page, framed only on the builder canvas

On the storefront, a Dynamic page included, the code is written into the page's own HTML where the block sits: no frame, so its scripts run on the page and can read and change all of it, and its markup and styles are part of the page. Only the page builder's editing canvas shows the block inside a frame (`<iframe srcdoc>`); the builder's preview link shows it as the storefront does ([[design-module-pb-code]]).

### Variable replacement on read

The Code module replaces one token, `{add-to-cart:<product ID>}`, with that product's **Add to cart** button (the page builder's Text block does the same); any other text in braces stays as typed.

### Use [[design-custom-assets]] for store-wide tracking

Google Analytics, Facebook Pixel, and similar tracking tags belong in their apps or in the single head snippet of [[design-custom-assets]], NOT in a Code module on a single page: a tag in a Code block runs only on the page that holds the block.

### 3 MB code cap

The `code` field is bounded at 3 000 000 characters — effectively unlimited for any reasonable embed.

### Cache invalidation on save / reset

Both **Save** and **Reset** regenerate the per-site cache key + the page-builder pre-rendered HTML for the affected page.

## Theme-specific notes

- **Primarily a page-builder block** — surfaced through the Dynamic page builder, not the Modules screen. A few themes register a `code` instance for a specific theme slot (e.g., a "below header" raw HTML block), but most do not.
- **`code` page-builder block** is written into the page as typed on every theme; only the builder's editing canvas frames it.
- **For raw HTML in a standalone module surface** outside the page builder, use:
  - [[design-custom-assets]] — for `<head>` code that should apply to every page (there is no body placement).

## Related

- [[design-modules-content]] — hub.
- [[design-modules]] — parent module catalogue.
- [[marketing-landing-pages]] — Dynamic page builder; this is where the Code block primarily lives.
- [[design-custom-assets]] — the store-wide custom `<head>` snippet (one field, head only).
- [[plan-gates]] — `storefront_builder` plan feature gates the Page Builder.

## Open questions

- None.
