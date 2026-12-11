---
type: feature
nav_path: "Apps → Multilang → Create → Step"
route_name: apps.multilang.create
route_path: /admin/apps/multilang/create/:type, /admin/apps/multilang/create/step/:step
aliases: ["Multilang Create", "Create sister site", "Link existing site", "Multilang wizard"]
tags: [apps, administration, multilang, wizard, create, sister-site]
plan_gates: []
created: 2026-05-21
updated: 2026-12-11
source_count: 3
---
# Multilang → Create → Step

## Purpose

The **Create / Step** wizard adds a new **sister site** to a Multilang setup. The merchant arrives from [[apps-multilang-stores]] via the "+ Add language site" button. The `:type` URL parameter picks one of two sub-flows:

- **`type=new`** → provision a brand-new CloudCart store as the sister site.
- **`type=exist`** → link one of the merchant's own existing CloudCart stores as the sister.

After the type page, the wizard advances through the `apps.multilang.step` route. For the full feature set, see [[apps-multilang]].

## Where to find it

[[apps-multilang-stores]] → "+ Add language site" → one of:
- `/admin/apps/multilang/create/new` — new sister site.
- `/admin/apps/multilang/create/exist` — link existing.

The wizard then advances via `/admin/apps/multilang/create/step/:step`.

## What the merchant can do here

The wizard has **5 steps** (step 1 is the `new`/`exist` landing; steps 2–5 are the `apps.multilang.step` progression):

| Step | What the merchant configures |
|---|---|
| 1 (type) | `new` vs `exist`. New = create a brand-new CloudCart store as sister; Exist = link one of the merchant's existing CloudCart stores. |
| 2 | Pick which entity types to **copy** to the sister (products, categories, blog, pages, etc.) and whether to translate each. |
| 3 | Per-product copy settings — fine-grained per-entity flags. |
| 4 | Pick the sister's own **plan** and optional add-on apps (see Business rules). |
| 5 | Order summary + payment confirmation (HTTP `402` if the merchant hasn't yet paid for the plan + features). |

After step 5 + payment, the merchant lands on [[apps-multilang-progress]], which runs the actual sync. Steps 2–5 are gated by `started == 0`; once the sync has started, navigating to any step redirects to Progress (the merchant can no longer change copy / feature toggles).

## Settings & fields

### `type=new` — required input fields

The `createNew` flow collects **exactly four** fields; there is **no theme/template field** here (the sister inherits the master's theme automatically — see Business rules):

| Field | Notes |
|---|---|
| `domain` | **Subdomain slug only**, not a full domain. Validation: `required\|regex:/^[a-z0-9\-]+$/i\|isAvailable`. The merchant enters e.g. `mystore-en`; the platform appends `.cloudcart.net` → sister provisioned at `<slug>.cloudcart.net`. Dots, slashes, protocol prefixes are **rejected**. |
| `language` | ISO code (en / bg / ro / de / …). Mandatory. |
| `currency` | Sister-site currency (may differ from master). |
| `unit_system` | Measurement unit system for the sister. |

A custom domain (e.g. `en.merchant.com`) is mapped **after** the site is live, via the sister's [[settings-domains]] + DNS + [[apps-lets-encrypt]] — that is a post-create step, not part of this wizard.

### `type=exist` — fields

| Field | Notes |
|---|---|
| **Select an existing store** | Dropdown of the **merchant's own** non-deleted CloudCart stores (the merchant can't link someone else's store). Help: *"The selected store will be displayed as an additional language version"*. The only field. |

Linking installs Multilang on the chosen store and marks it as configured at once: it skips steps 2–5, buys no plan and copies nothing. Sync runs one way, master to sister, as for any sister ([[apps-multilang-main-model]]).

### Error handling

Field-level validation errors are surfaced inline on both the new-site and link-existing forms.

## Business rules

### Linking an existing store keeps its own data
Linking copies no prices, products or currency from the master; the linked store keeps its own currency and prices, with no conversion.

### What a new sister takes from the master
At create time the install job copies these from the master onto the new sister:
- `template_id` (theme) — the sister's starting theme; afterwards it's a regular CloudCart site and can switch to any standard theme via its own Theme Marketplace catalogue (no Multilang-specific restriction).
- `user_id` (account owner), `reseller_id`, `key_account_id`, `cc_user_id`.
- `industry` / `main_industry`.
- `next_billing_date` (set to tomorrow).

The master's plan and its list of installed apps are written into the sister's Multilang settings for reference, but they install nothing and set no plan. The sister has its **own plan**: in step 4 the merchant picks it from every active plan except the free Start Up plan (`startup`), and step 5 adds it to the order. A plan whose product limit is below the master store's product count is shown disabled. The app sets no limit on how many sister sites a master has; each is a separate store with its own plan. Its **apps** are the ones every new CloudCart store receives, plus those ticked in step 4, which offers only GDPR, Let's Encrypt, Stores Sync, Domain Redirect and Bumper Offer (those not already installed on the master store); shipping apps are never carried over. Any other app the master uses (Google Analytics, Search Console, a courier) is installed and set up on the sister separately. Plan-feature quotas are per site. The merchant cannot pick a different reseller / key account for the sister.

### Store settings start from defaults
A new sister gets the language, currency and unit system entered in the wizard and the account's country; its other settings start from a new store's defaults. The store **Email**, which receives contact-form messages and store notifications, starts as the CloudCart account's e-mail address, not the master's Email setting; it is changed on the sister's own [[settings-general-store-details]]. A linked existing store keeps all of its own settings.

### Sister created locked + forced into the wizard
The sister is created with the Multilang `is_locked` flag set to `1` and `step = 2`, forcing it into the multilang wizard from the master's side. The master's owner record is copied to the sister so the same owner can log in to both.

### DNS / SSL is not verified inline
The `domain` slug is stored as entered; DNS is **not** auto-verified at submit. The downstream install workflow attempts SSL cert issuance via [[apps-lets-encrypt]]. If DNS isn't pointing yet, the sister sits in **Pending** on [[apps-multilang-stores]] until DNS resolves and the cert provisions.

### Initial sync runs in the background
Sync runs as a background queue task. The merchant is **freed to navigate** — they can close the browser and return; each refresh of [[apps-multilang-progress]] returns the latest `remaining` count.

### Payment in step 5
Step 5 puts the plan, the ticked apps and the copy / translation services into a checkout and sends the merchant to pay (see [[settings-cart]]).

### Uninstall leaves the sister intact
When the master uninstalls Multilang, cleanup removes each sister's Multilang app instance, but the **site itself remains** a valid CloudCart store (catalog, customers, orders, theme retained). The link is severed and master→sister sync stops; the merchant can re-link later via `type=exist`.

### Permission
Standard apps permission scope.

## Related

- [[apps-multilang]] — Multilang hub.
- [[apps-multilang-stores]] — sister-sites list (parent + landing after the wizard).
- [[apps-multilang-settings]] — feature toggles.
- [[apps-multilang-progress]] — sync progress after wizard completion.
- [[apps-lets-encrypt]] — SSL cert provisioning for the sister-site domain.
- [[settings-domains]] — custom-domain mapping (post-create).
- [[settings-cart]] — checkout for the plan + features payment at step 5.

## Open questions
