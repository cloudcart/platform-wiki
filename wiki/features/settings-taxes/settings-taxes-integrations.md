---
type: feature
nav_path: "Settings → Taxes and fees → Downstream integrations"
route_name: taxes.settings
route_path: /admin/settings/taxes
aliases: ["Tax integrations", "Tax row downstream consumers", "SmartBill tax", "DPD VAT eligibility", "XML feed VAT", "BGN to EUR migration", "Tax API access"]
tags: [settings, taxes, integrations, apps, smartbill, dpd, xml-feed, json-api]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[settings-taxes]]. See the hub for the other aspects (VAT rules, fees, overrides, pricing display, OSS / no-VAT, validation).

# Taxes and fees — downstream integrations

## Purpose

Catalogues every system OUTSIDE the Tax management screen and the cart-totals engine that reads from the Tax row. These integrations are merchant-impacting in subtle ways — with no active VAT rule (or the wrong one), invoicing apps treat lines as net-of-VAT, the DPD Bulgaria fiscal-receipt setting is not offered, and XML feeds export wrong prices. Also covers the one-time BGN→EUR migration and the read-only JSON-API v2 access model.

## Where to find it

The integrations live in their own admin screens (see Related), but they all read silently from the rules configured on Settings → Taxes and fees (`/admin/settings/taxes`). There is no *"integrations"* tab on the Tax form — every consumer reads the same single source-of-truth Tax row.

## What the merchant can do here

This page is reference-only — it does not document a UI screen; the actionable knobs are spread across the linked apps and the Tax form itself. The practical takeaway: if any downstream consumer (SmartBill invoice, DPD COD receipt, XML feed price) shows wrong VAT behaviour, first check whether the active VAT rule on Settings → Taxes and fees has the expected `vat=yes`, `price_with_vat`, and zone scope.

## Settings & fields

This page does NOT own settings — it documents how OTHER consumers read the existing Tax row. The fields each integration reads are called out in the per-consumer sections below and summarised in the *Cross-module dependencies* table. The canonical field catalogue lives on the [[settings-taxes]] hub.

## Business rules

The integrations share three operational invariants:

- **One source of truth.** Every consumer reads the SAME Tax row — there is no per-integration override layer. Fixing the Tax row fixes every downstream consumer at once.
- **Read-time evaluation, no event broadcast.** No integration subscribes to a *"Tax updated"* event; they read fresh on each invoice generation, courier eligibility check, feed run, or order computation. A Tax edit takes effect on the next request that touches the integration.
- **Past orders are frozen.** A per-order snapshot (see *Historical orders frozen by snapshot* below) means edits and deletes NEVER retroactively change historical invoices; only future orders pick up the change.

## What integrations read the Tax row

### SmartBill invoicing integration

The [[apps-smart-bill|SmartBill]] integration reads the active VAT rule's `price_with_vat` flag to mark each invoice line as tax-included or not. It requires an active rule with `vat=yes` — so with **NO active VAT rule**, SmartBill marks every line as net-of-VAT regardless of the storefront's pricing model. A store on inclusive pricing (`price_with_vat=1`) whose VAT rule was accidentally deleted will see invoices that misrepresent the VAT breakdown until the rule is restored.

### DPD Bulgaria — the Add a Fiscal Receipt setting

The DPD Bulgaria (Speedy) settings show **Add a Fiscal Receipt** only when the store's DPD contract allows fiscal receipts with cash on delivery **and** the store has at least one VAT rule (`vat=yes`, any scope — regional or rest-of-world). The waybill form itself does not check VAT: its **Add a Fiscal Receipt** box follows cash on delivery and the **Money transfer** setting ([[apps-dpdbulgaria-speedy-waybill-price]]). DPD Romania's settings show the same switch under the same condition, but its waybill sends no fiscal receipt.

### XML product feed exports

