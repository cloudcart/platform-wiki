---
type: concept
nav_path: "Concept → Admin GraphQL API → Request limit, refusals and background jobs"
aliases: ["Admin GraphQL rate limit", "300 requests a minute", "TOO_MANY_REQUESTS", "ACCESS_DENIED", "permission_denied", "NOT_FOUND", "The record does not exist.", "bulkOperationStatus", "bulkOperationCancel", "Admin GraphQL error codes", "Лимит на заявките към GraphQL"]
tags: [api, graphql, admin, rate-limit, bulk, errors, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 6
---

> Part of [[admin-graphql-api]]. The Admin GraphQL API's request limit, every refusal code and message it answers with, and how bulk changes run as background jobs.

# Admin GraphQL API — request limit, refusals and background jobs

## Definition

Calls to the Admin GraphQL API share one per-store request limit; a query over the cost or depth cap is refused before it runs; a refused call answers with a code and a next step; a bulk change answers at once and runs as a background job whose status can be read and cancelled.

## Scope

### Request limit

Admin GraphQL allows **300 requests a minute per store address**, shared by every caller on it (app, CLI, agents, scripts). The limit does not depend on the plan, and no feature pack raises it. Responses carry `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset`. Over the limit, the answer is HTTP 429 with the code `TOO_MANY_REQUESTS`, and `Retry-After` gives the seconds to wait.

For large changes, one background job costs far fewer requests than a loop over single records.

### Query cost and depth

A query is measured before it runs. Each field costs 1 plus what it selects; a paged list costs 1 plus its items' cost times the `first` it asks for (an omitted `first` counts as the list's default page size). A query over **1,000** is refused, and so is one nested deeper than **10** levels. Metafield and metaobject fields have their own cost rules ([[metafields-admin-api]]).

For some months until 2 November 2026 a fault counted the limit per second instead of per minute, so it almost never tripped. Since then it holds per minute again, and a script that ran faster than 300 requests a minute may now get 429.

### Refusals

Errors carry a code in `extensions.code`.

| Situation | Answer |
|---|---|
| Missing or bad sign-in | `UNAUTHENTICATED`, HTTP 401: *"Missing or invalid Authorization header"*, *"Invalid or expired token"*, *"Token not valid for this store"*, *"Token has been revoked"*, *"This account is scheduled for deletion"* |
| Permission missing | `ACCESS_DENIED`, reason `permission_denied`: `` `<operation>` needs the "<section name>" permission. `` Next step: *"Ask the store owner to grant it under Settings → Staff, or use the owner's token."* |
| Owner only | `ACCESS_DENIED`, reason `permission_denied`: `` `<operation>` needs the store owner. `` Next step: *"Use the store owner's account or token."* |
| Token may not change anything | `ACCESS_DENIED`, reason `permission_denied`: `` `<operation>` writes data, which this token's scopes do not allow. `` Next step: *"Use a token with write access to this resource, or a full-access token."* |
| Token lacks the scope | `ACCESS_DENIED`, reason `permission_denied`: `` `<operation>` needs the `<scope>` scope, which this token does not have. `` Next step: *"Use a token that includes the scope, or a full-access token."* |
| Token is not Full Access (token management) | `ACCESS_DENIED`, reason `permission_denied`: `` `<operation>` needs the `full-access` scope, which this token does not have. `` Next step: *"Use a full-access token."* |
| The id names no record | `NOT_FOUND`, reason `not_found`: *"The record does not exist."* Next step: *"Check the id; the record may have been deleted. Retrying will not help."* Until 3 November 2026 this answered *"Unexpected error, this is likely a server-side bug"*. |
| Too many requests | `TOO_MANY_REQUESTS`, HTTP 429, with `Retry-After` |
| Query too costly | *"Max query complexity should be 1000 but got {cost}."* — nothing runs |
| Query nested too deep | *"Max query depth should be 10 but got {depth}."* — nothing runs |
| Store Past due or Expired | `PAYMENT_REQUIRED`, HTTP 402: *"GraphQL API: You have failed payments"*, on every call ([[expired-subscription-data-lifecycle]]) |
| Store in maintenance | `SERVICE_UNAVAILABLE`, HTTP 503: *"Maintenance mode. Try again in a few minutes."* |

The refusal names what is missing and returns no data.

An admin who gets `ACCESS_DENIED` can ask the owner to tick that section under [[settings-staff]]; it applies from the next request.

### Background jobs

Bulk changes run in the background. A bulk mutation answers at once with a `jobId` and a `queuedCount`, and the work goes on in the queue. These cover products (`productsBulkCreate` and the other `productsBulk*` operations), orders, customers, discounts, segments, subscribers, categories, variants and inventory.

- **`bulkOperationStatus(jobId)`** reports `status` (`PENDING`, `RUNNING`, `COMPLETED`, `FAILED`, `CANCELLED`), `totalCount`, `processedCount`, `affectedCount`, `skippedIds` and, on failure, `error`.
- **`bulkOperationCancel(jobId)`** stops the job at its next chunk; what is done stays done. On a finished job it only returns the status.

`COMPLETED` can still include skipped records: `skippedIds` lists the ones the job left unchanged. On `ordersBulkChangeStatus`, these are the orders the status rules refused ([[orders-status-change-admin-graphql]]).

Starting a job needs the operation's own permission.

## Contrasts

- **A refusal vs a skipped record** — a refused call returns no data; a background job can finish `COMPLETED` and still list in `skippedIds` the records it left unchanged.
- **One background job vs a loop over single records** — the job costs far fewer requests against the shared limit.

## Where it applies

- [[orders-status-change-admin-graphql]] — orders the status rules refuse in a bulk status change.
- [[expired-subscription-data-lifecycle]] — the Past due / Expired refusal.
- [[settings-staff]] — where the owner grants a missing permission.

## Related

- [[admin-graphql-api]] — the API overview and sign-in types.
- [[admin-graphql-api-permissions-scopes]] — which permission or scope each operation needs.
- [[plan-gates]] — plan limits.

## Open Questions

None.
