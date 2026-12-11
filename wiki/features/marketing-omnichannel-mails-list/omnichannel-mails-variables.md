---
type: feature
nav_path: "Marketing → Channels → Email notifications → Variables"
route_name: marketing-mails-list
route_path: /admin/marketing/omnichannel/mails/list
aliases: ["Customer mail variables", "Mail allowed_vars", "Mail allowed_subject_vars", "Variable allow-list", "Имейл променливи", "Допустими променливи в шаблон"]
tags: [marketing, omnichannel, email, notifications, variables, templating]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[marketing-omnichannel-mails-list]]. See the hub for related aspects (mail labels, editor modal, toggles & gating, abandoned-cart, customisation limits).

# Email notifications — variables

## Purpose

Each [[omnichannel-mails-labels|mail label]] declares a fixed **allow-list of variables** that may appear in its body and subject. Only the variables on that list are filled in at send time; any other `{$name}` in the template stays in the email as literal text. This page documents how the allow-list works, where it lives, how the merchant inserts variables, and what each order mail can show.

## Where to find it

The variables legend appears in the right-hand panel of the **template editor modal** at `/admin/marketing/omnichannel/mails/list` (click any row's Name to open). See [[omnichannel-mails-editor-modal]].

## What the merchant can do here

- See the **2-column grid of `{variable, description}`** in the editor's variables legend.
- **Click any variable button** (`fa-copy` icon) to copy the variable code (e.g., `{$order_id}`) to clipboard, then paste into the Subject input or Unlayer body.
- The legend is **per-label** — opening `welcome` shows account variables; opening `order_status_change` shows order variables.

## Settings & fields

### Variable allow-list shape

Per label, two lists:

| Key | Purpose |
|---|---|
| `allowed_vars` | Variables that may appear in the **HTML body**. Filtered server-side at send time. |
| `allowed_subject_vars` | Variables that may appear in the **subject line**. Filtered server-side at send time. |

The endpoint `GET /admin/api/core/marketing/customer-mails/{id}/variables` returns the body's `allowed_vars` list as `[{value, name}, ...]` — this populates the editor's variable-insert legend.

### Allowed variables — `order_product_fulfil` sampling

For the `order_product_fulfil` label:

`{$logo}`, `{$shop_url}`, `{$shop_name}`, `{$customer_first_name}`, `{$customer_last_name}`, `{$customer_email}`, `{$product_list}`, `{$related_products}`, `{$best_sellers}`, `{$order_id}`, `{$purchase_date}`, `{$total}`, `{$subtotal}`, `{$order_discount}`, `{$order_status}`, `{$note}`, `{$site_order_link}`, `{$shipping_provider}`, `{$fulfillment_status}`, `{$billing_address}`, `{$shipping_address}`, `{$shipping_provider_description}`, `{$payment_provider_description}`, `{$desired_delivery_date}`, `{$admin_note}`, `{$delivery_date}`, `{$expedition_date}`, `{$tracking_link}`, `{$tracking_code}`, `{$shipping_price}`, `{$payment_status}`, `{$payment_provider}`, `{$tax}`.

### Variable groupings per label family

- **Account labels** (`welcome`, `email_confirmation`, `password_change`, …) — `{$customer_first_name}`, `{$customer_last_name}`, `{$customer_email}`, `{$shop_url}`, `{$shop_name}`, `{$logo}`. No order variables.
- **Order labels** (`order_add`, `order_status_change`, `order_product_fulfil`, `send_invoice`, …) — order + customer + shop variables. `{$order_id}`, `{$total}`, `{$tracking_link}` etc.
- **Abandoned cart** (`abandoned_restore_link`) — cart variables + `{$link}` (the restore-cart URL). See [[omnichannel-mails-abandoned-cart]].
- **Newsletter** (`customer_newsletter_subscribe`, `customer_newsletter_unsubscribe`) — subscriber + shop variables.
- **Product favourite labels** (`product_out_of_stock`, `product_quantity_low`) — product + customer + shop variables.

**Order confirmation** (`order_add`) and **status change** (`order_status_change`): the `order_product_fulfil` list above minus the delivery and tracking variables (`{$delivery_date}`, `{$expedition_date}`, `{$tracking_link}`, `{$tracking_code}`); `{$product_list}` and `{$tax}` are allowed, and the default status-change template shows the product list. The bank-transfer, cash-on-delivery and voucher confirmations add `{$bank_details}`, `{$cod_details}` and `{$voucher_details}`. See [[omnichannel-mails-order-confirmation]]. `send_invoice` has the same list plus `{$invoice_number}`, `{$invoice_link}`, `{$return_waybill}` and the delivery and tracking variables. No customer mail has a product-review variable; `rate_orders_products` is never sent ([[omnichannel-mails-labels]]).

**Contact request** (the visitor's message to the store) is a store alert, edited on [[settings-admin-notifications]]: `{$contact_first_name}`, `{$contact_last_name}`, `{$contact_email}`, `{$contact_phone}`, `{$message}`, `{$shop_name}`, `{$shop_url}`, `{$site_url}`; in the subject `{$subject}` and `{$shop_name}`. The default body shows the email, name, phone and message. For a signed-in customer the name, email and phone come from the customer's account instead of the form.

### Allowed variables — `send_order_files_download_link` (digital download)

The digital-download email allows, in the body and the subject: `{$logo}`, `{$shop_url}`, `{$shop_name}`, `{$customer_first_name}`, `{$customer_last_name}`, `{$customer_email}`, `{$order_id}`, `{$download_link}`, `{$products_count}`, `{$product_list}`, `{$related_products}`, `{$best_sellers}`, `{$total}`, `{$subtotal}`, `{$order_discount}`, `{$tax}`, `{$order_status}`, `{$note}`, `{$site_order_link}`, `{$fulfillment_status}`, `{$payment_status}` and `{$payment_provider}`. `{$download_link}` opens My account → Files for the order's files, and `{$products_count}` is the number of digital-file products in the order. No file is attached to this email; the files are downloaded from the account ([[products-digital]]).

### Tracking variables

`{$tracking_code}` is the fulfilment's tracking number and `{$tracking_link}` its tracking URL. A courier app that creates the waybill fills both: DPD Bulgaria (Speedy), for example, puts the waybill number and, per its **Tracking shipment** setting, the store's own tracking page or DPD's. On a manual fulfilment they are the **Tracking number** and **Tracking URL** the merchant types. An empty field renders as nothing. The default `order_product_fulfil` template already contains both.

### `{$related_products}` and `{$best_sellers}`

Allowed on the order mails (`order_add`, the three payment-method confirmations, `order_status_change`, `order_product_fulfil`, `order_product_add`, `order_payment_error`, `send_invoice`, `send_order_files_download_link`) and on `abandoned_restore_link`; `{$best_sellers}` also on the account mails (`welcome`, `email_confirmation`, `password_change`, `send_password_reset_link`). Each renders one row of up to 4 products: image, name as a link, price (the discounted price when there is one).

- `{$related_products}` — products from the categories of the order's (or cart's) products, the ordered ones excluded.
- `{$best_sellers}` — the store's 4 best-selling products.

The block has fixed styling: product names bold in blue, prices in grey. It carries no heading; a caption such as "You may also like" is text the merchant writes in the template around it. The template's colours do not change the block.

## Business rules

### Server-side filtering before template rendering

When an event fires, only the label's allowed variables are substituted; extra context the platform holds is not offered to the template. A variable that is not on the label's list is left in the email as the literal `{$name}` text. The subject is filled the same way from `allowed_subject_vars`.

### Variable insertion path — copy-from-legend, not free-type

The editor expects the merchant to **click variables in the legend** to copy them to clipboard, then paste. Pasting a code that is not in the legend into the body **does not error at save**; at send time it is not filled, and the recipient sees it as literal text (for example `{$order_number}`).

### No required variables

No variable is required in a subject or body: a subject without `{$order_id}` saves and sends as written.

### Magic variables (cross-channel) — see the cross-channel reference

The cross-cutting `{$shop_name}`, `{$shop_url}`, `{$logo}`, `{$customer_first_name}` family are shared across customer mails AND campaigns — see [[marketing-channels-cross-magic-vars]] for the unified glossary.

### Variables in the body use `{$variable}` syntax

The template engine syntax for substitution is `{$variable_name}` — single curly braces with dollar prefix. Inserted-by-clipboard tokens follow this format. Variable names are case-sensitive (`{$order_id}` substitutes; `{$Order_ID}` does not) (verify).

### The legend list is fetched fresh per modal-open

`GET /admin/api/core/marketing/customer-mails/{id}/variables` runs on every modal open. Adding a variable to a label's `allowed_vars` server-side is reflected immediately to merchants without a Vue rebuild — the Vue component is label-agnostic.

## Related

- [[marketing-omnichannel-mails-list]] — hub.
- [[omnichannel-mails-labels]] — each label's allow-list scope.
- [[omnichannel-mails-editor-modal]] — the variables legend lives in the editor.
- [[omnichannel-mails-abandoned-cart]] — uses `{$link}` (restore-cart URL).
- [[marketing-channels-cross-magic-vars]] — shared variables across customer mails + campaign channels.
- [[email-template]] — Email template entity.

## Open questions

_None._
