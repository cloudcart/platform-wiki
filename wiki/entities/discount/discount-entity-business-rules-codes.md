---
type: entity
nav_path: "Entity → Discount → Business rules → Codes"
aliases: ["Discount code rules", "Container code pool", "Stand-alone XOR Container code", "Barcode as discount code", "Case-insensitive discount code"]
tags: [marketing, discounts, entity, validation, codes]
created: 2026-11-17
updated: 2026-12-11
source_count: 6
---

# Discount — Business rules: codes

> Part of [[discount-entity-business-rules]] (itself part of [[discount]]).

## Identity

The business rules that govern discount codes on a Discount row: Container codes and how Containers apply them, the cart's two code slots, Code PRO per-code terms, barcode-as-code mode, and how a typed code is looked up. Validation, plan-gating, restrictions and the other rules are on [[discount-entity-business-rules]].

## Aliases

- "Container codes" — the store-wide pool of bulk-generated codes.
- "Stand-alone code" — a Promo or Code PRO code held in the cart's single code slot.

## Key Attributes

### Container codes — one store-wide pool

A Container discount (`percent` with `is_container = 1`) takes its value from [[discount-code|Container codes]]. The codes are one store-wide pool attached to no Container, each string unique in the pool, and an order does not use a code up: it stays reusable until turned off or deleted.

### Container code application

All active Containers for the customer's region try the codes in the cart's `discount_container_code` array; the highest total wins. A code applies only if it fits what remains of that Container's value. Codes that do not fit stay in the array, unapplied. See [[discount-stacking-cart-code-slots]].

### Cart code mutual exclusion (stand-alone XOR Container)

The cart entity has two columns: `discount_code` (single string) and `discount_container_code` (array). Setting one **clears** the other — there is no third state. Stand-alone codes (Promo / Code PRO) live in `discount_code`; bulk-generated Container codes accumulate in `discount_container_code`. See [[discount-entity-stacking-evaluation]] for the full stacking implications.

### Code PRO — per-code conditions

Each PRO code is its own row with its OWN `type`, `type_value`, target, conditions, customer-group restriction, region, max-uses, and date window. One campaign can have many codes with different terms (VIP customers at 25% off, newsletter subscribers at 10% off, etc.).

### Barcode-as-code mode

When `code_prefix = 1` AND `code_format` is `ean13` / `ean8`, the code is treated as a barcode. Storefront barcode-scanner integrations match the scanned value against either the full code (`barcode_prefix = 0`) or as a prefix (`barcode_prefix = 1`). Both modes validate against EAN checksum rules. Used by physical-retail merchants.

### Code lookup is case-insensitive

The cart's code-validation flow does a case-insensitive match on the code plus an explicit case-insensitive equality check afterwards — the second check guards against edge-case false positives, so `SUMMER20`, `summer20`, and `Summer20` all resolve to the same discount.

## Where it appears

- [[marketing-discounts-codes]] — Container codes.
- [[marketing-discounts-code-pro]] — Code PRO codes.
- [[cart]] — carries the two code slots.

## Related

- [[discount-entity-business-rules]] — business-rules hub.
- [[discount]] — entity hub.
- [[discount-code]] — Container and Code PRO code rows.
- [[discount-stacking-cart-code-slots]] — Container application; the highest total wins.
- [[discount-entity-stacking-evaluation]] — full stacking implications of the code slots.

## Open Questions

None. The Container codes list has no export; the codes are read through the JSON-API v2 ([[discounts-codes-list-view]]).
