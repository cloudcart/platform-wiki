---
type: feature
nav_path: "Customers → Customer details → Identity card"
route_name: customers-details
route_path: /admin/customers/details/:id
aliases: ["Customer metafields card", "Customer tags picker", "Save tags", "Tag saves only add", "removeCustomerTags", "addCustomerTags"]
tags: [customers, profile, detail, tags, metafields]
plan_gates: ["customers"]
created: 2026-11-17
updated: 2026-11-17
source_count: 6
---

> Part of [[customers-details]], an aspect of [[customer-details-identity-card]]. The Metafields card and the Tags picker in the customer detail page's left column, and why saving tags only adds them.

# Customer details — Metafields card and tags picker

## Purpose

The two inline-editing cards at the bottom of the left column: the customer's metafields, with their own save bar, and the tags picker that feeds list filters and segments.

## Where to find it

[[customers]] → click any row → opens `/admin/customers/details/:id`. Both cards are in the **left column**, below the Note card.

## What the merchant can do here

### Metafields card

A card titled **Metafields**, below the note card, holding the store's customer [[metafields-definitions|metafields]].

- Pinned definitions show first, in pin order. **Show all ({count})** opens the rest and **Show pinned only** closes them. With no pinned definition it reads *"No metafield is pinned."*
- With no definitions at all it reads *"No metafield definitions yet. They are added in Settings → Metaobjects."*
- If the values cannot be read it says *"The metafields could not be loaded."* with a **Try again** button.
- Each field uses the input for its type; see [[metafields-value-inputs]].
- A save bar appears as soon as a value differs from the saved one. It saves the metafields alone, separately from the rest of the customer. **Discard** puts the saved values back. A refused value shows its error on the field.

### Customer tags picker

A dedicated card below the Metafields card.

- Tag-shape icon + label *"Tags"* (header row) + helper text *"Use tags to define customer groups and segments. Create marketing campaigns to specific groups"*.
- **Multi-tag search-select** — typeahead against `GET /admin/api/core/customers/tags`. Each chip is a current tag.
- **Create on the fly**: typing a non-existing tag shows an *"Add '{name}' as a tag for this customer"* footer link in the dropdown. Case-insensitive dedup — an already-existing tag triggers an *"exists"* message instead.
- **Save tags** button — disabled until the list differs from the one loaded. Saving adds the chips to the customer. Toast: *"Tags saved successfully"*. See "Tag saves only ADD tags" below.

The picker feeds the [[customers]] list filter and the segments built on [[marketing-segments]] — applying a tag here changes campaign eligibility immediately.

## Settings & fields

| Field | Editable from | Note |
|-------|---------------|------|
| Metafields | Metafields card (inline) | Own save bar. |
| Tags | Tags card (inline) | Save adds new chips. |

## Business rules

### Tag saves only ADD tags

The save endpoint adds the posted tags to the customer and keeps every tag the customer already has — it does NOT replace the set. Removing a chip in the picker and saving leaves that tag on the customer, and saving an empty picker is rejected. Through the Admin GraphQL API ([[settings-pat-tokens]]), `addCustomerTags` adds tags the same way and `removeCustomerTags` removes tags by their IDs. Saving here does not copy the tags to the matching Subscriber record; segments in [[marketing-segments]] that use the **Customer tag** condition read the customer's own tags.

## Related

- [[customers-details]] — hub.
- [[customer-details-identity-card]] — the rest of the left column (Insights, Identity, Note).
- [[metafields-definitions]] — the definitions behind the Metafields card.
- [[metafields-value-inputs]] — the input for each metafield type.
- [[customers]] — the list filter the tags feed.
- [[marketing-segments]] — segments built from the tags applied here.
- [[settings-pat-tokens]] — tokens for the Admin GraphQL API.

## Open questions

None.
