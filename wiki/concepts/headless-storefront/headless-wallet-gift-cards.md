---
type: concept
nav_path: "Concept → Headless storefronts → Gift cards and wallet"
aliases: ["Headless gift cards", "Headless wallet", "giftCardByHash", "giftCardRedeem", "customerGiftCardResend", "Customer.giftCards", "Customer.wallet", "CustomerWallet", "customerWalletTopUp", "cartWalletUpdate", "Cart.wallet", "Shop.giftCards", "Подаръчни ваучери в Nitrogen", "Портфейл в Nitrogen", "Зареждане на портфейла Nitrogen", "Активиране на ваучер Nitrogen"]
tags: [nitrogen, headless, storefront-api, gift-card, wallet, store-credit, concepts]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 3
---

# Headless — gift cards and the wallet

> Part of [[headless-storefront]]. The admin side is on [[apps-gift-card]] and [[virtual-wallet]].

## Definition

What a Nitrogen storefront can show and do with the store's gift cards and the customer's wallet (store credit) through `/api/sf`. This covers a card opened from its link, redeeming a code into the wallet, the customer's own cards, the wallet's balance and activity, topping the wallet up, and paying part of a cart from it. These follow the same rules as the classic storefront's pages, [[storefront-gift-card]], [[customer-gift-cards]] and [[customer-wallet]].

These operations reached the platform on 26–27 November 2026.

## Scope

Covered:

- `Shop.giftCards`, `giftCardByHash`, `Customer.giftCards`, `giftCardRedeem`, `customerGiftCardResend`.
- `Customer.wallet`: balance, expiring credit, activity and top-up options.
- `customerWalletTopUp`, and `cartWalletUpdate` for paying toward a cart.

Not covered:

- Selling a gift card and its delivery to the recipient — see [[apps-gift-card]].
- How the wallet is paid at the classic checkout — see [[virtual-wallet-checkout]].
- The rules of the separate top-up and gift card checkout — see [[wallet-gift-instrument-checkout]].

## Contrasts

- **A card read by its link vs in the customer's list** — by its link (`giftCardByHash`), the card shows its full `code` and needs no sign-in. In `Customer.giftCards` it shows only `maskedCode` (`••••-••••-••••-PQRS`), plus the recipient's e-mail and when it was last sent.
- **Top-up vs paying from the wallet** — a top-up puts money into the wallet through a checkout of its own. `cartWalletUpdate` spends wallet money on the shopping cart.
- **The top-up's cart vs the shopping cart** — a top-up never touches the storefront's cart. The store makes a separate cart for the amount.

## Where it applies

### Whether the store sells gift cards

`Shop.giftCards` is not null while the Gift Card app is installed and on. A storefront shows its gift card pages, the account's "Gift cards" and the redeem forms only then. `redeemOnPage` says whether the store's `/gift-card` page offers the form to redeem a code (**Show redemption form on the gift-card page** on [[apps-gift-card-settings]]).

### A card opened from its link

`giftCardByHash(hash)` reads a card by the key in its links: `/gift-card/{hash}`, `/gift-card/r/{hash}` and `/gift-card/pdf/{hash}`. The store's e-mails, the card's PDF and the account page send these links. Whoever holds the link sees the card, with no sign-in, as on the platform's own page, so the storefront renders it on a page that is never cached. An unknown key, or a store without the Gift Card app, answers null.

A card gives its amount, `code`, `status` (`ACTIVE`, `REDEEMED`, `DISABLED`, `EXPIRED`), `redeemable`, `expiresAt`, the recipient's name and the buyer's message. It also gives:

- `redeemQrCode`: the scan-to-redeem link (`/gift-card/r/{hash}`) as a QR image, while the card can be redeemed.
- `pdf`: the platform's PDF of the card, as view and download links that expire 15 minutes after the card was read.

An active card past its validity reads `EXPIRED`.

### Redeeming a card

`giftCardRedeem(customerAccessToken, code | hash)` takes the code as the customer typed it (dashes and case do not matter), or the key of the card's link. The card's value is credited to the signed-in customer's wallet and the card becomes `REDEEMED`. One card is redeemed once. The store e-mails the customer that the wallet was topped up, as on the platform.

- A guest has no wallet: the storefront signs them in first and returns to the link.
- An unknown code, or a card already redeemed, expired or disabled, is refused with the store's own message (`INVALID`). Repeated unknown codes lock redemption for that customer for a while, with the same message as on the platform ([[apps-gift-card-redeem]]).

### The customer's cards

`Customer.giftCards` lists the cards the customer bought or redeemed, newest first, as "My account → Gift cards" does. It is empty while the store does not run the Gift Card app. `customerGiftCardResend(id)` sends the recipient's e-mail again for a card the customer bought and sent to someone (`canResend`).

### The wallet

`Customer.wallet` reads what the platform's wallet page shows:

- `balance`: what can be spent now, the unspent part of credits that have not expired.
- `expiringSoon`: unspent credit that expires within 30 days, and the nearest date. See [[virtual-wallet-expiry]].
- `activity`: each credit with its status (`PENDING`, `APPROVED`, `REJECTED`, with `note` saying why it was rejected) and expiry, and one row per order that spent money, newest first. `transactionId` narrows it to one credit. The wallet-credited e-mail links to `/account/wallet?filters[id]={id}`, so a storefront serving that path passes the id on.
- `topUp`: the store's fixed amounts (smallest first), whether the customer may type an amount (`customAmount`), and its `minimum` and `maximum`. It is null when the store sells no top-up ([[virtual-wallet-settings]]).

A pending credit is in the activity but not in the balance until the merchant approves it ([[virtual-wallet-transactions]]).

### Topping up

`customerWalletTopUp(customerAccessToken, amountId | customAmount)` starts a top-up, as the account page does. The store makes a cart of its own for the amount and answers with:

- `checkoutUrl`: the store's checkout for that cart, valid for 10 minutes, which signs the customer in there. The storefront sends the browser to it.
- `cart`: the same cart, for a client that pays it in its own checkout with the cart's payment methods and `cartSubmitForCompletion` ([[headless-checkout-submit]]). Nothing is delivered, so no address or delivery option is asked for.

The wallet is credited when the order is paid. An amount the store refuses comes back with the store's message on that input (`INVALID`). A store that sells no top-up answers `NOT_ALLOWED`. The checkout for a top-up follows [[wallet-gift-instrument-checkout]].

### Paying from the wallet

`cartWalletUpdate(cartId, use, amount)` makes the signed-in customer's wallet pay part or all of their cart, or stops it. Without an `amount` the wallet pays all it can and follows the total as delivery or a discount moves it; zero stops it. `Cart.wallet` shows the wallet's name as the merchant calls it, the `balance`, what it pays (`applied`) and what is left for the payment method (`amountDue`). When the wallet pays everything, the cart's payment methods hold only the wallet's own method, already chosen. The classic checkout's version is on [[virtual-wallet-checkout]].

## Related

- [[headless-storefront]] — hub.
- [[apps-gift-card]] — the Gift Card app.
- [[apps-gift-card-redeem]] — how redeeming works.
- [[virtual-wallet]] — the wallet in the admin.
- [[virtual-wallet-checkout]] — paying with the wallet at checkout.
- [[wallet-gift-instrument-checkout]] — the separate checkout for a top-up or a gift card.
- [[storefront-gift-card]] — the classic gift card page.
- [[customer-gift-cards]] — the classic "My account → Gift cards".
- [[customer-wallet]] — the classic wallet page.
- [[headless-email-link-pages]] — the other pages behind the store's e-mail links.

## Open Questions

_None._