The [[apps-xml-feed-generator]] family reads a VAT rule to adjust VAT in feed prices. A feed run has no customer and no address, so it takes the **rest-of-world** VAT rule (the one with no geo zone); regional rules are never used, and a store with only regional VAT rules gets feed prices with no VAT adjustment. The rule is used only when its *Prices include taxes* switch is on, and no customer's "with VAT" status is applied. The rule is read once per feed-generation run — so a Tax edit DURING generation may not reflect in that run, but the next run uses the new rule.

### Historical orders frozen by snapshot

When an order is created, the platform snapshots the applicable Tax rule values into a separate `orders_taxes` record. Historical invoices read from that snapshot, so deleting or editing a Tax row never changes past orders; new orders use the current configuration. See [[settings-taxes-validation]] for hard-delete behaviour.

## Hidden write path — BGN→EUR migration

During the platform's one-time Bulgarian-leva-to-euro currency migration (a CloudCart-staff-run tool, not merchant-accessible), every `flat`-type Tax row had its amount divided by the official conversion rate and rounded. This write **bypasses the normal Tax save logic** — no normalisation, no automatic cache flush. Implications for migrated stores:

- The Settings cache flush that normally fires on a Tax edit does NOT fire here. CloudCart staff must clear the cache manually post-migration.
- Percent-type taxes were NOT touched (rates are currency-agnostic).
- Per-tax overrides and the `without_vat_reasons` / `without_vat_reasons_non_eu` text fields were NOT touched.

## JSON-API v2 access — read-only, computed-only

There is **NO dedicated tax / fee resource** in the public **JSON-API v2** — the tax and fee records on this screen cannot be read or written through the public API. What IS exposed is the **computed tax breakdown per order** — see [[api-order-tax]] for the order-level tax line read endpoint. Integrations consume the final per-order amounts the engine produced (after VAT precedence, OSS rules, per-category overrides, etc.), not the rule configuration. To inspect or modify the rules themselves, the merchant must use this admin screen; see [[json-api-v2]] for authentication, rate limit, and the side-effects principle.

## Cross-module dependencies — at-a-glance summary

| Consumer | What it reads | Failure mode when Tax is missing |
|---|---|---|
| Cart-totals engine | All matching VAT / fee rules + winning VAT's `price_with_vat` | Order has no VAT line; fees still stack without VAT. |
| [[apps-smart-bill\|SmartBill]] | Active VAT's `price_with_vat` (requires `vat=yes`) | Invoice lines marked net-of-VAT regardless of storefront pricing model. |
| DPD Bulgaria | Whether any VAT rule exists | **Add a Fiscal Receipt** not offered in the app's settings. |
| [[apps-xml-feed-generator]] | The rest-of-world VAT rule | Feed prices get no VAT adjustment. |
| Historical-order snapshot | Tax row values at order-create time | Frozen — past invoices unaffected by later edits / deletes. |
| BGN→EUR migration (staff-only) | Flat-type tax amounts | Bypasses normal save logic — cache flush required manually. |
| [[api-order-tax]] (JSON-API v2) | Per-order computed tax breakdown | Read-only; integrations cannot edit Tax rules. |

## Related

- [[settings-taxes]] — hub.
- [[settings-taxes-vat-rules]] — the `vat=yes` rule SmartBill / DPD / XML feeds all look for.
- [[settings-taxes-validation]] — hard-delete semantics + `orders_taxes` snapshot persistence.
- [[apps-smart-bill]] — invoicing integration consuming `price_with_vat`.
- [[apps-xml-feed-generator]] — feed exports consuming the active VAT.
- [[apps-store-locations]] — separate app; uses geo zones but NOT the Tax row.
- [[api-order-tax]] — JSON-API v2 endpoint for the per-order tax breakdown.
- [[json-api-v2]] — API overview (authentication, rate limit, side-effects principle).
- [[multi-currency]] — concept page; context for the BGN→EUR migration command.

## Open questions

_None._
