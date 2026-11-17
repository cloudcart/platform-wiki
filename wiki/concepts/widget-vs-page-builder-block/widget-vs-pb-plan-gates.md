---
type: concept
nav_path: "Concept → Module vs Page Builder block → System pages + restrictions → Plan gates"
aliases: ["storefront_builder plan gate", "video_slider_widget plan gate", "lookbook_widget plan gate", "Plan gates Page Builder", "Page Builder plan downgrade", "Video Slider hidden", "Page Builder site_id allowlist"]
tags: [design, modules, page-builder, plan-gates, concepts]
plan_gates: ["storefront_builder", "video_slider_widget", "lookbook_widget"]
created: 2026-11-17
updated: 2026-11-17
source_count: 4
---

> Part of [[widget-vs-page-builder-block]], an aspect of [[widget-vs-pb-system-pages-and-restrictions]]. The plan features that gate the Page Builder as a whole and the Video Slider and Lookbook modules, and what a plan downgrade leaves on the storefront.

# Page Builder plan gates

## Definition

`storefront_builder` gates Page Builder usage end-to-end; `video_slider_widget` gates the Video Slider module, and the Lookbook module has a plan gate of its own. Every other module is available on all plans.

## Scope


## Contrasts

- **Admin block vs storefront render** — without `storefront_builder` the Page Builder will not open, but existing Dynamic pages keep rendering; without `video_slider_widget` the Video Slider module is also hidden from the storefront.

## `storefront_builder` — gates Page Builder usage

The `storefront_builder` plan feature gates **Page Builder usage end-to-end**:

- The **Dynamic page** card in **Design → Static pages → Add page** shows on every plan, but without the feature the builder refuses to open.
- For Dynamic pages created BEFORE the plan downgrade, the Page Builder can no longer be opened for them, but the storefront keeps rendering them — no plan check runs when a Dynamic page is served, including one assigned to the homepage.

## `video_slider_widget` — gates one module

A single module instance — the **Video Slider** (`extra.videoSlider` type) — is gated by the `video_slider_widget` plan feature:

- Opening the Video Slider edit panel without the plan feature triggers a plan-upgrade prompt.
- The Video Slider module is **HIDDEN from the storefront** when the plan doesn't include the feature.

The **Lookbook** module is gated the same way by its own plan feature (its edit panel is refused without it, on the Modules screen and in the Page Builder). No other module is currently plan-gated. The merchant's plan affects only the Video Slider and Lookbook modules + Page Builder usage; every other module instance the active theme declares is available on all plans (subject to app-conditional loading — see [[widget-vs-pb-module-mechanics]]).

## Where it applies

- [[marketing-landing-pages]] — **Design → Static pages → Add page**, the Dynamic page card.
- [[design-modules]] — Video Slider and Lookbook edit panels.
- [[plan-features]] — the plan-feature paywall.

## Related

- [[widget-vs-page-builder-block]] — hub.
- [[widget-vs-pb-system-pages-and-restrictions]] — system pages and `PageRestriction`.
- [[widget-vs-pb-module-mechanics]] — app-conditional module loading.
- [[plan-gates]] — gate definitions.

## Open Questions

