---
type: feature
nav_path: "Design → Static pages → Add / Edit"
route_name: admin.pages.edit
route_path: /admin/design/pages/edit/{page_id}
aliases: ["Edit page", "Add page", "Page editor", "Page form", "URL handler", "SEO title", "SEO description", "Featured image", "Private page", "Редакция на страница"]
tags: [marketing, content, pages, editor, validation, seo]
plan_gates: ["static_pages"]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[marketing-landing-pages]]. See the hub for the other aspects (list view, page types, system slots, FAQ editor, builder rules, plan gates).

# Landing Pages — Add / Edit form

## Purpose

The **Add / Edit** form is the per-page content editor, one screen for adding and editing. Its fields vary per **type** ([[landing-pages-types]]). This page covers fields, validation, the URL handle, the Open Graph image, the canonical override and the membership app's **Private** toggle. FAQ rows: [[landing-pages-faq-editor]]; the builder: [[landing-pages-builder-rules]].

## Where to find it

From the list ([[landing-pages-list-view]], Sidebar → **Design** → **Static pages**) — click any row's name to open Edit, or click **Add page** → pick a type → Add form. Direct routes:

| Action | Route name | Path |
|--------|------------|------|
| Add | `admin.pages.add` | `/admin/design/pages/add/{type}` |
| Edit | `admin.pages.edit` | `/admin/design/pages/edit/{page_id}` |

For builder-type pages, the editor is a separate route — `/admin/marketing/pages/builder/{page_id?}` — see [[landing-pages-builder-rules]].

## What the merchant can do here

- **Page title** card, field **Title** — the page's name. Themes show it to shoppers as the page heading and the breadcrumb, and it is the fallback for the SEO title and the share title.
- Content, by type: **Content** (rich-text editor, Regular), **Questions and answers** (FAQ — see [[landing-pages-faq-editor]]), **Content (raw HTML)** (code editor, External). A Dynamic page opening here is sent to the builder ([[landing-pages-builder-rules]]).
- **Advanced settings** (collapsed; not on External pages): **SEO page title**, **SEO meta description** and **URL** (after `/page/`) with a **Google view** preview, and **Canonical URL**.
- **Status** card: **Active** — the same flag as the list's **Published** switch ([[landing-pages-list-view]]); an inactive page's address returns not found. **Private (Membership)** appears only when the [[apps-membership]] app is installed.
- **Open Graph image** card (not on External pages) — the image used when the page is shared on social media.
- **System page assignment** card, **Assign to system page** — shows the system slot the page holds. Slots are assigned from the list's **System page** column ([[landing-pages-system-slots]]).

On a new page, typing the **Title** fills the **URL** with the slug of the title. On an existing page, changing the Title leaves the URL as it is; the URL changes only when edited in **Advanced settings**.

In the rich-text editor the toolbar's **link** button opens the editor's link dialog (address, text to display, title, and whether it opens in a new window), in the admin's language; select linked text and press it again to change the link. On an External page a link is written as an HTML `<a href="…">` tag in the code.

## Settings & fields

### Validation

| Field | Check | Message under the field |
|-------|-------|-------------------------|
| **Title** | Required, at most 191 characters, not used by another page | *"Field is required"* / *"Field may not be greater than {max} characters"* / *"This name is already in use"* |
| Content (Regular, External) | Required, at most 10 000 000 characters | *"Field is required"* / *"Field may not be greater than {max} characters"* |
| **Question** / **Answer** (FAQ) | Each required, each at most 10 000 000 characters | *"Field is required"* |

Pages a theme seeded follow the same rules: they open in the editor of their type, and their placeholder text is replaced here ([[design-themes-switch-effects]]).

### Name and URL

The name check ignores case: "About Us" and "about us" count as the same name. The URL is a slug of lowercase letters and dashes ("About Us" → `about-us`). A page lives at `/page/<url>`, or `/private-page/<url>` when Private is on; the Canonical URL is a full path without the `/page/` prefix.

### Private toggle (membership app only)

When the [[apps-membership]] app is installed, an extra **Private (Membership)** switch appears under **Active**. Private pages are only accessible to customers who have purchased the products defined in the page's membership rules. Toggling Private = yes on a store without the app installed only changes the URL prefix — the route is unreachable to customers without the membership app active.

## Business rules

### Saving the form

Any change opens the save bar at the bottom with **Save changes** and **Discard changes**; a successful save shows *"All settings are saved successfully"*, and saving a new page opens its edit form. Images embedded in the content keep working if the store's file-storage address changes, since stored content does not depend on it.

### Cache invalidation on every save

Every page save flushes the `private-shop:redirect_page` cache (always) and the `error404` cache (when `system_page` is dirty). See [[landing-pages-system-slots]] for the system-slot cache cascade.

### Defensive fallback for unknown page types at edit time

A page with an unknown stored type opens as a Regular page — see [[landing-pages-types]].

### Permission

The Landing Pages screen is part of the Marketing pillar. Visibility is gated by the `marketing` permission family (verify the exact key in [[settings-staff]]). Staff roles can be scoped down to "Pages only" within Marketing.

## Related

- [[marketing-landing-pages]] — hub.
- [[landing-pages-types]] — the four page types and what each renders in this form.
- [[landing-pages-list-view]] — the list screen that opens this form.
- [[landing-pages-faq-editor]] — the FAQ questions-and-answers editor.
- [[landing-pages-builder-rules]] — builder-specific save / history / module rules.
- [[landing-pages-system-slots]] — `home` / `thank_you` / `error.404` assignment (sets cache flushes).
- [[apps-membership]] — Private-page gate (only renders when this app is installed).
- [[marketing-seo-meta]] — site-wide SEO meta editor (the page's `seo_title` + `seo_description` flow into this surface).
- [[settings-staff]] — Marketing pillar permission family.

## Open questions

- 📡 **SEO field caps.** Character limits of SEO page title and SEO meta description in this form. (verify)
