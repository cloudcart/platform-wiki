---
type: feature
nav_path: "Apps → Gift Card → Settings"
route_name: apps.gift_card.settings
route_path: /admin/apps/gift_card/settings
aliases: ["Gift card settings", "Gift card amounts", "Gift card validity", "Gift card expiry", "Gift card custom amount", "Настройки на подаръчен ваучер", "Суми на подаръчен ваучер", "Валидност на подаръчен ваучер"]
tags: [apps, gift-card, settings]
plan_gates: []
created: 2026-11-03
updated: 2026-12-11
source_count: 2
---
# Gift Card — Settings tab

> Part of [[apps-gift-card]]. See the hub for the other aspects.

## Purpose

The Settings tab sets what the store sells: the card's name and image, the amounts, an optional custom amount, how long a code stays valid, and whether the storefront page has a redeem form.

## Where to find it

Sidebar → Apps → **Gift Card** → **Settings**, at `/admin/apps/gift_card/settings`.

## What the merchant can do here

- Name and describe the card, and upload its image and the logo for its PDF.
- Set the fixed amounts, and allow a custom amount within limits.
- Make codes expire after a set time.
- Show a redeem form on the storefront gift card page.

## Settings & fields

| Box | Field | Setting | Default | Notes |
|---|---|---|---|---|
| Product | **Product Name** (placeholder `Gift card`) | on the hidden product | `Gift card` | Shown on the gift card screen, the order line and the receipt |
| Product | **Description** | on the hidden product | Empty | Rich text, shown on [[storefront-gift-card]] |
| Product | **Product image** | on the hidden product | Bundled artwork | JPG, PNG, GIF, BMP or WebP. See below |
| Product | **PDF logo** | its own logo | None | Same file types. Printed on the PDF. Without one, the store name is used |
| Gift card amounts | Repeater with **Add amount** | `amounts` | 10, 25, 50, 100 in the store currency | The fixed values on sale |
| Custom amount | **Allow custom amount** | `custom_amount_enabled` | Off | |
| Custom amount | **Minimum**, **Maximum** (placeholder `No limit`) | `min_amount`, `max_amount` | None | Outside the limits: `Please choose a valid gift-card amount.` |
| Validity | **Gift cards expire** | `validity_enabled` | Off | Off means codes never expire |
| Validity | **Valid for**, **Unit** (Days, Months, Years) | `validity_value`, `validity_unit` | 0, month | |
| On-page redemption | **Show redemption form on the gift-card page** | `redeem_on_page` | Off | Signed-in customers see the form. Guests see `Sign in to your account to redeem a gift-card code.` |

## Business rules

### Validity limits the code, not the money

**Gift cards expire** sets the window for **redeeming the code**. The window starts at the moment the card is issued (when its order is paid, [[apps-gift-card-purchase]]) and runs for the set number of days, calendar months or calendar years; the expiry date and time is stored on the card then, so changing the setting later does not affect cards already issued. From that moment on the code is refused. **Valid for** 0 with the switch on also means no expiry. Once a code is redeemed, the wallet credit never expires ([[virtual-wallet-expiry]]).

The help text cites EU consumer-protection guidance of at least 12 months for paid vouchers. The app's catalog description speaks of "how long a redeemed balance stays valid". That is not what this setting does.

On the storefront the page shows `Validity: …`, or `No expiry` / `Безсрочна` when off.

### Amounts become hidden variants

The app keeps one internal gift card product, and each amount is a hidden variant of it. The product does not appear in the catalog, search, feeds, the Google Sheets export, product pickers, up-sell, cross-sell or bumper offers, and its product URL returns 404. Opening it in the product editor redirects to this tab. The amounts are saved here, and the product follows on save.

### The app and its product switch together

The header toggle activates the app and the product together. Activating also saves the settings, so the hidden product is created if missing and its amounts are synced. The switch works with a product image or PDF logo saved: it keeps the saved images as they are. While the app is shown as deactivated in the header, [[storefront-gift-card]] returns 404, and no redeem form is offered.

### Which images are accepted

The server accepts **JPG, PNG, GIF, BMP and WebP**, judged by the file's content, not its name. Anything else is refused on save with `The Product image must be an image.` / `Полето Снимка на продукта трябва да бъде изображение.` (for the logo the field is named **PDF logo** / **Лого за PDF**). The picker's hint lists SVG, but an SVG is refused here, and so are HEIC, AVIF and TIFF. Convert the file to PNG or JPG and save again.

Each file may be up to 1024 MB, the same per-file cap as the file manager ([[settings-files-allowed-types]]); no pixel size is checked. The file is picked from the computer and uploaded with **Save**: the Product image becomes the hidden product's image, the PDF logo is stored as the gift card's own logo, separate from the store logo. Neither appears in the file manager.

### Validity and a scheduled send

If a card's code lapses before its **Send on** date, the recipient email is not sent. See [[apps-gift-card-delivery]].

## Related

- [[apps-gift-card]] — hub.
- [[storefront-gift-card]] — where these settings show.
- [[apps-gift-card-pdf-template]] — the PDF that uses the logo.
- [[apps-gift-card-redeem]] — what validity does when a code is entered.
- [[virtual-wallet-expiry]] — expiry of wallet credits.

## Open questions

None.
