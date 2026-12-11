---
type: feature
nav_path: "Design → Custom CSS/JS → Editor"
route_name: design.custom-assets
route_path: /admin/design/custom-assets
aliases: ["Custom CSS/JS editor", "Custom code editor", "CodeMirror custom assets", "custom_assets field", "Редактор персонализиран код"]
tags: [design, custom, css, js, advanced]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 1
---
> Part of [[design-custom-assets]]. See the hub for the other aspects (injection point, storage & lifecycle).

# Custom CSS/JS — the editor

## Purpose

This aspect covers the **editor surface** of the [[design-custom-assets]] screen — the single full-width CodeMirror code editor where the merchant pastes raw HTML / CSS / JS, the one `custom_assets` field behind it, and the Save action. It also catalogues the things the editor deliberately does **not** offer (no preview, no rollback, no per-page targeting, no enable/disable toggle), because those gaps drive most support questions about why custom code "doesn't work the way I expected".

## Where to find it

Sidebar → **Design** → **Custom CSS/JS**, route `/admin/design/custom-assets` (the screen's header reads *Add CSS/JS*). The editor is the entire body of the screen — there are no tabs or sub-sections and no save button until the code is changed. See the hub [[design-custom-assets]].

## What the merchant can do here

The screen is a single full-width form with one big CodeMirror editor:

- See a **single textarea** styled as a CodeMirror editor:
  - **Mode:** `htmlmixed` — HTML with embedded `<style>` / `<script>` blocks all highlighted appropriately.
  - **Line numbers** on the left.
  - **Line wrapping** on (long lines wrap visually without horizontal scroll).
  - **Grows with its content** from a 420px minimum height; the page scrolls, not the editor.
- Paste any combination of:
  - `<style>...</style>` blocks for CSS rules.
  - `<script>...</script>` blocks for inline JavaScript.
  - `<script src="..."></script>` blocks for external scripts.
  - `<link rel="stylesheet" href="...">` tags for external stylesheets.
  - `<meta name="...">` tags (rarely useful but allowed).
  - Plain HTML markup of any kind.
- Change the code: a *You have unsaved changes* bar appears with **Save changes** (and a discard option). Saving shows *All settings are saved successfully*. There is no separate **Edit** button; it belonged to the retired screen at `/admin/storefront/custom-assets`. The Bulgarian wording of the bar comes from the admin's translations, not the code.

Where that pasted markup actually lands is covered in [[design-custom-assets-injection]].

### What the merchant cannot do here

- The merchant cannot **target a specific page** with their custom code — whatever is pasted is injected into the `<head>` of EVERY storefront page. To scope code to certain pages, wrap the JS in client-side path checks (e.g., `if (location.pathname.startsWith('/category/')) { ... }`). See [[design-custom-assets-injection]] for why there is no server-side per-page filter.
- The merchant cannot **target the footer / body close** — only the `<head>`. Scripts that need the DOM ready can use standard `DOMContentLoaded` / `load` listeners.
- The merchant cannot **preview before saving** — there is no draft mode, no staging, no "test on a sandbox URL". Save publishes to the LIVE storefront: signed-in visitors see it at once, guests within up to 20 minutes ([[storefront-arch-caching-invalidation]]).
- The merchant cannot **see syntax errors** — the editor has no JS / CSS linter. A typo (e.g., a missing closing brace) only surfaces when the storefront renders, where the broken script silently fails or breaks the whole page.
- The merchant cannot **roll back** — there is no version history. Saving replaces the previous content entirely; the merchant must keep their own backup. See [[design-custom-assets-storage]].
- The merchant cannot **enable / disable** the custom code without deleting it. To turn it off temporarily, clear the editor or wrap everything in HTML comments (`<!-- ... -->`).
- The merchant cannot **A/B test or schedule** — the code is always-on once saved; there's no time-window, audience-segment, or A/B-split UI.

## Settings & fields

### The single editable field

| Field | Editor | Format | Required | Maximum |
|-------|--------|--------|----------|---------|
| `custom_assets` | CodeMirror `htmlmixed` mode (line numbers, wrapping) | Free-form HTML / CSS / JS (any combination) | No (an empty save removes all custom code) | 60,000 characters. |

### Save action

| Action | Trigger | Confirmation | Result |
|--------|---------|--------------|--------|
| **Save changes** | The *You have unsaved changes* bar, shown once the code differs from the saved value | None (leaving with unsaved changes asks first) | Saves in the background; the bar confirms *All settings are saved successfully*. The admin's own browser and signed-in customers get the new code on the next page load; guests get it when their cached copy of the page expires, within up to 20 minutes, since the save does not clear cached pages ([[design-custom-assets-storage]]). |


## Business rules

### The editor

The editor is CodeMirror in `htmlmixed` mode with line numbers and line wrapping, built into the admin. It has no linter, folding or preview.

### Character counter and the 60,000 cap

Above the editor a counter reads *Characters: n / 60,000*. Past 3,000 characters it becomes a warning: *"This code is added to every page of the store. For larger CSS or JavaScript, upload it as a file in Settings > Files and link it here with <link> or <script src>."*, with an **Open Files** button that opens [[settings-files]]. Past 60,000 the warning turns red and reads *"The code is over the limit and cannot be saved. Upload the CSS or JavaScript as a file in Settings > Files and link it here with <link> or <script src>."*; **Save changes** then sends nothing, keeps the unsaved changes and scrolls to the warning. The server refuses a longer value too ([[design-custom-assets-storage]]).

### Linking a file uploaded on Settings → Files

1. Upload the `.css` or `.js` file on [[settings-files]] (both types are accepted, [[settings-files-allowed-types]]).
2. Copy the file's address from its row: `cdncloudcart.com/{site_id}/files/{dir}/{name}` ([[settings-files-storage-backend]]).
3. Paste a tag with the full address, starting `https://`, into the editor: `<link rel="stylesheet" href="https://cdncloudcart.com/…/style.css">` or `<script src="https://cdncloudcart.com/…/app.js" defer></script>`, and save.

Uploading a changed file creates a new address, so the tag is updated to the new one.

### Save stores the raw value without parsing

The save endpoint receives a POST with one field — `custom_assets` — and stores its raw value verbatim, for the active theme. There is no parsing; the only check is the length. Failures (e.g., database connection errors) bubble up as standard errors and the merchant sees a generic toast failure. The reasons there is no sanitisation, and the per-theme storage behaviour, are on [[design-custom-assets-injection]] and [[design-custom-assets-storage]] respectively.

## Related

- [[design-custom-assets]] — hub.
- [[design-custom-assets-injection]] — where the pasted markup is injected on the storefront.
- [[design-custom-assets-storage]] — how the saved content is stored, scoped to theme, and removed.
- [[design-theme-editor]] — the variable-based customiser; use it first for any style exposed as a named variable.

## Open questions

None.
