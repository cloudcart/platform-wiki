---
type: feature
nav_path: "Apps → Pick and Pack"
route_name: apps.pick_and_pack.overview
route_path: /admin/apps/pick_and_pack, /admin/apps/pick_and_pack/create, /admin/apps/pick_and_pack/edit/:id
aliases: ["Pick and Pack", "Pick & Pack", "Warehouse terminal", "Mobile warehouse app", "Складова система", "no enable disable button", "app has no active toggle"]
tags: [apps, administration, fulfillment, warehouse, terminal]
plan_gates: ["pick_and_pack_terminals"]
created: 2026-05-22
updated: 2026-11-17
source_count: 1
---
# Pick and Pack (in-house warehouse terminal)

## Purpose

**Pick and Pack** adds a **tablet/terminal-based warehouse interface** for in-house picking + packing. Warehouse staff use a touchscreen device to scan products, count package contents, confirm pickups for shipping, manage dispatch timing, and flag missing items. Unlike [[apps-frisbo]] (outsourced 3PL), it is for merchants running their **own** warehouses.

Used by merchants with own warehouses + dedicated picking staff, high-volume stores where order-by-order processing is too slow, and merchants wanting barcode scanning.

> **No on/off control — this app has no "active / inactive" state.** Once it is installed it simply works; there is no Enable / Disable button and no "Activate application" switch on its screen. So *"the app is disabled"* is never the explanation for it not working — check its own settings, credentials, or plan access instead, and use **Uninstall** if the merchant genuinely wants it off.
>
> What *can* be switched off is an individual **terminal** — every terminal configuration has its own Active / inactive toggle.

## Where to find it

Sidebar → Apps → install → **Pick and Pack**. Admin configuration lives in [[apps-pick-and-pack-settings]]; warehouse staff use the dedicated terminal interface (served from a CloudCart URL).

## Aspect pages

- [[apps-pick-and-pack-order-flow]] — how staff work an order on a terminal, missing products, which statuses a terminal shows, and the per-order records it keeps.

## What the merchant can do here

- Create + configure **terminals** (each terminal is a saved configuration — see Business rules).
- Assign warehouse staff (existing admin accounts) to each terminal.
- Set dispatch / packing rules + status transitions per terminal.
- View terminal activity (the action history records the admin who triggered each action).

### What the merchant CANNOT do here

- Use Pick and Pack without devices for staff (tablets, scanners).
- Process orders without staff trained on the terminal UI.
- Rely on pick-by-light, voice-pick, or offline mode — none are shipped (the terminal is a web app needing a live connection; if wifi drops, staff lose the queue until it returns).
- Configure a barcode format or use camera scanning — the terminal accepts whatever string a connected USB / Bluetooth scanner types into the focused field, so EAN / Code 128 / QR all work identically.
- See a per-staff performance dashboard — the data is in the order-meta history but is not a report.

## Settings & fields

A **terminal** is a saved configuration row (not a physical device). All the merchant's choices collapse into a single JSON `settings` blob, so a config is portable (exportable / copyable between terminals). The simple stored columns are: name, `user_access` (allowed admin IDs), `is_active`, and `slug` (auto-generated URL slug). The public terminal URL (`apps.pick_and_pack.index`) uses the **slug**, not the ID — renaming the terminal re-generates the slug.

Each terminal carries:

- **Name** + auto-generated slug. Staff bookmark the slug-URL; one terminal URL can serve many physical tablets.
- **Type** — one of `products` / `pick_pack` / `pack` (see Business rules), controlling the staff UI.
- **Active / inactive** toggle.
- **Allowed users** — CloudCart admin accounts ([[settings-staff]]) who can log in. There is no separate "terminal staff" role.
- **Filter scope** — `geo_zones` (orders whose shipping address falls inside a linked [[settings-geo-zones]]) **OR** `stores` (orders shipped via Glovo or a store-location whose `service_id` / `marketplace_id` matches, when [[apps-stores]] is installed). Multi-warehouse routing is geo-zone-based by default.
- **Order-statuses filter** + an **order-time window** in days (e.g. last 30 days).
- Per-type rules (for `pick_pack` / `pack`): post-pack status transition, packing-with-missing transition, unpacking transition, send-to-courier rules, dispatch-time intervals.
- UI toggles: constant sound on new order (with per-order mute), show price, show order-cancel button, generate printable form (waybill / picking slip PDF), show pick controls.

The terminal records each action on the order (packages counted, packed / unpacked, dispatch and confirmation time, missing products, the linked shipping job, sound mute). The complete list of per-order records is on [[apps-pick-and-pack-order-flow]].

## Business rules

### Terminal types

Three distinct modes answer the multi-terminal question — a warehouse can run separate Pick and Pack stations or a combined one, all without any per-warehouse install:

- `products` — product-oriented layout listing products (not orders); used for cycle counts + stock receiving.
- `pick_pack` — combined pick + pack in one workflow.
- `pack` — pack-only (assumes another terminal already picked).

A store can run as many terminals as it needs (each on its own slug-URL), assigning different staff + geo zones to each, capped by the `pick_and_pack_terminals` plan-feature.

### Order flow on a terminal

Staff scan or pick an order, confirm each item, mark it **Packed** (which triggers the waybill through the configured courier) and then **Dispatched**. A missing product is flagged on the order, and the status filter adds the synthetic `pending` / `paid` statuses. Full workflow, missing-product handling and status scope: [[apps-pick-and-pack-order-flow]].

### Access control + permissions

A separate access middleware checks the logged-in admin is in the terminal's `user_access` list (set on terminal create / update). App install follows the standard app-subscription flow; the terminal interface uses its own dedicated access path, independent of admin panel permissions.

### Supplier restock interaction

Restocking via [[apps-suppliers]] updates the product's stock; the terminal reads current stock from the same table and sees the new quantity on its next refresh. There is no special handshake between the two apps.

## Plan gates

Gated by the `pick_and_pack_terminals` plan-feature (see [[plan-gates]], [[plan-vs-feature-pack]], [[plan-features]]):

| Mapping | Shape | What it controls |
|---|---|---|
| `pick_and_pack_terminals` | Numeric quota | How many terminal configurations the merchant can create. Usage is counted **dynamically** from the actual database rows — so deleting a terminal lowers usage immediately for the upgrade-CTA math. Adding a terminal past the cap surfaces the HTTP 402 paywall modal with an *"Upgrade your quota from here"* link to the [[plan-features]] upsell. |

Behaviour: lower plans get redirected to the per-feature upsell at [[plan-features]] or a plan-upgrade panel. The quota is numeric — it extends via packs ([[plan-vs-feature-pack]]); a pack survives plan changes and stacks with the new plan's base value. App install itself follows the standard app-subscription flow, independently of the plan-feature.

## Related

- [[fulfillment-and-warehouse]] — fulfillment & warehouse hub.
- [[apps]] — App Store.
- [[apps-pick-and-pack-settings]] — admin settings.
- [[apps-pick-and-pack-order-flow]] — terminal order flow and per-order records.
- [[apps-frisbo]] — alternative outsourced 3PL fulfillment.
- [[apps-suppliers]] — restocking that the terminal reads back.
- [[apps-stores]] — store-locations binding for the `stores` filter scope.
- [[settings-geo-zones]] — geo-zone filter scope for terminals.
- [[settings-staff]] — admin accounts that double as terminal logins.
- [[orders]] — order source.
- [[orders-shipping-waybill]] — waybill auto-triggered on Pack confirm.

## Open questions

