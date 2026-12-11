---
type: concept
nav_path: "Concept → JSON-API v2 → HTTP status codes"
aliases: ["JSON-API v2 status codes", "JSON-API v2 errors", "HTTP 401 422 429 503 JSON-API", "JSON-API error envelope", "402 Payment Required", "406 Not Acceptable", "415 Unsupported Media Type"]
tags: [api, json-api, status-codes, errors, integration, concepts]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[json-api-v2]]. See the hub for the other aspects (auth, headers/envelope, pagination, filtering & sorting, endpoints, webhooks, audit log, CORS & soft-delete, atomic operations).

# JSON-API v2 — HTTP status codes

## Definition

JSON-API v2 returns a fixed set of HTTP statuses. Every non-2xx response carries the JSON:API **error envelope** — `{errors: [{status, title, detail?, source?}]}` — under `Content-Type: application/vnd.api+json`. Some statuses surface platform-specific semantics: **402** for failed payments or plan quotas, **429** with `Retry-After: 60` for rate-limit, **503** when the merchant has enabled maintenance mode, and **422** as the catch-all wrapper for app-gated 404s (a framework quirk).

## Scope

- The full status code table — 200, 201, 204, 400, 401, 402, 403, 404, 405, 406, 415, 422, 429, 500, 503 — with the conditions that trigger each.
- The error envelope shape (verbatim) — on [[json-api-status-codes-envelope-quirks]].
- The known framework quirks: app-not-installed 404 wrapped as 422; 403 essentially never emitted (permissive no-op authorizer) — on [[json-api-status-codes-envelope-quirks]].
- The 500 response's `details` field carrying a log record ID for support.

Not covered:

- The exact request validation that triggers 422 — each resource page lists its own validators.
- Rate-limit per-plan numbers and the pack-purchase upgrade flow — see [[platform-rate-limits]].
- Auth-specific 401 vs 404 distinction — see [[json-api-auth]] for the three-step validation chain.

## Contrasts

- **2xx vs error response shape** — 2xx returns `{data: ...}`; everything else returns `{errors: [...]}`. The envelope is mutually exclusive at the top level.
- **402 vs 403** — failed payments and plan-feature overflows return 402 here. The 403 seen for some discount rejections comes from the admin app, not JSON-API v2.
- **404 (resource not found) vs 422 wrapping 404 (app not installed)** — direct resource-not-found returns 404. App-gated resources requested without the app installed return **422 with a 404 inside** (framework quirk). Integrators must check both.
- **400 (malformed) vs 422 (validation failure)** — 400 means the request couldn't be parsed; 422 means it parsed but failed business validation.

## Status code table

| Status | When |
|---|---|
| **200 OK** | Successful GET (single or collection); successful PATCH that returns the updated resource; successful custom-action calls (`POST /discount-codes/generate`, `POST /discount-codes-pro/generate`, `PATCH /orders/{id}/fulfill`) |
| **201 Created** | Successful POST that creates a new resource. Response includes the created resource in the body AND a `Location` header pointing at the new resource's URL |
| **204 No Content** | Successful DELETE — no body returned |
| **400 Bad Request** | Malformed JSON body; malformed query parameters; invalid content-negotiation; unexpected type-mismatch errors caught at the controller layer |
| **401 Unauthorized** | Missing / invalid / inactive `X-CloudCart-ApiKey` header. Body: `{errors:[{status:"401",title:"Unauthenticated"}]}` — see [[json-api-auth]] |
| **402 Payment Required** | (a) Every call while the store is Past due or Expired or its plan expired: detail *"You have failed payments"*, and the admin gets the alert *"API: You have failed payments"*. One past-due add-on is enough; see [[expired-subscription-data-lifecycle]]. (b) A write the store's plan does not allow: a create over a plan quota, or a create / update needing a feature the plan leaves out (a discount kind or a change into another kind, a countdown timer, Code Pro codes, multi-coupon codes, hiding a product, a digital or multi-variant product, a 301 redirect, …). Detail: *"The store's plan does not include the "{feature}" feature, or its limit is reached. Upgrade the plan or buy the feature."* The same checks run in the admin and the admin GraphQL API ([[plan-gates-enforcement-points]]). (c) An app-gated resource (`product-options`, `stores`, `store-quantity`, `units`) when its app is a **paid** app that is installed but no longer paid or trialled (a free app never gets this answer): detail *"{app} is a paid app without an active subscription"* ([[plan-gates-paid-apps]]). Body: `{errors:[{status:"402",title:"Payment Required",detail:"..."}]}`. |
| **403 Forbidden** | Practically never emitted: the default authorizer is a permissive no-op, and plan-feature overflows return 402 here. |
| **404 Not Found** | Resource ID does not exist on the store; OR the `Host` header does not match a known store; OR an app-gated resource is requested while the app isn't installed (some app-not-installed paths return 422 with a 404 inside — framework quirk) |
| **405 Method Not Allowed** | The verb is blocked at the routing layer (e.g., POST on a read-only resource, POST/DELETE on `orders`, PATCH on `images`) — see [[json-api-endpoints]] for the full read-only list |
| **406 Not Acceptable** | The `Accept` header does not match `application/vnd.api+json` — see [[json-api-headers-envelope]] |
| **415 Unsupported Media Type** | The `Content-Type` header is not `application/vnd.api+json` on a body-carrying request (the only exception is `POST /discount-codes/generate`, which also accepts `application/json`) |
| **422 Unprocessable Entity** | Validation failures — required field missing, value out of range, relationship target doesn't exist, etc. The `errors[*].source.pointer` points to the failing field |
| **429 Too Many Requests** | Rate-limit exceeded for the store's domain. Body carries the rate-limit headers + `Retry-After: 60`. See [[platform-rate-limits]] for the per-plan caps. |
| **500 Internal Server Error** | Unhandled exception in the platform (database connection drop, etc.). When the platform's error logger captures the exception, the response body includes a `details` field with a log record ID that CloudCart support can look up |
| **503 Service Unavailable** | The merchant's store is in maintenance mode: every `/api/v2` call, reads and writes alike, order status and fulfilment changes included. It is answered once the key header is present and the store is found, before the key itself is checked. Body: `{errors:[{status:"503",title:"Maintenance mode",detail:"Try again few minutes later"}]}` |

## Error envelope, quirks and diagnostics

Every non-2xx response uses the JSON:API error envelope (`status`, `title`, `detail`, `source.pointer` / `source.parameter`). App-gated resources can answer 422 with a 404 inside, 403 is essentially never emitted, and `Retry-After` is only on 429.

Aspect pages:

- [[json-api-status-codes-envelope-quirks]] — the envelope's fields, the framework quirks, and the symptom → likely-cause table.

## Where it applies

- Every JSON-API v2 response carries one of these statuses.
- The 503 response is triggered by [[settings-general|maintenance mode]] — integrators should poll-and-back-off when they see it.
- A failed-payments 402 comes from a failed renewal of any subscription, not only the plan; it clears on the first call after the payment. Integrators should tell the merchant rather than retry.

## Related

- [[json-api-v2]] — hub.
- [[json-api-status-codes-envelope-quirks]] — error envelope, quirks, diagnostics.
- [[json-api-auth]] — 401 / 404 from the auth validation chain.
- [[json-api-headers-envelope]] — 406 / 415 from content negotiation.
- [[json-api-endpoints]] — 405 from read-only resources.
- [[platform-rate-limits]] — 429 per-plan caps and pack-purchase mechanism.

## Open Questions

The open questions on the app-gating signal and on `Retry-After` for 503 are on [[json-api-status-codes-envelope-quirks]].
