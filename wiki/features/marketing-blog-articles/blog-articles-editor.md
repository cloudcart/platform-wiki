---
type: feature
nav_path: "Marketing → Blog → Articles → Add / Edit"
route_name: blog-articles-edit
route_path: /admin/marketing/blog/articles/edit/:id
aliases: ["Blog article editor", "Add article", "Edit article", "Article editor", "Редактор на статия", "Нова статия", "Редакция на статия"]
tags: [marketing, blog, content, articles, editor]
plan_gates: ["blog_articles"]
created: 2026-06-10
updated: 2026-12-11
source_count: 2
---

> Part of [[marketing-blog-articles]]. See the hub for the other aspects (list, CSV import, rules, storefront visibility, API).

# Blog Articles — Add / Edit editor

## Purpose

The two-column form where the merchant writes a blog article — title, rich-text body, SEO fields, publish date, author, blog category, cover image, tags — shown at `/article/<url_handle>` on the storefront. Add and Edit share the same screen.

## Where to find it

Sidebar → **Marketing** → **Blog** → **Articles** → **+ Add article** (Add) or click any row in the list (Edit).

Routes: `blog-articles-add` (`/admin/marketing/blog/articles/add`), `blog-articles-edit` (`/admin/marketing/blog/articles/edit/:id`).

## What the merchant can do here

A two-column grid.

**Main column:**

- **Article title** card — Title input; typing rewrites the URL handle (see below).
- **Content** card — rich-text editor; pasted or dropped images are mirrored into the store's media library.
- **Advanced settings** card (expandable, default-expanded) — three subfields (SEO title, SEO description, URL handle), `/article/` prefix preview and Google-SERP preview.

**Aside column** — five stacked cards:

- **Postponed publishing** — **Publish on specific date** with a **Publish later** button. The button opens the **Save and publish later** window (a **Publish on specific date** switch plus a date-and-time picker, **Cancel** / **Save**); the chosen moment then shows on the card as **Publish date**. The date is saved with the article on the next Save. What a future date does on the storefront: [[blog-articles-storefront-visibility]].
- **Author** — searchable dropdown of the store's admin users, listed by username. Pre-populated with the article's current author on edit.
- **Blog category** — dropdown + **Create category** link that opens the category window in place; the new category is added to the dropdown.
- **Cover image** (**Article cover image**) — upload; the trash icon removes it (existing articles).
- **Tags** — chips with autocomplete; a new tag typed + Enter is created on save.

**Sticky save footer** — Save + dirty-form detection. A new article returns to [[blog-articles-list]]; an edit stays on the page. Every save sends `active=yes`, so saving an unpublished article publishes it again.

## Settings & fields

### Article fields

| Field | Validation | Notes |
|-------|------------|-------|
| **Title** (`name`) | Required. 3 ≤ length ≤ 191 chars. | *"Name is required"* / *"Name is too long"* / *"Name is too short"*. |
| **URL handle** (`url_handle`) | From the title; editable. | Storefront URL `/article/<url_handle>`. Rules below. |
| **Content** (`content`) | Required. No length cap. | An empty body is refused with *"Field is required"* under the editor. Stored as HTML exactly as entered — see "Body HTML" below. |
| **Author** (`author_id`) | Required. Must be an existing admin user. | *"Author is required"* / *"Author does not exist"*. Picked from the store's admin users — see [[settings-staff]]. |
| **Blog category** (`blog_id`) | Required. Must be an existing blog category. | *"Blog is required"* / *"Blog does not exist"*. Picked from the blog categories list. |
| **Tags** (`tags[]`) | Array of strings. Up to **100 tags per article**, each ≤ **191 characters**. | Auto-creates new tags when not in [[marketing-blog-tags]] yet. |
| **Cover image** (`image`) | Optional. jpg, jpeg, jpe, gif, png, svg or webp. | An image longer than 5,760 px on its longest side is scaled down in the browser before upload. When the store's storage is full, the card shows *"Storage space at 100%, you cannot upload any more files"* with **Upgrade storage space**. Uploaded during the save; shown on the article page, the blog listing card and as a `150x150` thumb in the list. |
| **SEO title** (`seo_title`) | String, max 191. | Storefront article page title. On a new article it follows the title as it is typed until edited by hand; left empty, it is filled with the article title on save (also on API and CSV saves), so a saved article always carries one. |
| **SEO description** (`seo_description`) | String, max 191. | Storefront meta description. On a new article it follows the body text (HTML removed) until edited by hand; left empty, the editor fills it from the start of the body text on save. |
| **Active** (`active`) | `yes` / `no`. | Set to `yes` by every editor save; the Published toggle in the [[blog-articles-list]] flips it. |
| **Publish date** (`publish_date`) | Optional, in the store's date and time format. | Set from the **Postponed publishing** card. A wrong format is refused with *"The publish date format is invalid. Format should be: …"*. Gates storefront visibility — see [[blog-articles-storefront-visibility]]. |

### What the merchant CANNOT do here

- Save an article without a blog category — at least one [[marketing-blog-category]] must exist first. Each article has one author.
- Bulk-edit article bodies — the list's bulk actions are Publish / Unpublish / Delete.

## Business rules

### URL handle follows the title

Typing in the **Title** rewrites the **URL handle** in the form, on a new article and on an existing one; the handle can then be edited by hand. On save the handle is reduced to lowercase Latin letters, digits and dashes (Cyrillic is transliterated) and cut to 180 characters; a handle already used by another article gets a numeric suffix (`-1`, `-2`, …) instead of an error. When a saved article's handle changes, the old handle is kept in a hidden 30-day history ([[seo-301-redirects-auto-tracking]]); a permanent redirect is a rule on [[marketing-seo-301-redirects]].

### Body HTML is stored as entered

The rich-text editor has a source-code view and does not restrict HTML: embedded videos, iframes, `<style>` blocks and scripts are kept. The server does not filter the body either (it only moves pasted base64 images out to files), and the storefront article page prints it unchanged.

### A failed save

Field errors show under their fields. Other server failures show a toast with the server's message, or *"Server error"* / *"Unexpected error. Please, try again later"* when it sends none. The article itself is written first and the cover image and tags after it, so a failure in the cover-image or tag step can leave the article saved.

### Inline images are mirrored in the background

On save, a background task downloads each external `<img src>` in the body into the store's media storage and rewrites the URL; until it finishes the article shows the external URL. It re-runs only when the body changes, and a failed download leaves the external URL in place. See [[background-queue-inventory]].

## Related

- [[marketing-blog-articles]] — hub.
- [[blog-articles-list]] — list, Published toggle, bulk actions.
- [[blog-articles-rules]] — server-side validation and caps.
- [[blog-articles-storefront-visibility]] — what `active` and `publish_date` do on the storefront.
- [[blog-articles-api]] — the same fields over the API.
- [[marketing-blog-category]] — the required parent category.
- [[marketing-blog-tags]] — tag list.
- [[marketing-seo-meta]] — SEO fields on the storefront.
- [[settings-staff]] — the admin users offered as authors.
- [[background-queue-inventory]] — the task that mirrors inline images.

## Open questions

No outstanding questions for the editor surface.
