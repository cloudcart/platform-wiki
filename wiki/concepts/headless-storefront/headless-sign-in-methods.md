---
type: concept
nav_path: "Concept → Headless storefronts → Sign-in methods"
aliases: ["customerSignInCodeSend", "customerSignInCodeState", "customerSignInByLink", "customerSignInWithGoogle", "customerCreateWithGoogle", "Shop.googleSignIn", "customerEmailConfirmationSend", "emailConfirmed", "pendingEmail", "CONFIRM_EMAIL", "RESET_PASSWORD", "Sign in with Google on Nitrogen", "Google One Tap Nitrogen", "Headless e-mail confirmation", "Headless password link", "Вход с Google в Nitrogen", "Вход с линк от имейла", "Потвърждение на имейл Nitrogen", "Смяна на имейл Nitrogen"]
tags: [nitrogen, headless, storefront-api, customer, authentication, google, concepts]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 3
---

# Headless — sign-in methods

> Part of [[headless-storefront]]. The e-mailed six-digit code itself, the customer token and registration are on [[headless-customer-accounts]].

## Definition

The ways a customer signs in on a Nitrogen storefront through `/api/sf` beyond typing the e-mailed six-digit code, and the customer's e-mail confirmation. Every method ends as the code does: a customer access token for the same [[customer]] record the classic storefront uses.

These operations reached the platform between 26 November and 10 December 2026.

## Scope

Covered: a code that says whether it went out, sign-in by e-mailed link, sign-in with Google, e-mail confirmation and change, and signing out.

Not covered:

- Verifying the code, the token, its lifetime and registration by `customerCreate` — see [[headless-customer-accounts]].
- The classic storefront's sign-in page — see [[customer-login]].
- The new checkout's own contact and sign-in step — see [[checkout-v2-contact-sign-in]].

## Contrasts

- **`customerSignInCodeSend` vs `customerLoginCodeSend`** — the same code by the same rules. The newer one says whether it went out; the older one, deprecated, always answers the same and reveals nothing about who has an account.
- **`customerSignInCodeState` vs `customerSignInCodeSend`** — the first mails nothing, so a checkout can ask before it sends.
- **Sign-in with Google on the classic storefront vs on Nitrogen** — the classic storefront sends the shopper to Google and back. A Nitrogen storefront shows Google's own prompt on its page and hands its answer to the API. Both run on the same **Google Login** app ([[apps-google-connect]]).

## Where it applies

### A code that says whether it went out

`customerSignInCodeSend(email, resend)` mails the six-digit code only to an active, non-guest customer of the store, as `customerLoginCodeSend` does. It answers:

- `sent`: whether a code went out, which means the store has that customer. A checkout uses it to show the code form to a customer and let anyone else carry on as a guest.
- `resendAfter`: seconds until the address can be mailed again; 0 when it can be mailed now.

With `resend: false`, a code is mailed only when the address has none it can still use: none was sent, or the one sent has expired (an hour), run out of tries or been used. `sent` is then true for a code mailed earlier as well.

`customerSignInCodeState(email)` answers `account`, `sentAgo` and `resendAfter` and mails nothing. Asking it counts against the same per-visitor limit as sending, and past that limit the answer is `THROTTLED` ([[headless-storefront-limits]]).

Since 7 December 2026, a new sign-in right after a code was used gets a fresh code at once. Before that, a sign-in to the same address within a minute of the last one got no mail.

### Signing in by the store's e-mailed links

The platform still e-mails two links that end in a code: the e-mail confirmation link, `/auth/confirm-email/{code}`, and the password link, `/auth/reset-password/{code}`. They are sent from the admin, on registration while the store asks accounts to confirm their e-mail, and on a change of e-mail. A storefront that serves these paths passes the link's last segment to `customerSignInByLink(kind: CONFIRM_EMAIL | RESET_PASSWORD, code)`:

- The customer is signed in and their e-mail counts as confirmed. A change of e-mail that was waiting moves to the account.
- No password is set, because storefronts sign in by code.
- A confirmation link works for 24 hours and a password link for an hour, once each.

Refusals: a wrong, used or expired link is `TOKEN_INVALID`; a waiting e-mail that another account took in the meantime is `TAKEN`; a disabled account is `CUSTOMER_DISABLED`; a confirmation on a store that takes guests only is `NOT_ALLOWED`, because such a store keeps no accounts. **Customer profiles** on [[settings-cart-accounts-registration]] sets whether a store takes guests only.

### Sign-in with Google

`Shop.googleSignIn` carries the `clientId` that Google's sign-in prompt opens with. It is null unless the store runs the **Google Login** app ([[apps-google-connect]]) and keeps customer accounts (not guests only). Google shows the prompt only on a domain that CloudCart's Google client lists. On any other storefront domain the prompt does not appear, and the visitor signs in by code.

1. The storefront shows Google's prompt and passes the token it returns, with its `nonce`, to `customerSignInWithGoogle(idToken, nonce)`.
2. The store signs in the customer that the Google account is connected to, or else the customer with that e-mail, and connects the account to them. An e-mail left by a guest's order becomes the account, as on the store's own registration.
3. When the store has no customer for that account, nothing is created. The answer carries a `registration` with the e-mail Google confirmed, the first and last name, and a `hash`. The storefront shows its registration form with them, and `customerCreateWithGoogle(hash, input)` registers the visitor and signs them in. This uses the store's own registration (policies, default group, welcome e-mail), with no code e-mailed. `input.email` must be the e-mail Google gave. The hash works once, within half an hour.

Refusals: a token that fails a check, or a wrong, used or expired hash, is `TOKEN_INVALID`; a disabled account is `CUSTOMER_DISABLED`; a store without Google Login, or one that takes guests only, is `NOT_ALLOWED`. These attempts count with sign-in by code toward `THROTTLED`.

### E-mail confirmation and a change of e-mail

- `Customer.emailConfirmed` is true once the address was confirmed by the confirmation link, the password link or a sign-in code sent to it. A store that does not take orders from unconfirmed accounts (**Customer accounts verification** on [[settings-cart-accounts-registration]]) keeps them out of its checkout.
- `customerEmailConfirmationSend` sends the confirmation link again, as the store's account page does. It goes to the waiting new address when there is one, otherwise to the account's address. It is refused with `NOT_ALLOWED` when the address is already confirmed, or when the store does not restrict unconfirmed accounts and no change is waiting.
- `customerUpdate` with a new `email` does not change the address at once. The new one waits in `Customer.pendingEmail` for its link, and `email` stays the old one until the link is opened. This matches the classic account page ([[customer-account]]).

### Signing out

`customerAccessTokenDelete` ends the token it is given and every token of the same sign-in. This includes the token the store's new checkout was opened with from the storefront's cart link, and the one a storefront took over from the checkout's sign-in. Signing out on either side signs the customer out of both. Their sign-ins on other devices go on.

## Related

- [[headless-storefront]] — hub.
- [[headless-customer-accounts]] — the six-digit code, the token and registration.
- [[headless-storefront-limits]] — `THROTTLED` and the per-visitor limits.
- [[headless-checkout-submit]] — the cart's link into the store's checkout.
- [[apps-google-connect]] — the Google Login app.
- [[settings-cart-accounts-registration]] — who may order, and unconfirmed accounts.
- [[customer-login]] — the classic storefront's sign-in page.
- [[customer-account]] — the classic account page and its e-mail change.
- [[customer]] — the customer record behind every sign-in.

## Open Questions

- How a merchant gets a storefront domain added to CloudCart's Google client, so the prompt shows there. The code reads the list from outside the store, and no admin screen shows it.
