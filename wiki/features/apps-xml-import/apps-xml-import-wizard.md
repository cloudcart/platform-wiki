---
type: feature
nav_path: "Apps → XML Import → Wizard"
route_name: apps.xml_import.create
route_path: /admin/apps/xml_import (Step 1 + Step 2 + Step 3)
aliases: ["XML Import wizard", "XML Import — create task", "XML Import — 3-step flow", "Field mapping wizard", "XML Import — Step 1", "XML Import — Step 2", "XML Import — Step 3"]
tags: [apps, imports, xml, wizard, mapping]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 2
---

> Part of [[apps-xml-import]]. See the hub for the other aspects (job pipeline, fetch transport, mapping fields, plan gates, side effects).

# XML Import — the 3-step wizard

## Purpose

The XML Import wizard turns a supplier XML feed into a configured task: URL, structure pattern, field-to-tag mapping, per-field update flags and operational toggles — everything the pipeline needs to process the feed unattended.

This page covers what each step asks for, what's optional, and how the mapping persists between re-parses. For the actual tags the wizard can MAP TO see [[apps-xml-import-mapping-fields]]; for what happens after Step 3 is saved see [[apps-xml-import-job-pipeline]].

## Where to find it

Apps → XML Import → **+ Create a job** button. Existing tasks are edited from the Status list — Edit reopens the wizard pre-populated with the saved mapping.

## What the merchant can do here

### Step 1 — URL + import-level toggles

The merchant points the integration at the feed and picks operational defaults:

- **Feed URL** — required, must be a valid HTTP/HTTPS URL. File upload is NOT accepted in this app (use [[apps-csv-import]] for files). See [[apps-xml-import-fetch-transport]] for the fetch rules.
- **Action** — "Import and update" (creates new products and updates matched ones) or "Update" (rows matching no product are skipped). **Compare by** — "Official ID" (default), "SKU" or "Barcode"; see matching below.
- **Publish imported products** — off by default, so new products are created inactive until it is switched on. It applies when a product is created: a re-parse never changes the Published state of a product that already exists.
- **Supplier** (with the Suppliers app), **Assign to** (a main task, or *This is a main XML job*), **Task ID number** and **Choose Fixed Discount type**.
- **Track quantity of imported products** (`track_inventory`) — ON: products are created with stock tracking and the feed quantity is written; a missing quantity is written as 0, and a text quantity keeps only its digits (`5+` → 5, `in stock` → 0), so a word is turned into a number with a *Check value* rule in Step 3. OFF: tracking off and no quantity written (an empty quantity, unlimited — [[inventory-variant-model]]).
- **Continue selling** (`continue_selling`) — copied to every imported product. See [[inventory-oversell]].
- **Disable missing products** (`disable_missings`) — off by default; see the rule below.

### Step 2 — XML tag mapping

The merchant identifies which XML tag is the "product" (the repeating element that wraps each row) and maps tags to CloudCart fields:

- The platform reads a preview window of XML rows to surface the structure (the `lines` field — validated `min:20`, `max:1500` — controls how many rows the wizard scans to discover structure). This is NOT a cap on the import itself; the full import processes every record.
- Variant structural pattern is chosen here — multilevel / singlelevel / template — and stored on the task. See [[apps-xml-import-mapping-fields]] for what each pattern means.
- **Import all products in one category** / **Import all products to manufacturer** — a fixed category or manufacturer for every product; the mapped Category / Manufacturer row is then ignored.
- Each row has an **Update for existing** checkbox: ticked rows overwrite existing products on every re-parse; unticked rows are written only when the product is created.

### Step 3 — Operations and Rules

Step 3 holds only per-field value rules (Check value, multiply, divide, add, subtract, split, yes/no — [[apps-xml-import-step3]]); **Save job** commits the task. The import sets no tax: imported prices are stored as given and read under the store's VAT rule like any price entered in the admin ([[settings-taxes-pricing-display]]). The mapping is then reused on every re-parse cycle — see [[apps-xml-import-job-pipeline]].

## Settings & fields

The wizard writes to a single task record. Key fields:

| Field | Source | What it does |
|-------|--------|--------------|
| `url` | Step 1 | The XML feed URL. |
| `import_type` | Step 1 | new / update / both. |
| `track_inventory` | Step 1 | Whether `quantity` is written. |
| `continue_selling` | Step 1 | Copied to every imported product. |
| `disable_missings` | Step 1 | Opt-in deactivation of products no longer in feed. |
| `category_id` / `vendor_id` | Step 2 | Fixed category / manufacturer; the mapped row is then ignored. |
| `lines` | Step 2 | Preview-window size (20–1500) for structure detection. |
| Structure pattern | Step 2 | `multilevel` / `singlelevel` / `template` variant pattern. |
| Field mapping | Step 2 | Per-field tag bindings + Update checkbox flags. |
| Operations | Step 3 | Per-field value rules. |

## Business rules

### Editing the task clears the feed hash + records

Editing the task URL, parameters, name or any Step 1/2/3 field resets `xml_hash` to NULL and clears `last_cron_update` — guaranteeing the next queue tick re-parses the feed even if the content hasn't changed. **Pending parsed records are also deleted** so stale data from a previous mapping doesn't get inserted under the new mapping. This is also how the merchant can force a re-run without waiting for the 12h tick — save Step 3 again, or toggle Active off/on.

### Per-field Update checkbox is the update strategy

Only the fields the merchant ticks as "updatable" in Step 2 are overwritten on subsequent re-parses. With Compare by "Official ID", a product matches by the task's "Task ID number" plus the feed's product ID stored on it, never by SKU: a changed feed ID creates a new product, and tasks sharing a Task ID number share matches. With "SKU" or "Barcode", any variant in the store with that code matches. A store importing another CloudCart store's generator feed keeps a stable key by mapping its `<id>`, the plain product id ([[apps-xml-feed-generator]]).

### Fixed category and manufacturer

If the fixed category or manufacturer chosen in Step 2 is later deleted, the task stops until another is chosen ([[apps-xml-import-job-pipeline]]).

### Disable missing products

After a run that read a changed feed, active products carrying the task's Task ID number whose feed ID is no longer in the feed are made inactive; manual products and other Task ID numbers are never touched. Details: [[apps-xml-import-side-effects]].

### The feed product ID

The feed's ID is stored as text of up to 255 characters, any characters, with no prefix setting. A product whose ID tag is unmapped or empty is keyed by a fingerprint of its whole record, so any change in its data creates a new product. Two records with the same ID in one feed write to the same product.

## Related

- [[apps-xml-import]] — hub.
- [[apps-xml-import-step2]] — screen-level documentation for Step 2.
- [[apps-xml-import-step3]] — screen-level documentation for Step 3.
- [[apps-xml-import-mapping-fields]] — what fields and structures the wizard can map.
- [[apps-xml-import-job-pipeline]] — what happens after Step 3 is saved.
- [[apps-xml-import-fetch-transport]] — fetch rules for the configured URL.
- [[apps-csv-import]] — alternative for non-URL sources.
- [[inventory-variant-model]] — how `track_inventory` interacts with the per-Variant `quantity`.
- [[inventory-oversell]] — what `continue_selling` does on each imported product.

## Open questions

_None._
