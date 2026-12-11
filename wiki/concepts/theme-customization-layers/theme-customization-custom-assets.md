---
type: concept
nav_path: "Concept → Theme customization layers → Layer 3 — Custom CSS/JS"
aliases: ["Theme customization Layer 3", "Custom CSS/JS", "Custom assets", "Raw code injection", "Custom head injection", "Storefront code escape hatch"]
tags: [design, theme, customization, css, javascript, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[theme-customization-layers]]. See the hub for the other aspects (themes, editor, cascade, plan gating, overlay).

# Theme customization — Layer 3 (Custom CSS/JS)

## Definition

**Layer 3 — Custom CSS/JS** is the raw-code escape hatch at `/admin/design/custom-assets`. The merchant pastes arbitrary HTML / CSS / JavaScript into a CodeMirror editor (`htmlmixed` mode — HTML, `<style>` blocks, and `<script>` blocks are all syntax-highlighted together). Whatever the merchant pastes is injected verbatim into the `<head>` of EVERY storefront page.

The code is stored as one row keyed by `parameter='custom-css-js'`, `type='custom'`, `template=<active-theme>`. So this layer is also per-theme — switching themes hides the previous theme's Custom CSS/JS and shows the new theme's (empty by default if first-time on that theme).

There is **no validation, no sanitisation, no preview, no rollback, no per-page targeting**. The merchant is fully trusted. A typo can break the entire storefront immediately.

## Scope

Covered:

- What Layer 3 is, where it's edited, and where it's stored.
- The verbatim-injection mechanic in the storefront `<head>`.
- The global-scope rule (no per-page targeting natively).
- Cache behaviour on Save (cached pages keep the old code up to 20 minutes).
- The merchant-fully-trusted contract (no validation, no preview, no rollback).
- The "no reset endpoint" pattern (clear-and-save an empty string).
- What custom code can and cannot change in the theme's layout.

Not covered here:

- The variable system (Layer 2) — see [[theme-customization-editor]].
- Theme base + module slots (Layer 1) — see [[theme-customization-themes]].
- Render order and CSS specificity vs. Layer 2 — see [[theme-customization-cascade]].
- Who can reach the screen + plan gating — see [[theme-customization-plan-gating]].

## Contrasts

- **Layer 3 vs. Layer 2** — Layer 2 edits TOKEN VALUES the theme author declared; Layer 3 is arbitrary code, no token system. Use Layer 2 first; reach for Layer 3 only when the property isn't exposed as a variable.
- **Verbatim injection vs. sanitised input** — the merchant's code is rendered into the `<head>` without escaping or filtering. CloudCart does not validate that the code is well-formed or that it won't break the page.
- **Global scope vs. per-page scope** — Custom CSS/JS appears in the `<head>` of EVERY storefront page. To target a specific page-type, the merchant writes a client-side path guard.
- **Save behaviour** — Layer 2 Save bumps `stylesheet_version` (cache-busts the stylesheet URL). Layer 3 Save renews only the internal cache stamp; pages rendered after it carry the new code, while cached pages keep the old one until they expire.

## Where it applies

- [[design-custom-assets]] — `/admin/design/custom-assets`, the single-textarea screen.
- The CodeMirror editor uses `htmlmixed` mode (HTML / `<style>` / `<script>` highlighted together).
- The single `custom_assets` field is stored as one row per active theme (`parameter='custom-css-js'`).
- The storefront's `<head>` partial reads and injects this on every page render.

The injected code lands in the `<head>` AFTER the platform's CSS stylesheets (`css_global.tpl`, the theme's `header_assets.tpl`, the merchant's `theme.css` from S3, FontAwesome, the `google_fonts_url`, the `cc-analytics` setup script) — that ordering is what determines the specificity cascade in [[theme-customization-cascade]].

## How it works

### Injection on every storefront page render

On every storefront page render:

1. The storefront's `<head>` partial reads the merchant's custom code for the active theme (in-process cached for the duration of one request — so multiple page partials don't re-read the row).
2. The code is rendered verbatim into the `<head>` — no escaping, no sanitisation, AFTER the platform's stylesheets and analytics setup.

The injection is global — Custom CSS/JS appears on EVERY storefront page (homepage, category, product, cart, checkout, account, blog, 404, all of them). To run code only on certain pages, the merchant writes a client-side path guard, e.g.:

```js
if (location.pathname === '/cart') {
  // cart-only code
}
```

### Save behaviour — cached pages keep the old code

Save does not clear the platform's full-page cache. Pages rendered after the save carry the new code, and the admin and signed-in customers always get such pages. Guests get it when their cached copy expires (within 20 minutes), crawlers within 1–2 days; cart, checkout and account pages are never cached. See [[storefront-arch-caching-invalidation]].

### No reset endpoint — clear-and-save the empty string

There is no "reset Custom CSS/JS" button. To remove the custom code, the merchant clears the editor textarea and saves the empty string. The stored row's value becomes empty; the storefront's `<head>` injection renders nothing for it on the next page render.

### Size cap: 60,000 characters

The code may hold at most 60,000 characters; a longer save is refused, from the screen and from the admin GraphQL API alike. Past 3,000 characters the screen recommends uploading the CSS or JavaScript as a file in Settings > Files and linking it, because the code adds bytes to every storefront page ([[design-custom-assets-editor]]).

### Reach over the theme's layout

The code acts on the page the theme has already rendered. CSS can hide, resize and visually re-order elements within the containers the theme outputs; JavaScript can move, add or remove elements in the browser after load. Neither changes the theme's templates, the blocks the theme draws on the product or home page, or the data the page carries.

### Concurrent editing — last-write-wins

Two staff editing the same Custom CSS/JS textarea simultaneously will lose one of their changes when saving. There is no locking and no optimistic-concurrency check.

## Key rules / Examples

### Rule: Merchant fully trusted

No validation, no sanitisation, no preview, no rollback. A typo (unclosed `<script>`, malformed CSS) can break the entire storefront immediately. There is no staging or private copy of the store: code is saved to the live storefront. A script can run for the signed-in store administrator only by checking the `cpadm` flag ([[design-custom-assets-scripting]]); to undo a change, the merchant edits or clears the editor and saves again.

### Example: Adding a box-shadow the theme doesn't expose as a variable

1. The merchant wants a box-shadow on the promo banner. The theme doesn't have a `_promo-bar-shadow_` variable.
2. The merchant goes to Custom CSS/JS → pastes:

   ```html
   <style>.promo-bar { box-shadow: 0 2px 4px rgba(0,0,0,0.2); }</style>
   ```

3. Save. The storefront's `<head>` now includes the `<style>` block on every page.
4. The promo banner now has the shadow alongside the Layer 2-driven background colour.

### Example: Cart-only client-side code

1. The merchant pastes a `<script>` block that wraps its logic in a path guard:

   ```html
   <script>
     if (location.pathname === '/cart') {
       // cart-only behaviour
     }
   </script>
   ```

2. Save. The script lands in the `<head>` on every page, but only runs the inner block on `/cart`.

## Related

- [[theme-customization-layers]] — hub.
- [[design-custom-assets]] — admin surface for Layer 3.
- [[theme-customization-editor]] — Layer 2 is the supported customisation surface; reach for Layer 3 only when Layer 2 doesn't expose the property.
- [[theme-customization-cascade]] — render order vs. Layers 1–2; "Layer 3 wins on equal specificity".
- [[theme-customization-themes]] — Layer 3 storage is also keyed by the active `template` slug.
- [[theme-customization-plan-gating]] — who can reach the screen; no plan-feature gate.

## Open Questions

None.
