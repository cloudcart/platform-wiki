---
type: feature
nav_path: "Orders → Order details → Receipt → Rendering"
route_name: admin.orders.receipt
route_path: /admin/orders/receipt/:order_id
aliases: ["Receipt rendering", "Документ за регистриране на продажба", "Receipt QR code", "Receipt VAT group", "Receipt PDF format", "Receipt thermal size", "Receipt language", "Receipt currency", "Receipt filename", "Receipt powered by footer", "Receipt template"]
tags: [orders, receipt, pdf, rendering, smarty]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---
> Part of [[orders-receipt]]. See the hub for the other aspects (surfaces, eligibility, numbering).

# Receipt — rendering (per order)

## Purpose

Explains **how the receipt PDF is produced and what it looks like**: the small thermal-receipt paper size, print-only protection, the language and currency it renders in, the download filename pattern, the N18-controlled template, and the plan-gated "Powered by" footer. This is the aspect to read for any *"why is the receipt tiny / in the wrong language / not editable / showing the CloudCart footer"* ticket.

## Where to find it

The receipt PDF is opened from the *"Receipt number # &lt;number&gt;"* link in the **Order history** section of [[orders-details]] (see [[orders-receipt-surfaces]]). The route is `/admin/orders/receipt/{order_id}/{output?}` with `output` = `I` (inline, default) or `D` (download).

## What the merchant can do here

- Open the PDF inline (`I`) in a new tab, or download it (`D`).
- Print it from the browser, or save it locally.

The merchant CANNOT change the layout, language, or currency from the admin UI — all are derived automatically (below).

## Settings & fields

The receipt is rendered by the N18 Audit app's fixed receipt template; the merchant cannot customise it from the admin UI. Top to bottom it holds:

| Block | Content |
|---|---|
| Store header | Store logo; company name (the site name when no company name is set); address; *Булстат/ЕИК или ЕГН*; VAT number; *Телефон*; email; store URL. All taken from the store's company details on [[settings-invoicing]] (Company BULSTAT, Company VAT); the address and the BULSTAT and VAT lines print only when filled. |
| Item lines | One line per product with its line total, followed by the product's VAT group letter: **А** (0 %), **Б** (20 %), **Г** (9 %). A product with quantity above 1 gets a second line `<quantity> * <unit price>`. Shipping and fee lines that count toward the total before VAT are printed as their own lines with the same VAT group letter. |
| Totals | The order's total lines as shown on the order (subtotal, discounts, the VAT line(s) as named on the order, the grand total), minus lines set to stay off invoices. On a Bulgarian receipt for prices entered without VAT, the VAT line reads *С включен …*. |
| Payment | *Начин на плащане* (the payment provider). When part of the order was paid from the CloudCart Wallet, the wallet part and the remainder due (*За плащане*) are printed too. |
| QR code | The sale's QR code (below). |
| Title | *Документ за регистриране на продажба*, then *№<receipt number> от дата <date>*. The date is the day the receipt number was assigned, printed as `dd.mm.yyyy` with no time. |
| Footer | The order ID, the payment transaction ID, and the card terminal ID when the payment provider supplies one. |

**QR code content.** The QR code encodes one text line made of six values joined by `*`: the store's **УИН** (the unique number NAP assigned to the e-shop, entered in the [[apps-n18-audit]] settings), the order ID, the payment transaction ID, the receipt date (`YYYY-MM-DD`), the receipt time (`HH:MM:SS`), and the order total.

**Buyer data.** The receipt carries no buyer details: no customer name, address, company or VAT number (*ИН по ЗДДС*). The buyer's company and VAT number are printed on the invoice — see [[orders-invoice]].

**Three distinct templates, three distinct settings.** The `print_body` setting on [[settings-invoicing]] is for the **Print Order** action (the merchant's quick print from the order header), NOT for receipts or invoices. Receipts use a fixed N18-Audit template; invoices use the `invoice_body` setting if customised.

## Business rules

### PDF format is small thermal-receipt size (`B`), not A4

Unlike the invoice (A4 portrait, 20 mm margins) the receipt PDF uses `format = B` — a smaller paper format closer to thermal-receipt width — with very tight 4 mm margins all around and no header/footer margins. This is intentional: receipts are designed to print on small receipt printers or be glanced at on a phone. Merchants printing receipts on A4 paper will see them centred with significant white space.

### PDF protection — print-only (no modify, no copy)

The receipt PDF carries protection allowing ONLY print. Unlike the invoice (which allows modify and copy), the receipt is locked down — recipients cannot copy text out of it or modify it. This matches the receipt's role as proof-of-payment evidence.

### Render language — the order's locale, not the site default

The receipt PDF wraps its rendering in a language-switching callback that activates the order's stored `locale` (the customer's checkout language). The store's primary language is NOT used unless the order has no locale. This ensures the customer's receipt always renders in the language they used to place the order, even if the merchant later changed the storefront default.

### Currency — the order's stored currency

The receipt renders amounts in the order's stored currency (BGN / EUR / USD / etc. as captured at checkout). The store's default currency is irrelevant for the receipt's display — the customer sees the figures they actually paid in.

### Filename pattern when downloaded

In download mode (`D`) the PDF is named `order_<order_number>_receipt_<YYYY-MM-DD>.pdf`, where the date is the order's `date_added`. The inline route (`I`) returns it as `receipt.pdf`, since the browser handles display.

### Same render stack as the invoice

The receipt is rendered as HTML by the Invoicing provider, then converted to PDF using the platform's PHP PDF library (typically mPDF). Styling uses inline CSS optimised for print. The route returns the PDF binary with `content-type: application/pdf` — no AJAX / no Vue, a direct browser response, typically via an `<a target="_blank">` link.

### "Powered by" footer — only below a plan threshold

Below a configurable plan-level threshold, the receipt PDF gets a small *"Powered by CloudCart"* footer line. On higher-tier plans (the `showPoweredBy` toggle returns false), the footer is omitted. This mirrors the invoice / credit-note behaviour.

## Related

- [[orders-receipt]] — hub.
- [[settings-invoicing]] — the `print_body` / `invoice_body` settings the receipt is deliberately independent of.
- [[apps-n18-audit]] — owns the receipt template layout.
- [[orders-invoice-single-rendering]] — the A4 invoice render this is contrasted against (format, margins, protection).
- [[order]] — entity carrying `locale`, currency, `date_added`, order number.

## Open questions

None.
