---
type: concept
nav_path: "Concept → Headless storefronts → Storefront API + tokens"
aliases: ["Storefront API", "/api/sf", "Storefront GraphQL", "Public storefront token", "Private storefront token", "X-Storefront-Access-Token", "/api/sf/documents", "/api/sf/files", "cc_nit_ token"]
tags: [nitrogen, headless, graphql, api, tokens, scopes, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[headless-storefront]]. See the hub for the other aspects (Nitrogen overview, deployment methods, Nova platform, customer accounts, environment variables, legacy-vs-Nitrogen surfaces).

# Headless — Storefront API + tokens

## Definition

The **Storefront API** is the single GraphQL endpoint Nitrogen storefronts (and any other custom headless app) use to talk to CloudCart at runtime: read products, list collections, mutate cart, fetch customer profile, etc. It is **distinct from** the admin GraphQL schema at `/api/gql` (see [[json-api-v2]] for the cross-API map) — the storefront schema is curated for customer-facing surfaces.

Every Nitrogen storefront has its own **public + private access tokens** that authenticate calls to the Storefront API. Each token carries its own **set of scopes**, which the API checks on every field: see [[headless-storefront-api-scopes]].

## Scope

Covered:

- The `/api/sf` routes (POST, GET, the signed file links, the playground).
- Required + optional HTTP headers.
- Public vs private token semantics (where each lives, rotation rules, masked-display rules).

Not covered:

- Customer-account login (the `customerLoginCodeSend` / `customerLoginCodeVerify` email-code flow) — see [[headless-customer-accounts]].
- Deployment tokens (a different token surface) — see [[headless-deployment-methods]].
- The endpoint at the cross-API level (admin vs storefront vs JSON-API v2) — see [[json-api-v2]].
- What each token may read and change — see [[headless-storefront-api-scopes]].

## Contrasts

- **Public access token vs private access token** — public goes in browser code and is always visible in the admin. Private is sent only from the storefront's server (`X-Storefront-Private-Token`) and shown once in the admin when generated. Each has its own scopes.
- **Storefront API tokens vs deployment tokens** — Storefront tokens authenticate the deployed app's calls TO CloudCart. Deployment tokens authenticate the deploy command's calls to Nova itself. Different tabs, different rotation rules. See [[headless-deployment-methods]].
- **Storefront GraphQL vs admin GraphQL** — `/api/sf` serves what a shopper sees and does; `/api/gql` serves back-office operations (`productsBulkCreate`, reports, settings). Different schemas and tokens.

## Where it applies

### The `/api/sf` routes

- **`POST <store-host>/api/sf`** — main GraphQL endpoint: catalogue, cart, checkout, customers, shop, search and content.
- **`GET <store-host>/api/sf`** — same endpoint, exposed for introspection clients (GraphiQL, Apollo Studio, codegen tools).
- **Signed file links** — the API hands these out as URLs; each works without a token and expires (15 minutes for the order documents and product files):
  - `GET <store-host>/api/sf/downloads/{id}` — a digital file of a customer's order.
  - `GET <store-host>/api/sf/files/{id}` — a product file, from `productFileLink`.
  - `GET <store-host>/api/sf/documents/{kind}/{id}` — an order's invoice or proforma, from `Order.invoice` and `Order.proforma`.
  - `GET <store-host>/api/sf/gift-cards/{id}/pdf` — a gift card's PDF.

  The pages that hand them out are on [[headless-email-link-pages]].
- **`GET <store-host>/api/sf/playground`** — built-in GraphQL playground UI for developers. **Debug-only — auto-disabled in production.** Accepts the storefront's public token in the `X-Storefront-Access-Token` field plus an optional customer bearer token; it has no field for the private token.

### Authentication headers

