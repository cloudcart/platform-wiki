---
type: concept
nav_path: "Concept → Multi-language → Multilang app"
aliases: ["Multilang app overview", "Master sister sites", "Sister site", "Master site", "Sister-site provisioning", "Cross-site SSO", "Multilang prerequisite apps", "Multilang uninstall"]
tags: [i18n, multi-language, apps, multilang, sister-site, concepts]
plan_gates: [multilang_product_translate, multilang_product_copy]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[multi-language]]. See the hub for the other aspects (three layers, customer/order locale, translation engine, sister-site model, sync/fallback, SEO + switcher).

# Multi-language — Multilang app + master/sister sites

## Definition

The **Multilang app** ([[apps-multilang]]) is the layer-3 system that makes multi-language storefronts work in CloudCart. Critically, its "sister site" model is **not** a virtual overlay on a single CloudCart store — each sister is provisioned as a **fully-independent CloudCart site** with its own database, catalog, customers, orders, theme, and subscription. The Multilang app sets up a one-way data sync that pushes catalog content (translated) from master to sister.

This has direct cost / billing implications: multi-language storefronts cost **more** than a single store at the CloudCart-billing level — the sister site needs its own plan, its own paid apps, its own SSL cert (via [[apps-lets-encrypt]]), its own domain config. The master and each sister have independent plan-feature quotas — the master's `multilang_product_translate` quota is what's billed for content translation; the merchant picks the sister's plan in the setup wizard and pays it with the order there.

## Scope

Covered:

- The "sister = fully-independent CloudCart site" rule and what it means for billing.
- Master/sister role: master = canonical content; sisters = receivers of synced (translated) content.
- The site relationship map (master ↔ sister correspondence per entity).
- The apps offered for a new sister.
- Cross-site admin SSO via one-time login codes.
- Uninstall behaviour on master vs sister.

Not covered here:

- The translation engine (Google Cloud Translation API v3) + plan quotas — see [[multi-language-translation-engine]].
- One-way sync semantics, re-translation overwrite rule, and missing-translation 404 behaviour — see [[multi-language-sync-fallback]].
- Per-sister independence on pricing / payment / shipping / currency — see [[multi-language-sister-site-model]].
- Hreflang + language switcher mechanics — see [[multi-language-seo-and-switcher]].
- Plan-gate details — see [[plan-gates]].

## Contrasts

- **Multilang vs a separate store** — Multilang is "one source catalog, many languages": each sister holds its own copy of the products, filled from the master by copy / translation. A different business is a separate store of its own; one account may own several stores ([[site-entity-tenancy-resolution]]). [[apps-stores]] is unrelated: it is the Local Pickup app for physical pickup locations.
- **Cloudio AI vs Multilang translation** — Cloudio uses OpenAI (via the merchant's `cloudio_ai` token balance). Multilang uses Google Cloud Translation API v3 (via its own plan feature `multilang_product_translate`). The merchant's Cloudio tokens do **not** subsidise Multilang. See [[multi-language-translation-engine]] and [[apps-cloudio-overview]].
- **Single store vs master+sister setup** — adding a single language to a CloudCart store doubles (or more) the billing footprint: each sister is a separate CloudCart site with its own plan subscription, its own paid apps, and its own SSL.

## Where it applies

### Sister-site provisioning

When the merchant installs Multilang and adds a language, the app provisions a new CloudCart site at `<slug>.cloudcart.net`, from the letters, digits and hyphens the merchant enters in the wizard; a custom domain such as `en.merchant.com` or `merchant.co.uk` is connected afterwards on the sister's own [[settings-domains]] (a store is found by its host name, so a language site cannot live under a sub-path such as `merchant.com/en`), a new database / catalog is created (empty until content sync runs), the plan and the apps ticked in the wizard are ordered (see below), and the site relationship map is initialised with the sister registered as a child of the master. The setup wizard ([[apps-multilang-create-step]]) walks the merchant through the sister's address slug, language and currency; the theme is inherited from the master.

### The site relationship map

The Multilang app maintains a **site relationship map** — for each entity (product, category, article), a row records the master → sister correspondence. It's used to generate the storefront's language switcher (master / sister URLs for the same product), emit SEO `<link rel="alternate" hreflang="LANG" href="URL">` tags (see [[multi-language-seo-and-switcher]]), and power the cross-site admin login. The map is persistent — once a master/sister pair is established for an entity, it stays linked even if the sister is later edited locally.

### Cross-site admin SSO

The Multilang app provides one-click navigation between the master admin and each sister admin via a one-time login code: from the master admin, the merchant clicks "Switch to EN site" (or similar control on [[apps-multilang-stores]]); the master mints a one-time login code and redirects to the sister admin URL; the sister admin validates the code and drops the merchant straight in without a re-login prompt. This is the merchant's main mechanism for editing per-sister overrides (pricing, shipping providers, theme) without having to remember separate sister-admin passwords.

### Apps and plan of a new sister

The sister does not copy the master's apps or plan. In the setup wizard the merchant picks the sister's own plan and may tick any of five offered apps: GDPR, [[apps-lets-encrypt]], Stores Sync, Domain Redirect and Bumper Offer; the paid ones go into the order with the plan. Every other app (Google Analytics, Tag Manager, Search Console, couriers) is installed on the sister's own admin and set up there, with its own IDs. Details: [[apps-multilang-create-step]].

### Uninstall behaviour

**On the master**: cascades the uninstall to every sister site. Each sister site's app instance is removed; the sister sites themselves **remain as independent stores**, but the master ↔ sister linkage is broken and content sync stops. The sister keeps its already-translated content and continues to operate at its own URL.

**On a sister**: the sister detaches from the master (the master removes its reference to that sister); the sister continues to operate as a standalone CloudCart store with whatever translated content it had. Re-installing doesn't automatically rebuild the relationship — the merchant re-establishes it via the setup wizard, which may need manual slug reconciliation.

Neither path deletes the sister site itself — they only break the sync linkage. Deleting a sister is a separate operation handled by the CloudCart account / billing flow.

## Related

- [[multi-language]] — hub.
- [[apps-multilang]] — Multilang app main page.
- [[apps-multilang-settings]] — configuration.
- [[apps-multilang-stores]] — sister-site setup + cross-site SSO controls + `show_language` toggle (see [[multi-language-seo-and-switcher]]).
- [[apps-multilang-products]] — per-product translation status, manual translate / copy actions.
- [[apps-multilang-create-step]] — setup wizard.
- [[apps-multilang-progress]] — sync queue progress tracker.
- [[apps-lets-encrypt]] — SSL for the sister's domain; offered in the wizard.
- [[site-entity-tenancy-resolution]] — one account owning several stores.
- [[multi-language-translation-engine]] — Google translation API + plan quotas.
- [[multi-language-sister-site-model]] — per-sister independence on pricing / payment / shipping / currency.
- [[multi-language-sync-fallback]] — one-way sync mechanics + re-translation overwrite + missing-translation 404.
- [[multi-language-seo-and-switcher]] — hreflang + storefront language switcher.

## Open Questions

- (verify) precise behaviour when the master and a sister are on different plan tiers (e.g., master downgrades to a tier with lower `multilang_product_translate` quota — does the sister's translation pipeline halt immediately or at next quota-period rollover?).
