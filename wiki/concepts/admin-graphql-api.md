---
type: concept
nav_path: "Concept → Admin GraphQL API"
aliases: ["Admin GraphQL API", "Admin GraphQL", "GraphQL Admin API", "admin gql", "/api/gql", "ACCESS_DENIED", "permission_denied", "needs the store owner", "300 requests a minute", "bulkOperationStatus", "bulkOperationCancel", "NOT_FOUND", "The record does not exist.", "needs the `full-access` scope", "customerRegions", "addressPlacesAutocomplete", "createGeoZone", "Админ GraphQL", "GraphQL API за администрация", "Права на модератор през API", "Лимит на заявките към GraphQL"]
tags: [api, graphql, admin, permissions, rate-limit, bulk, concepts]
plan_gates: []
created: 2026-11-03
updated: 2026-12-11
source_count: 6
---

# Admin GraphQL API

## Definition

The Admin GraphQL API is the programmatic way to do what the admin panel does: products, orders, customers, discounts, design, settings, apps. It answers at `<store-host>/api/gql`; the address decides the store. Its clients are the CloudCart Admin mobile app ([[mobile-admin-app]]), the CloudCart CLI, AI agents ([[ai-agent]]) and the merchant's own scripts.

Every query and mutation states what it needs. A staff member gets the same rights through the API as in the admin panel.

## Scope

### Sign-in

A request carries its sign-in as `Authorization: Bearer <token>`.

| | **Personal access token** | **Browser or app sign-in** |
|---|---|---|
| **Acts as** | The store owner, since a token is always the owner's. | The admin who signed in, with that admin's role permissions. |
| **Who gets one** | The owner creates it on [[settings-pat-tokens]]. | Any admin of the store, through the CLI's browser sign-in ([[ai-agent-access]]) or the mobile app ([[mobile-admin-app-sign-in]]). |

### Permissions, token scopes, limits and refusals

Staff permissions apply on Admin GraphQL as in the admin panel, and a personal access token acts as the owner, held to its access level. Calls share **300 requests a minute per store address**; bulk changes run as background jobs.

Aspect pages:

- [[admin-graphql-api-permissions-scopes]] — which staff permission or token scope each kind of work needs, and who may manage tokens.
- [[admin-graphql-api-limits-refusals-jobs]] — the request limit, every refusal code and message, and background-job status and cancel.

### Lists and paging

A list answers in pages. The page size is `first` and the next page starts `after` the last item's cursor; `pageInfo` gives `hasNextPage`, `endCursor`, `total`, `count`, `currentPage` and `lastPage`. The `products` list and most top-level lists default to 25 items and take at most 100; a request for more is refused with *"Maximum number of 100 requested items exceeded, got 101. Fetch smaller chunks."* A product's own tags, files and linked products take up to 50, and its tabs and labels up to 20. The `products` list filters by name, SKU, barcode, category, vendor, tag, stock, price range, flags, and by `date_modified` or `date_added` ranges. A bigger page also costs more against the query-cost cap ([[admin-graphql-api-limits-refusals-jobs]]).

### Product images

Images are changed per product: `uploadProductImage` (from an address or file data), `updateProductImage` (name, order, crop), `reorderProductImages` (the first becomes the main image), `setPrimaryImage` and `deleteProductImages` (the next image becomes the main one). There is no bulk image operation.

### Customers

With the **Customers** permission (scope `customers`) unless noted:

- **The list and its filters**, including `customerRegions` (the regions customers live in, with counts) and the region-code filter `stateIso2`. Address filters match any of a customer's addresses. See [[customers-filters]].
- **A customer's sections**: `customerSections` (wallet balance, how many products and reviews, custom field values), `customerProducts`, `customerProductReviews` (needs the Product Review app), and with the **Orders** permission `customerPayments` and `customerWalletTransactions`.
- **Wallet credits**: approve, reject and delete, with the **Orders** permission. See [[virtual-wallet-api]].
- **Export and import** with the same code step as the admin: [[customers-export-plan-permissions]], [[customers-import-api-alternative]].
- **Address lookup**: `addressPlacesAvailable`, `addressPlacesAutocomplete` (from 3 typed characters) and `addressPlaceDetails` look an address up on Google with the store's own Google Maps key, which stays on the server, and return its country, region, city, street, number, postcode and position. They need the **Customers** or **Orders** permission, and work only while the store's key ([[settings-cart]]) answers Google; otherwise the list is empty. Suggestions come in the admin's language.

The CloudCart Admin app's customer screens use these: [[mobile-admin-app-customers]].

### Geo zones

`createGeoZone` and `updateGeoZone` take the same rule fields as the Add / Edit Geo zone form ([[settings-geo-zones]]) and are checked the same way: a rule's operation and values are required, the country name is filled from the country code when left out, and post codes are saved. An update is checked as the whole zone it leaves, so emptying its rules is refused. Until 4 November 2026 a zone with rules could not be created through the API at all, and an update was not checked.

## Contrasts

- **Admin GraphQL vs JSON-API v2** — [[json-api-v2]] signs in with a store API key ([[settings-api-keys]]), handles one resource per request, and has a budget set by the plan. Admin GraphQL signs in as a person or as the owner, and alone offers bulk jobs and many admin operations.
- **Admin GraphQL vs the Storefront API** — the Storefront API serves shoppers on a headless storefront ([[headless-storefront]]). Admin GraphQL serves the people who run the store.
- **Staff permission vs sign-in type** — a moderator has the same rights in the admin panel and through a browser sign-in. A token never acts as a moderator: it is always the owner's.

## Where it applies

- [[settings-pat-tokens]] — the owner's tokens for this API.
- [[merchant-roles]] — owner and moderator.
- [[merchant-roles-api-access]] — API access beside the staff model.
- [[ai-agent-access]] — how an AI agent signs in.
- [[metafields-admin-api]] — metafields and metaobjects through this API.
- [[orders-status-change-admin-graphql]] — status changes and fulfilment through this API.
- [[discounts-admin-graphql]] — discounts through this API: amounts in whole units, partial updates, Fixed and variant sale prices.
- [[customers-import-api-alternative]] — customers export and import.
- [[settings-brand]] — store logos.
- [[customers-filters]] — customer filters and regions through this API.
- [[virtual-wallet-api]] — wallet credits through this API.
- [[products-tags-consumers-api]] — adding and removing product tags in bulk (`productsBulkSetTags`, `productsBulkRemoveTags`).
- [[settings-geo-zones]] — geo zones, also through this API.
- [[csv-exports]] — the code step and permission rows the export operations share with the admin.

## Related

- [[json-api-v2]] — the store's REST API.
- [[settings-staff]] — where permissions are granted.
- [[mobile-admin-app]] — the mobile app, one of this API's clients.
- [[mobile-admin-app-customers]] — the app's customer screens.
- [[plan-gates]] — plan limits.
- [[admin-graphql-api-permissions-scopes]] — permissions and token scopes.
- [[admin-graphql-api-limits-refusals-jobs]] — request limit, refusals and background jobs.

## Open Questions

None.