- **`X-Storefront-Access-Token: <public-token>`** — names the store. Optional on one of the store's own domains: without it, the store is found from the address the request came to.
- **`X-Storefront-Private-Token: <private-token>`** — OPTIONAL, from the storefront's server only. With it, the server may also send **`X-Storefront-Buyer-IP: <shopper's IP>`**, which then counts as the request's address (for orders, policy consents and the form rate limits); without the private token that header is ignored. A public token sent alongside must belong to the same storefront.
- **`Authorization: Bearer <customer-access-token>`** — OPTIONAL. Runs the whole request as that signed-in customer (their prices, discounts and checkout hand-off), as does naming the token in the operation's `@inContext(buyer:)`; an invalid token is ignored and the request runs as a guest. The operations on the customer's own data (profile, orders, wishlist, addresses) take the token as their `customerAccessToken` argument instead. The token comes from `customerLoginCodeVerify`, after `customerLoginCodeSend` — see [[headless-customer-accounts]].
- **`Content-Type: application/json`**.

A token that is sent but does not verify (an unknown or revoked public token, or a wrong private token) gets a 403 (`ACCESS_DENIED`); the API never falls back to the domain. So does a request without a token on an address that serves no store.

### Tokens for code outside a storefront

The tokens exist only as a Nitrogen storefront's. Other code that calls the Storefront API, such as a product configurator embedded on the store's pages, uses the tokens of one of the store's storefronts. A call made on one of the store's own domains needs no token at all.

### Public access token — client-side, always visible

The public access token is created with the storefront. The merchant sees the full token, with a Copy button, every time the Storefront API tab opens; it is also the storefront's `PUBLIC_STOREFRONT_API_TOKEN` variable. It is meant for client code: it names the store, reads only what its scopes allow (never stock counts), and a customer's own data also needs that customer's access token.

The admin has no button to replace the public token: replacing it would stop every deployed copy of the storefront at once, until each is deployed again.

### Private access token — server-side, shown ONCE on rotation

The private access token starts with the prefix **`cc_nit_`**. The admin shows it masked (e.g., `cc_nit_xxxxxxxx********************`). It is also the storefront's `PRIVATE_STOREFRONT_API_TOKEN` variable, so the next deploy binds it.

**Generate new token** first asks for confirmation (the new token replaces the current one at once, and a storefront deployed with the old one is refused until it is deployed again), then shows the new raw token ONCE with the warning *"Copy this value now. You won't be able to see it again."* The variables page masks it too. The admin screens never show it again, but it can be recovered: through the Admin GraphQL API (its tokens are made in [[settings-pat-tokens]]), `nitrogenStorefrontPrivateToken` returns it to an admin with the Nitrogen permission (with a personal access token, one that has the "full-access" or "settings" scope), and each disclosure is logged; `cloudcart nitrogen env pull` gets it this way. Only for a storefront created before the platform kept the token does it return nothing; there the only recovery is a new token (**Generate new token**, or that API's `nitrogenStorefrontPrivateTokenRotate`).

### Scopes

Each token has its own set of scopes, chosen in the **Access scopes** card of the storefront's **Storefront API** tab ([[nitrogen-storefront-api-tab]]). Public and private tokens reach the same operations only as far as their sets allow; a field outside the caller's set answers null with an `ACCESS_DENIED` error, and stock counts are never given to the public token. A request with no token, on the store's own domain, gets the public defaults. The catalogue, the defaults and the refusals are on [[headless-storefront-api-scopes]]. Operations on a customer's own data, such as `customerUpdate`, also need that customer's access token, whatever the scopes say.

## Related

- [[headless-storefront]] — hub.
- [[headless-storefront-api-scopes]] — what each token may read and change.
- [[nitrogen-storefront-api-tab]] — the tokens and the **Access scopes** card in the admin.
- [[headless-email-link-pages]] — the pages behind the store's e-mail links, and the signed file links.
- [[headless-customer-accounts]] — `customerLoginCodeSend` / `customerLoginCodeVerify` + customer access token.
- [[headless-deployment-methods]] — deployment tokens (different surface).
- [[headless-nitrogen-overview]] — per-site limits + plan-gate context.
- [[headless-environment-variables]] — `PUBLIC_STOREFRONT_API_TOKEN` is auto-injected as a system variable.
- [[nitrogen-storefront-overview]] — Storefront API tab.
- [[json-api-v2]] — the OTHER GraphQL endpoint (`/api/gql`) and how it differs.
- [[metafields-nitrogen]] — the metafield and metaobject queries.
- [[headless-storefront-limits]] — per-visitor limits, list caps, page sizes, `X-Request-Id`.

## Open Questions

_None._
