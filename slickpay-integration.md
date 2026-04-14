# SlickPay Integration Guide

> Audience: backend engineers integrating SlickPay into a web application to accept online payments in Algerian Dinar (DZD) for the first time.
>
> Last reviewed: 2026-04-14. SlickPay's documentation is sparse and evolves without changelogs — always cross-check against the live API before shipping.

---

## 1. What SlickPay is (and what it isn't)

SlickPay (slick-pay.com) is an Algerian payment aggregator operated by Azimut BS. It sits in front of the local SATIM card rails (CIB — *Carte Interbancaire* — and Dahabia, Algérie Poste's debit card) and exposes a single REST API so that merchants don't have to integrate with SATIM directly.

What it gives you:
- A hosted payment page (they host the card entry form — you redirect the customer there).
- A small set of REST resources: **accounts**, **contacts**, **transfers**, **invoices**, **aggregations**.
- A sandbox environment with test cards.
- Optional webhooks on invoice completion.

What it is *not*:
- It is not a Stripe-class API. Expect terse, sometimes French-only error messages, no idempotency keys, no well-defined status enum, no PCI-level SDK abstractions, and no changelog.
- It is not multi-currency. All amounts are DZD integers (no decimal part — see §4.4).
- It is not a card-tokenisation vault. You cannot save a card for later re-use. Every payment is a redirect to the hosted page.

The two *user-facing* products you will likely use are:

| Resource | What it's for |
|---|---|
| **Invoice** (`/users/invoices`) | One-off charge for a single customer. Returns a payment URL. This is what most web checkouts want. |
| **Transfer** (`/users/transfers`) | Move money into a specific bank account (RIB) that you have pre-registered. Mostly for payouts / B2B. |
| **Aggregation** (`/users/aggregations`) | Marketplace-style split payments to multiple contacts. |
| **Account** / **Contact** | Supporting resources (your own bank accounts, your payees). Required before you can use Transfer/Aggregation. Not required for Invoice. |

For a standard web-checkout (customer buys something, pays by CIB/Dahabia card), **you only need Invoice**.

---

## 2. Getting an account and an API key

1. Sign up at `https://dashboard.slick-pay.com`. Registration requires a merchant identity — be prepared for KYC (commercial register, RIB, etc.) before you can go live.
2. Inside the dashboard you will find a key labelled **"public key"**. This label is misleading — the value is a bearer secret of the form `54|BZ7F6N4KwSD46GEXToOv3ZBpJpf7WVxnBzK5cOE6` (a Laravel Sanctum-style personal access token, `<id>|<secret>`). Treat it exactly like you would treat a Stripe secret key:
   - Never commit it.
   - Never expose it to a browser.
   - Store it in `.env` / a secret manager, load via config.
3. There are two separate keys — one for sandbox and one for production. They are *not* interchangeable, and the base URLs differ (§3.1).

> **Pitfall.** Because of the "public_key" label, teams sometimes ship the key to the browser for client-side calls. Do not. Every SlickPay request must originate from your server.

---

## 3. API basics

### 3.1 Base URLs

| Environment | Base URL |
|---|---|
| Sandbox | `https://devapi.slick-pay.com/api/v2` |
| Production | `https://prodapi.slick-pay.com/api/v2` |

Note: some third-party writeups reference `api.slick-pay.com` for production. The official Laravel package uses `prodapi.slick-pay.com` ([`Core::url()` source](https://github.com/Slick-Pay-Algeria/slickpay-laravel/blob/main/src/Core.php)). Use `prodapi` and confirm with support when you request your production key.

### 3.2 Authentication

Every request carries a bearer token in the standard `Authorization` header:

```
Accept: application/json
Content-Type: application/json
Authorization: Bearer 54|BZ7F6N4KwSD46GEXToOv3ZBpJpf7WVxnBzK5cOE6
```

There is no OAuth, no signature, no HMAC on outbound requests — just the bearer. Rotate the key from the dashboard if it leaks.

### 3.3 Response envelope

Successful responses are a flat JSON object. The field set varies by resource, but you should expect:

```json
{ "success": 1, "message": "...", "id": 123, "url": "https://devapi.slick-pay.com/api/v2/users/invoices/satim/payment/XXXXXXXX" }
```

Error responses follow Laravel's default validator shape:

```json
{
  "message": "The given data was invalid.",
  "errors": {
    "amount":  ["The amount field is required."],
    "contact": ["The selected contact is invalid."]
  }
}
```

Error messages are frequently returned in **French** (`"Le champ items doit être un tableau."`) — see [issue #7](https://github.com/Slick-Pay-Algeria/slickpay-laravel/issues/7) for a real example. If your alerting pipeline assumes English strings, normalise before logging.

### 3.4 HTTP status conventions

From empirical observation (the docs don't enumerate these):

| Status | Meaning |
|---|---|
| 200 | OK (create also returns 200, not 201) |
| 401 | Bad / missing bearer token |
| 402 | Used by the Laravel package to mean "no key configured" (not returned by the API itself) |
| 404 | Unknown resource id |
| 422 | Validation error, body has `errors{}` |
| 500 | Transient — retry |

> **Pitfall.** The API does *not* use 201 for creation. Any integration that checks `status === 201` will fail.

---

## 4. The five resources you care about

### 4.1 Invoice — the hosted-checkout workflow

**Create (`POST /users/invoices`)** — body fields:

| Field | Type | Req? | Notes |
|---|---|---|---|
| `amount` | integer | yes | Total in DZD. Minimum is 100. See §4.4 on rounding. |
| `contact` | string (uuid) | no* | UUID of a Contact resource. *Required for Transfer/Aggregation but the Invoice endpoint will also create one inline from `firstname`/`lastname`/`email`/`phone`/`address` in practice. Pass either one, not both. |
| `firstname`, `lastname`, `email`, `phone`, `address` | strings | sometimes | Inline customer info if no `contact` uuid. |
| `url` | string (URL) | yes | Return URL SlickPay will redirect the browser to after payment. **Not** a webhook — it is loaded in the user's browser with `invoice_id=<id>` appended. |
| `items` | array of `{name, price, quantity}` | yes | Must be an array. Sum of `price * quantity` should equal `amount`. |
| `fees` | integer 0–100 | no | Percentage of commission to pass on to buyer; default 0. |
| `webhook_url` | string (URL) | no | Server-to-server callback (§7). |
| `webhook_signature` | string | no | Opaque value you'll receive back on the webhook (§7). |
| `webhook_meta_data` | array/object | no | Passed through to the webhook. Must be an **array**, not a scalar — validation will reject scalars with a French error. |
| `qrcode` | boolean | no | Return a QR code payload. |
| `note` | string | no | Free-form merchant note. |

**Create response:**

```json
{
  "success": 1,
  "message": "Invoice created successfully.",
  "id": 42,
  "url": "https://devapi.slick-pay.com/api/v2/users/invoices/satim/payment/191612HE2P1T"
}
```

Redirect the customer's browser to `url`. SlickPay will host the card form and, on success/failure, redirect the browser to the `url` field you submitted, with `?invoice_id=42` appended.

**Show (`GET /users/invoices/{id}`)** — use this on your return-URL handler *and* on your webhook to re-check the invoice status from source-of-truth. Response:

```json
{ "success": 1, "completed": 0, "data": { /* …full invoice record… */ } }
```

The critical field is `completed`: `1` = paid, `0` = not yet. Treat any other value as not-paid.

**Commission (`POST /users/invoices/commission`)** — pass `{"amount": N}`, get back `{"amount": <N+fee>, "commission": <fee>}`. Use this if you want to quote the buyer a gross-of-commission price.

`index`, `update`, `destroy` exist but are rarely needed in a checkout flow.

### 4.2 Transfer (payouts)

Same CRUD shape. Body is `{amount, account, contact, url}` where `account` is a uuid of one of *your* Accounts (the funding source) and `contact` is a uuid of the Contact you're paying. Only relevant if you are disbursing money — skip for simple checkout.

### 4.3 Aggregation (split payments)

```json
{
  "type": "percentage",        // or "amount"
  "total": 10000,
  "url": "https://...",
  "contacts": [
    { "uuid": "…", "amount": 50 },
    { "uuid": "…", "amount": 50 }
  ]
}
```

Use when one buyer-payment fans out to multiple beneficiaries (marketplace payouts).

### 4.4 Amounts, currency, rounding

- All amounts are **integer DZD**. There is no `currency` field. Do not send decimals — the API has been observed to silently truncate.
- Minimum amount is **100 DZD**.
- Compute your price in integer DZD server-side. If you apply discounts, round *before* sending (e.g. `intval(round($pack->price * 0.97))`). This project already does this via `PaymentHelper::getPrice()`.
- Card schemes supported: **CIB** and **Dahabia**. The buyer picks on the hosted page; you do not select it from the API.

### 4.5 Pagination

List endpoints accept `offset` and `page` query parameters and return a Laravel-style `meta` block:

```json
{ "data": [ … ], "meta": { "current_page": 1, "last_page": 5, "per_page": 10, "total": 47 } }
```

> **Pitfall.** In the official Laravel package, `page` is only applied when `offset` is non-zero ([`Core::index()`](https://github.com/Slick-Pay-Algeria/slickpay-laravel/blob/main/src/Core.php)). If you pass `offset=0, page=2` you will get page 1. Work around by calling the API directly (§6).

---

## 5. Should you use the `slick-pay-algeria/slickpay-laravel` package?

**Recommendation: no.** Read its source ([`src/Core.php`](https://github.com/Slick-Pay-Algeria/slickpay-laravel/blob/main/src/Core.php)) before deciding, because the problems are not cosmetic:

1. **SSL host verification is disabled.** Every request sets `CURLOPT_SSL_VERIFYHOST = false`. This is not "looser TLS" — it means a MITM attacker with any valid certificate (including one they minted for a different host) can decrypt your requests, including the bearer token. There is no reason a PSP client should ship with this setting. Auditors will flag it; PCI-adjacent reviewers will block a launch over it.
2. **`minimum-stability: dev, prefer-stable: false`.** In `composer.json`, these flags cause Composer to happily pull a dev-branch version of the package if one is tagged, even into a production app. You want stable-only dependencies for a payments library.
3. **No webhook signature verification.** The API accepts a `webhook_signature` on invoice creation and echoes it on the webhook call, but the package gives you no helper to verify it on arrival. You have to roll your own (§7).
4. **Coarse error handling.** `Core::response()` only marks responses as failed when `status` is 401 or 500. A 422 validation error or a 403 will come back with `errors = null` and look like a success to naive callers. You must inspect `data`/`success` fields yourself.
5. **JSON encoding was missing until 2024.** [PR #6](https://github.com/Slick-Pay-Algeria/slickpay-laravel/pull/6) fixed the store path to actually `json_encode()` the body. Earlier versions sent form-encoded data, causing validation errors on `items`/`webhook_meta_data`. If you pin an old tag you will hit this.
6. **Static methods reading `config()` globally.** Every method calls `config('slickpay.public_key')` directly, so there is no way to inject a test double, no way to run against two SlickPay merchants from the same app, and no way to override timeouts.
7. **Sparse maintenance.** At the time of writing the repo has 6 stars, 2 open issues, no automated tests, no tagged releases, and an open refactor PR ([#4](https://github.com/Slick-Pay-Algeria/slickpay-laravel/pull/4)) that has sat untouched.
8. **Misleading naming.** The config key is `public_key` but the value is a *secret* bearer token. Developers who take the name literally expose it in JS bundles.

This project (teebpedia) currently uses the package via `SlickPay\User\Invoice`. The existing `app/Services/SlickPayService.php` wraps it and confines the blast radius, but migrating to a direct HTTP client (below) is the right move before handling higher payment volume.

If you inherit a codebase that already depends on it, at minimum:
- Pin to a specific commit SHA rather than `^x.y`, because untagged dev versions slip through.
- Wrap every call so the `CURLOPT_SSL_VERIFYHOST = false` blast radius is one file and one monkeypatch away from being removed.
- Treat `status !== 200` AND `data.success !== 1` AND `completed !== 1` all as failure on every response.

---

## 6. Recommended integration: direct Laravel HTTP client

Below is a minimal, production-shaped service using Laravel's built-in `Http` facade (Guzzle under the hood). No third-party package needed.

### 6.1 `config/slickpay.php`

```php
return [
    'base_url'   => env('SLICKPAY_BASE_URL', 'https://devapi.slick-pay.com/api/v2'),
    'api_key'    => env('SLICKPAY_API_KEY'),          // rename from SLICKPAY_KEY to be unambiguous
    'timeout'    => (int) env('SLICKPAY_TIMEOUT', 15),
    'webhook_signature' => env('SLICKPAY_WEBHOOK_SIGNATURE'), // random string you generate once
];
```

In `.env` you keep a single flag to switch environments:

```
SLICKPAY_BASE_URL=https://devapi.slick-pay.com/api/v2   # or prodapi.slick-pay.com/api/v2
SLICKPAY_API_KEY=54|...
SLICKPAY_WEBHOOK_SIGNATURE=a-long-random-string-you-control
```

### 6.2 `app/Services/SlickPayClient.php`

```php
<?php

namespace App\Services;

use Illuminate\Http\Client\PendingRequest;
use Illuminate\Support\Facades\Http;

class SlickPayClient
{
    private function http(): PendingRequest
    {
        return Http::baseUrl(config('slickpay.base_url'))
            ->withToken(config('slickpay.api_key'))
            ->acceptJson()
            ->asJson()
            ->timeout(config('slickpay.timeout'))
            ->connectTimeout(5)
            ->retry(2, 250, fn ($e, $req) => $e instanceof \Illuminate\Http\Client\ConnectionException);
            // NOTE: no ->withoutVerifying(). TLS verification must stay on.
    }

    /** Returns ['id' => int, 'url' => string] on success, throws on failure. */
    public function createInvoice(array $payload): array
    {
        $resp = $this->http()->post('/users/invoices', $payload);

        if (! $resp->ok() || $resp->json('success') !== 1) {
            throw new SlickPayException(
                message: $resp->json('message') ?? 'SlickPay invoice creation failed',
                errors:  $resp->json('errors') ?? [],
                status:  $resp->status(),
            );
        }

        return ['id' => $resp->json('id'), 'url' => $resp->json('url')];
    }

    /** Returns the full invoice; `completed === 1` means paid. */
    public function showInvoice(int $id): array
    {
        $resp = $this->http()->get("/users/invoices/{$id}");
        if (! $resp->ok()) {
            throw new SlickPayException('SlickPay show failed', [], $resp->status());
        }
        return $resp->json();
    }
}
```

### 6.3 Checkout controller (analogue of `CheckoutController@handlePaymentLink`)

```php
public function redirectToGateway(Payment $payment, SlickPayClient $slick)
{
    if ($payment->paid_at) {
        return back()->with('success', 'Paiement déjà confirmé.');
    }

    $amount = PaymentHelper::getPrice($payment, PaymentTypeEnum::ONLINE); // integer DZD
    abort_if($amount < 100, 422, 'Montant invalide');

    try {
        $invoice = $slick->createInvoice([
            'amount'    => $amount,
            'firstname' => $payment->customer->firstname,
            'lastname'  => $payment->customer->lastname,
            'email'     => $payment->customer->email,
            'phone'     => $payment->customer->phone,
            'address'   => $payment->customer->address ?? 'N/A',
            'items'     => [[
                'name'     => $payment->pack->name,
                'price'    => $amount,
                'quantity' => 1,
            ]],
            'url'               => route('checkout.return', $payment),
            'webhook_url'       => route('webhooks.slickpay'),
            'webhook_signature' => config('slickpay.webhook_signature'),
            'webhook_meta_data' => ['payment_id' => $payment->id], // MUST be an array, not a scalar
        ]);
    } catch (SlickPayException $e) {
        report($e);
        return back()->with('error', 'Le paiement en ligne est indisponible. Merci de réessayer.');
    }

    $payment->update(['reference' => $invoice['id']]);

    return Inertia::location($invoice['url']); // full-page redirect for Inertia
}
```

### 6.4 Return URL handler (browser redirect back)

```php
public function handleReturn(Payment $payment, Request $request, SlickPayClient $slick)
{
    if ($payment->paid_at) {
        return Inertia::render('Landing', ['success_message' => 'Paiement déjà confirmé.']);
    }

    $invoiceId = (int) $request->query('invoice_id');
    abort_unless($invoiceId === (int) $payment->reference, 400, 'Invoice mismatch');

    $invoice = $slick->showInvoice($invoiceId);
    if (($invoice['completed'] ?? 0) !== 1) {
        return Inertia::render('Landing', ['error_message' => 'Paiement non confirmé. Veuillez réessayer.']);
    }

    $this->markPaid($payment, $invoice); // idempotent — see §8
    return Inertia::render('Landing', ['success_message' => 'Paiement confirmé.']);
}
```

The return URL is **not** a webhook — it runs in the customer's browser and can be skipped (the customer closes the tab, loses connectivity, presses Back). Rely on the webhook (§7) for the authoritative state change. The return-URL handler is a user-experience convenience.

---

## 7. Webhooks

SlickPay can `POST` to `webhook_url` when an invoice completes. The documentation on the exact shape is thin; empirically the callback carries at least the `invoice_id` and echoes back `webhook_signature` and `webhook_meta_data` verbatim.

### 7.1 Minimum-viable handler

```php
// routes/api.php  — bypasses web-session CSRF
Route::post('/webhooks/slickpay', [WebhookController::class, 'slickpay'])->name('webhooks.slickpay');
```

```php
public function slickpay(Request $request, SlickPayClient $slick)
{
    // 1. Cheap-but-real signature check: compare against the value we stored on creation.
    abort_unless(
        hash_equals(
            (string) config('slickpay.webhook_signature'),
            (string) $request->input('webhook_signature')
        ),
        401
    );

    // 2. Re-verify from SlickPay (don't trust the webhook body alone).
    $invoiceId = (int) $request->input('invoice_id');
    $invoice   = $slick->showInvoice($invoiceId);
    abort_unless(($invoice['completed'] ?? 0) === 1, 202); // not yet paid; ack without processing

    // 3. Idempotent state change, keyed on reference.
    DB::transaction(function () use ($invoice, $invoiceId) {
        $payment = Payment::where('reference', $invoiceId)->lockForUpdate()->firstOrFail();
        if ($payment->paid_at) return; // already processed
        $payment->update([
            'paid_at'        => now(),
            'receipt_status' => ReceiptStatusEnum::CONFIRMED,
            'data'           => $invoice,
        ]);
    });

    return response()->noContent();
}
```

### 7.2 CSRF

Laravel's `web` middleware blocks unsigned POSTs. Either:
- register the route under `routes/api.php` (no CSRF token), or
- add the route's path to `VerifyCsrfToken::$except`.

### 7.3 Retries and idempotency

SlickPay does not document a retry policy for webhooks. Assume at-least-once delivery: **every webhook handler must be idempotent**. The snippet above achieves this by gating on `$payment->paid_at` inside a transaction with `lockForUpdate`.

### 7.4 Webhook signature — important caveat

SlickPay's `webhook_signature` is, as best as can be observed, a **shared secret that gets echoed back** — not a cryptographic signature over the payload (as Stripe's `Stripe-Signature` header is). This means:

- It protects against a random caller POSTing to your webhook URL.
- It does **not** protect against replay (an attacker who has seen one webhook can replay it forever) — rely on the `invoice_id` + idempotency check for that.
- It does **not** prove SlickPay actually sent the request — anyone who exfiltrates the secret can forge one. Treat the secret like a second bearer token.

For any serious compliance need, reach out to SlickPay support and ask whether HMAC-over-payload is available; if not, keep your `webhook_url` on HTTPS only and rotate the secret periodically.

---

## 8. Error handling and edge cases

| Scenario | What happens | Mitigation |
|---|---|---|
| Buyer closes the hosted-page tab after paying | Return URL never loads | Webhook still fires → state change happens there. |
| Webhook fires before return URL | Return handler sees `paid_at` already set | Return handler must gate on `paid_at` and still show success. |
| Webhook fires twice | Duplicate processing risk | Idempotent handler (§7.3). |
| SlickPay is down during create | `createInvoice()` throws | Show user-friendly message, let them pick a fallback method (BaridiMob, CCP receipt upload). Do *not* auto-retry at the HTTP layer beyond 1–2 attempts — a stuck retry loop burns the customer's session. |
| 422 validation error | `errors{}` populated, often in French | Log the full `errors` block and the request body (with the API key redacted). |
| Customer replays a confirmation URL | Return handler called with `invoice_id` of an already-paid invoice | Gate on `payment.paid_at` — show "already confirmed" message. |
| Amount with decimals sent | Silently truncated | Always pre-round to integer DZD before sending. |
| `items` sum ≠ `amount` | Not strictly rejected, but invoice pages may display inconsistent lines | Always make them equal. |
| Bearer token leaks to a log | Full account compromise | Register a log-scrubbing rule for the `Authorization` header; use `Http::withMiddleware` or a Guzzle handler. |

### 8.1 Race: webhook arrives while return handler is still running

If both handlers read `paid_at === null` and both try to update, you get a duplicate update. The `lockForUpdate()` inside a transaction (§7.1 step 3) prevents this — apply the same pattern to the return handler.

---

## 9. Sandbox and testing

- Sandbox base URL: `https://devapi.slick-pay.com/api/v2`.
- Sandbox test key: SlickPay publishes a shared sandbox token (`54|BZ7F6N4KwSD46GEXToOv3ZBpJpf7WVxnBzK5cOE6`) in their API docs for quick smoke tests — do not ship this; rotate to your own sandbox key from the dashboard.
- Test cards: the hosted page exposes test card numbers in sandbox mode. The SATIM sandbox card `6280 0000 0000 0004` and its variants are typical; confirm from your dashboard.
- There is no sandbox-specific `completed === 1` short-circuit — you have to actually complete the hosted-page form, which means your developer machine must be able to reach `devapi.slick-pay.com` from the browser.

### 9.1 Local webhook delivery

The webhook requires a publicly reachable URL. Use `ngrok`, `cloudflared tunnel`, or equivalent to expose your local `/webhooks/slickpay` and point a sandbox invoice at it. Do *not* assume a later pass will exercise this path — webhook bugs don't surface until real traffic hits.

### 9.2 HTTP-layer testing in PHPUnit

With the HTTP-facade approach from §6, you can stub SlickPay entirely without touching the network:

```php
Http::fake([
    'devapi.slick-pay.com/api/v2/users/invoices' => Http::response([
        'success' => 1, 'id' => 42, 'url' => 'https://devapi.slick-pay.com/pay/XYZ',
    ], 200),
    'devapi.slick-pay.com/api/v2/users/invoices/42' => Http::response([
        'success' => 1, 'completed' => 1, 'data' => [...],
    ], 200),
]);
```

This is one of the concrete wins over the official package — its static `SlickPay\User\Invoice::store()` cannot be intercepted without PHP-level monkey-patching.

---

## 10. Going to production: checklist

- [ ] Switched `SLICKPAY_BASE_URL` to `prodapi.slick-pay.com/api/v2` and `SLICKPAY_API_KEY` to your live key.
- [ ] Bearer token is in a secret store (not `.env` committed to git).
- [ ] Webhook URL is HTTPS-only with a valid cert.
- [ ] Webhook signature secret rotated from whatever was used in sandbox.
- [ ] `CURLOPT_SSL_VERIFYHOST` / `CURLOPT_SSL_VERIFYPEER` are not disabled anywhere in your stack (grep for both; the official package sets `VERIFYHOST=false`).
- [ ] Idempotency on `Payment.reference` (unique index).
- [ ] Return URL and webhook both gate on `paid_at` and re-verify via `showInvoice`.
- [ ] Logging scrubs the `Authorization` header and `api_key` config value.
- [ ] A dashboard/alerting path exists for: invoice-create 5xx, invoice-create 422, webhook 4xx, `completed === 0` on return URL.
- [ ] Minimum amount 100 DZD enforced server-side.
- [ ] Amount rounding documented and tested (e.g. `intval(round($pack->price * 0.97))`).
- [ ] Browser back / tab close / duplicate callback all tested in sandbox.
- [ ] Fallback payment method (CCP/BaridiMob receipt upload) works end-to-end for days when the gateway is down — SlickPay outages are not rare.

---

## 11. Reference: quick curl recipes

Create an invoice:

```bash
curl -sS -X POST https://devapi.slick-pay.com/api/v2/users/invoices \
  -H 'Accept: application/json' \
  -H 'Content-Type: application/json' \
  -H "Authorization: Bearer $SLICKPAY_API_KEY" \
  -d '{
    "amount": 21922,
    "firstname": "Amine", "lastname": "Kaci",
    "email": "a@example.dz", "phone": "0555123456",
    "address": "Alger",
    "items": [{"name": "Full Access", "price": 21922, "quantity": 1}],
    "url": "https://example.dz/checkout/return/42",
    "webhook_url": "https://example.dz/webhooks/slickpay",
    "webhook_signature": "a-long-random-string",
    "webhook_meta_data": {"payment_id": 42}
  }'
```

Check invoice status:

```bash
curl -sS https://devapi.slick-pay.com/api/v2/users/invoices/42 \
  -H "Authorization: Bearer $SLICKPAY_API_KEY" \
  -H 'Accept: application/json'
```

Calculate commission:

```bash
curl -sS -X POST https://devapi.slick-pay.com/api/v2/users/invoices/commission \
  -H "Authorization: Bearer $SLICKPAY_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"amount": 10000}'
```

---

## 12. Sources

- Official API docs landing page: <https://developers.slick-pay.com/> and `https://developers.slick-pay.com/transfers` (the linked page currently contains only a header — treat it as a breadcrumb, not documentation).
- Live reference implementation of the API shapes: <https://devapi.slick-pay.com> (the sandbox host serves an OpenAPI-style page).
- Merchant dashboard (for context only — do not attempt programmatic login): <https://dashboard.slick-pay.com>.
- Official Laravel package source: <https://github.com/Slick-Pay-Algeria/slickpay-laravel>, in particular [`src/Core.php`](https://github.com/Slick-Pay-Algeria/slickpay-laravel/blob/main/src/Core.php) (auth, TLS, pagination) and [`composer.json`](https://github.com/Slick-Pay-Algeria/slickpay-laravel/blob/main/composer.json) (stability flags).
- Packagist entry: <https://packagist.org/packages/slick-pay-algeria/slickpay-laravel>.
- Real-world pitfalls:
  - JSON encoding / French validation error on `items` and `webhook_meta_data`: [issue #7](https://github.com/Slick-Pay-Algeria/slickpay-laravel/issues/7), fixed in [PR #6](https://github.com/Slick-Pay-Algeria/slickpay-laravel/pull/6).
  - Unmaintained refactor: [PR #4](https://github.com/Slick-Pay-Algeria/slickpay-laravel/pull/4).
  - Blade-leaking error pages on the sandbox: [issue #5](https://github.com/Slick-Pay-Algeria/slickpay-laravel/issues/5).
- Companion SDKs (same API, different language — useful for cross-checking payloads):
  - Node.js: <https://github.com/Slick-Pay-Algeria/slickpay-npm>
  - WordPress plugin: <https://github.com/Slick-Pay-Algeria/slickpay-wp>
  - Flutter: <https://github.com/Slick-Pay-Algeria/SlickPAY-API-Flutter>
