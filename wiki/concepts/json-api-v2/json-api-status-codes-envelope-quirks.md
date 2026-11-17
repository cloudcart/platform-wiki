---
type: concept
nav_path: "Concept → JSON-API v2 → HTTP status codes → Error envelope, quirks and diagnostics"
aliases: ["JSON-API error envelope", "JSON-API v2 error format", "422 with a 404 inside", "App-gated 422", "JSON-API 500 log record ID", "Retry-After JSON-API", "JSON-API v2 troubleshooting"]
tags: [api, json-api, status-codes, errors, integration, concepts]
created: 2026-11-17
updated: 2026-11-17
source_count: 4
---

> Part of [[json-api-v2]], an aspect of [[json-api-status-codes]]. The JSON:API error envelope every non-2xx response carries, the framework quirks integrators trip on, and the symptom → likely-cause table.

# JSON-API v2 — error envelope, quirks and diagnostics

## Definition

Every non-2xx JSON-API v2 response carries the same error envelope. A few statuses behave unexpectedly (app gating, 403, 500, `Retry-After`), and a handful of symptoms map to one likely cause each.

## Scope

Covered: the envelope's fields, the framework quirks, and the common merchant-facing diagnostics. The full status code table stays on [[json-api-status-codes]].

## Contrasts

- **Envelope vs status** — the HTTP status says what kind of failure; the envelope's `detail` and `source` say which field or parameter.
- **429 vs 503 / 500** — only 429 carries `Retry-After: 60`.

## Error envelope

Every non-2xx response uses this envelope:

```json
{
  "errors": [
    {
      "status": "422",
      "title": "Unprocessable Entity",
      "detail": "The name field is required",
      "source": { "pointer": "/data/attributes/name" }
    }
  ]
}
```

- `status` — the HTTP status as a string (per JSON:API spec).
- `title` — short human-readable name.
- `detail` — long-form explanation (sometimes absent on 401 / 404).
- `source.pointer` — JSON Pointer to the failing field (present on validation errors).
- `source.parameter` — query-parameter name (present on filter / sort validation errors).

`Content-Type: application/vnd.api+json` on every error response. No `WWW-Authenticate` header is returned on 401 (the API does not advertise the auth scheme).

## Framework quirks worth knowing

- **App-not-installed returns 422 with a 404 inside.** App-gated resources (`product-options`, `stores`, `store-quantity`, `units`) wrap the 404 in a 422 envelope when the app isn't installed. Treat either 404 or "422 with `detail` mentioning app gating" as "app not available". An app that **is** installed but whose paid subscription has lapsed answers **402** instead, until the store pays again; the platform then uninstalls it within about 12 hours, after which the 422 applies.
- **403 is essentially unreachable.** The default authorizer is a permissive no-op. Anything that would be 403 elsewhere surfaces as 401, 402, 404, or 422 here. Never branch integrator code on 403.
- **500 carries a support breadcrumb.** When the platform captures the exception, the body includes a `details` field with a log record ID — pass that ID to CloudCart support.
- **`Retry-After: 60` is only on 429.** Other transient failures (503, 500) do NOT include `Retry-After`. Integrators must hardcode their own policy for non-429 backoff.

## Common merchant-facing diagnostics

| Symptom | Likely cause |
|---|---|
| 401 on every request | Missing / wrong / deactivated `X-CloudCart-ApiKey` — see [[json-api-auth]]. |
| 404 on every request | `Host` header doesn't match the merchant's domain. |
| 415 on POST / PATCH | `Content-Type: application/vnd.api+json` missing. |
| 405 on POST to `orders` | Orders cannot be created via API by design — see [[json-api-endpoints]] / [[orders-add]]. |
| 422 with no obvious field | Possibly the app-gating 404-wrapped-as-422 quirk. |
| 429 | Rate-limit exceeded — wait `Retry-After` or buy a pack ([[platform-rate-limits]]). |

## Where it applies

Every non-2xx JSON-API v2 response, and every integrator diagnosing one.

## Related

- [[json-api-v2]] — hub.
- [[json-api-status-codes]] — the full status code table.
- [[json-api-auth]] — 401 / 404 from the auth validation chain.
- [[json-api-endpoints]] — 405 from read-only resources.
- [[platform-rate-limits]] — 429 per-plan caps and pack-purchase mechanism.
- [[orders-add]] — creating orders outside the API.

## Open Questions

- **Cleaner app-gating signal** — the 422-wrapping-404 quirk obscures missing-app from validation failure. A distinct status code (e.g., 423 Locked, or 404 with a typed error) would simplify integrator branching `(verify roadmap)`.
- **`Retry-After` on 503** — currently only emitted on 429. Adding it on 503 would let integrators back off cleanly during maintenance windows `(verify)`.
