---
type: feature
nav_path: "Design → Modules → Content → Text"
route_name: admin.storefront.widget
route_path: /admin/storefront/widgets
aliases: ["Text module", "extra.text", "Static text block", "Rich text module", "homeText1", "homeText2", "homeText3", "footerText", "headerText", "headerLeft", "headerRight", "cartText", "checkoutText", "checkoutPrice", "checkoutSideText", "productText", "homeWelcome", "homeVideoText", "homeTopBanner", "buttonToTop", "Текстов модул", "Текстов блок"]
tags: [design, modules, content, text, tinymce, richtext]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

# Text module (`extra.text`)

> Part of [[design-modules-content]]. See the category page for the other content modules.

## Purpose

The **Text** module is a static rich-text block — a TinyMCE editor whose output renders into a theme-defined slot. It is the merchant's go-to tool for short marketing copy: welcome paragraphs, free-shipping promises, footer disclaimers, payment-method explanations on checkout, "About us" blurbs, hero subtitles, and inline product-detail messaging.

Like every content module, the SAME module TYPE backs many INSTANCES — `homeText1`, `homeText2`, `footerText`, `cartText`, etc. — each pinned to its own theme slot, each saved independently.

## Where to find it

Sidebar → **Design** → **Modules** → **Others** tab (*Други*) — in the **Text fields** group when the theme assigns it, otherwise outside any group.

Each text instance has its own card. Common instances on default themes:

| Instance | Theme slot | Display name |
|----------|------------|--------------|
| `homeText1` / `homeText2` / `homeText3` | Three independent homepage text blocks | **Homepage text 1 / 2 / 3** |
| `homeWelcome` / `welcomeText` | Welcome / hero text on the homepage | **Welcome text** |
| `homeTopBanner` | Text at the top of the homepage | **Text at the top of the homepage** |
| `homeTopTextAfterCategoryShowcase` | Text after the homepage category showcase | **Text after the category window** |
| `homeVideoText` | Text overlaid on the homepage video section | **Homepage text and video** |
| `homeText` | Catch-all homepage text | **Homepage text** |
| `headerText` | Header text (e.g., "Free shipping over X") | **Header Text** / *Хедър текст* |
| `headerLeft` / `headerRight` | Text before / after the logo | **Text before / after the logo** |
| `footerText` / `footerContent` / `footerContacts` | Footer copy blocks | **Footer text / Text in footer / Footer contacts** |
| `checkoutText` | Checkout page: the order summary column, below the totals ([[checkout-step-sidebar]]); in most themes also the cart page (`/cart`), under the cart summary | **Checkout text** / *Завършване на поръчка - текст* (some themes: *Текст при изпращането на поръчка*) |
| `checkoutSideText` | Checkout page: right under `checkoutText`; on some themes (Amber, Happydreams, Handie, Jeans, Properties, Zooland) also the cart page | **Text in the sidebar of the cart** / *Текст в страничната колона в количката* |
| `cartText` / `checkoutPrice` | The cart page (`/cart`), on the few themes that draw them (`cartText`: Construction, Virtuoso; `checkoutPrice`: Gameofdrones) | **Text Cart** / *Количка - текст*; **Text for price and delivery when sending an order** |
| `checkoutSignInGuestText` / `checkoutSignInLoginText` / `checkoutSignInRegisterText` | Cards declared by some older themes; no storefront page draws them | **Shopping cart text when Guest / Login / Register** |
| `productText` | The same text on every product page ([[design-modules-content-text]]) | Named by the theme, e.g. **Product details page text** |
| `buttonToTop` | "Up" / back-to-top button (enable toggle only, no body editor) | **Up button** |

The exact list is theme-specific.

## What the merchant can do here

- Toggle the text block on / off.
- Enter a title (optional heading shown above the body).
- Enter rich-text body content in the TinyMCE editor — headings, lists, links, inline images, basic inline HTML.
- Save / Reset / Cancel.

What the merchant CANNOT do here:

- Change which theme slot the text renders in — the instance name decides the slot, not the merchant.
- Use the text module for very long content (about-us pages, policy text). Use a Static page in [[marketing-landing-pages]] instead.

## Settings & fields

| Field | Type | Restriction | Default | What it controls |
|-------|------|-------------|---------|------------------|
| `enabled` | toggle | `bool` | on | Master on / off. When off, the slot renders empty. |
| `title` | text | `char:0,250` | "Example title" | Optional heading shown above the body. Most themes render this as an `<h3>` or `<h4>`. |
| `text` | rich text (TinyMCE) | `char:1,30000` | "Example text" | The body content. Supports headings, lists, links, inline images, tables, basic HTML. |

### What HTML is kept

The platform does not filter the body on save: it is stored and printed as the editor submits it. The editor's **code** button opens the raw HTML.

### Save / Reset / Cancel

**Save widget** / **Reset widget** / **Cancel** — see [[design-modules-cross-save-reset]]. Reset restores the theme defaults ("Example title" / "Example text").

## Business rules

### Each INSTANCE is an independent slot

`homeText1`, `homeText2`, `homeText3` are three SEPARATE instances. Editing one does NOT change the others — the instance name decides which slot fills. The merchant cannot move text from one instance to another; they edit one OR the other.

### Body cap of 30 000 characters

The `text` field takes 1–30 000 characters, HTML included — enough for marketing copy, not for long-form policy text. For long content, use Static pages in [[marketing-landing-pages]] and link to them from a text block.

### Title is independent of body

The `title` field is a separate text input (max 250 chars). Leave it blank and most themes render the body without any heading.

### Body supports inline images via file manager

The TinyMCE "image" button opens the file manager — the merchant picks or uploads an image and it is inserted at the proper storage URL. Useful for "as seen on TV" badges, payment-method icons, and small inline graphics.

### Raw HTML and code

For a block of third-party code, the page builder's [[design-module-code]] block is the dedicated place.

### `buttonToTop` instance hides the editor

`buttonToTop` is an `extra.text` instance, but its edit panel hides the title / text fields and shows only the enable toggle. See [[design-modules-navigation]] for that surface.

### No placeholders

The body is printed as saved: text in braces, such as `{store_name}`, stays as typed. The `{add-to-cart:<product ID>}` token, which becomes that product's **Add to cart** button, works only in the page builder's Text and Code blocks ([[design-module-code]]).

### Cache invalidation on save / reset

Both **Save** and **Reset** regenerate the per-site cache key; pages rendered afterwards show the new text, while guests may get a cached page for up to 20 minutes ([[storefront-arch-caching-invalidation]]).

### Languages

One body per instance. With the Multilang app each language is a sister store with its own module texts, edited in that sister's admin ([[multi-language-sister-site-model]]).

### Theme decides the instance catalogue

The INSTANCE list varies by theme — a handful on older themes, 15+ on newer ones.

## Related

- [[design-modules-content]] — hub.
- [[design-modules]] — parent module catalogue.
- [[design-themes]] — theme picker; theme decides which text instances exist.
- [[design-module-banner]] — for image-driven marketing blocks with links; use the `script` slot for raw HTML / JS.
- [[design-module-code]] — page-builder raw HTML / JS block (no sanitisation).
- [[design-modules-navigation]] — for the `buttonToTop` (back-to-top) instance.
- [[marketing-landing-pages]] — long-form content lives in Static pages, not text modules.

## Open questions

- None.
