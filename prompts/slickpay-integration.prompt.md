# SlickPay Integration 
 
You are implementing the **SlickPay** (Algerian DZD) hosted-checkout payment integration in this Laravel application. Follow the specification below precisely.
 
## Project Context
 
Before writing any code, confirm the following with me if they are not evident from the codebase:
 
- **Framework & stack:** Describe the Laravel version and any frontend layer (e.g. API only, Blade, Inertia + Vue, Inertia + React).
- **Charge model:** The model that represents a payment or order — provide its full class name and the fields that store the amount, the external invoice reference, the paid timestamp, and any extra metadata.
- **Customer model:** The model that represents the payer — provide its full class name and the fields for first name, last name, email, phone, and address.
- **Success destination:** Where to send the user after a confirmed payment (route name, URL, or a description of the expected UX).
- **Failure destination:** Where to send the user after a failed or cancelled payment.
 
Also ask me before writing code if any of the following are unclear:
 
1. The exact field names on the Payment and Customer models.
2. Whether to extend an existing checkout controller or create a new one.
3. How the project surfaces user-facing errors (flash messages, Inertia props, JSON responses, etc.).
4. Whether there is a project-specific discount or rounding rule applied to online payment amounts.
 
Do not proceed to code until all four points are resolved.
 
---
 
## Ground Rules
 
- **Do not** install `slick-pay-algeria/slickpay-laravel`. It disables TLS verification and has an unstable `minimum-stability`. Use Laravel's `Http` facade directly.
- The SlickPay API token (labelled "public key" in the dashboard) is a **secret bearer token**. Never expose it to the browser, log it, or hard-code it.
- The return URL is a browser redirect and is not a reliable source of truth. Always re-verify payment status by calling `GET /users/invoices/{id}` before writing to the database.
- All state mutations must be **idempotent**: gate on `payment.paid_at` inside a `DB::transaction` with `lockForUpdate()`.
- All amounts must be **integer DZD**, minimum 100. Round before sending.
- Base URLs: sandbox `https://devapi.slick-pay.com/api/v2`, production `https://prodapi.slick-pay.com/api/v2`. Default to sandbox.
 
---
 
## Specification
 
### 1. Config & Environment
 
Create `config/slickpay.php`:
 
```php
return [
    'base_url'            => env('SLICKPAY_BASE_URL', 'https://devapi.slick-pay.com/api/v2'),
    'api_key'             => env('SLICKPAY_API_KEY', ''),
    'timeout'             => env('SLICKPAY_TIMEOUT', 15),
    'webhook_signature'   => env('SLICKPAY_WEBHOOK_SIGNATURE', ''),
];
```
 
Add to `.env.example`:
 
```dotenv
SLICKPAY_BASE_URL=https://devapi.slick-pay.com/api/v2
SLICKPAY_API_KEY=
SLICKPAY_TIMEOUT=15
SLICKPAY_WEBHOOK_SIGNATURE=
```
 
Generate a webhook signature secret locally with `php -r "echo bin2hex(random_bytes(32));"` and note in the PR that this value **must** be set in production.
 
---
 
### 2. HTTP Client Service
 
Create `app/Services/SlickPayClient.php` with two public methods:
 
- `createInvoice(array $payload): array` — returns `['id' => int, 'url' => string]`, throws `SlickPayException` on failure.
- `showInvoice(int $id): array` — returns the full response JSON; the caller checks `completed === 1`.
 
Requirements:
- Use `Http::baseUrl()->withToken()->acceptJson()->asJson()->timeout()->connectTimeout(5)`.
- Do **not** call `->withoutVerifying()`.
- Retry at most twice, on `ConnectionException` only.
- Treat a response as failed if `!$response->ok()` or `$response->json('success') !== 1`.
- On failure, throw `SlickPayException` carrying `message`, `errors`, and `status`. Do not swallow errors silently.
 
Also create `app/Exceptions/SlickPayException.php` with those three fields.
 
---
 
### 3. Checkout Flow
 
Add or extend a controller method that:
 
1. Validates that the Payment belongs to the authenticated Customer.
2. Short-circuits with a success message if `payment.paid_at` is already set.
3. Computes the integer DZD amount. If a project-specific helper (e.g. `PaymentHelper::getPrice`) exists, use it — do not invent a new one.
4. Aborts with `422` if amount < 100.
5. Calls `SlickPayClient::createInvoice()` with:
   - `amount`, `firstname`, `lastname`, `email`, `phone`, `address` from the Customer
   - `items`: a single row whose price equals `amount`
   - `url`: the return-URL route
   - `webhook_url`: the webhook route
   - `webhook_signature`: `config('slickpay.webhook_signature')`
   - `webhook_meta_data`: `['payment_id' => $payment->id]` (must be an array)
6. Stores the returned invoice `id` into `payment.reference`.
7. Redirects the browser to the returned `url`. Use `Inertia::location()` for Inertia apps, `redirect()->away()` otherwise.
8. On `SlickPayException`, reports the exception and renders an error using the project's existing error-surfacing pattern.
 
---
 
### 4. Return URL Handler
 
- Route: `GET /checkout/return/{payment}` (adjust to match existing naming conventions).
- Verify that the `invoice_id` query parameter matches `payment.reference`.
- Call `showInvoice()` and mark paid only if `completed === 1`.
- Perform the update inside a `DB::transaction` with `lockForUpdate()`.
 
---
 
### 5. Webhook Handler
 
- Route: `POST /webhooks/slickpay` in `routes/api.php` (or CSRF-exempt in `routes/web.php`).
- Verify `webhook_signature` against `config('slickpay.webhook_signature')` using `hash_equals()`. Return `401` on mismatch.
- Re-fetch the invoice via `showInvoice()`. Return `202` without side effects if `completed !== 1`.
- Apply the same idempotent update as the return handler, factored into a shared private method.
 
---
 
### 6. Tests
 
Add PHPUnit feature tests using `Http::fake()` covering:
 
- `createInvoice()` happy path — invoice created, `payment.reference` stored.
- `createInvoice()` returns 422 — `SlickPayException` thrown, Payment unchanged.
- Webhook with invalid signature — returns `401`.
- Webhook with `completed = 0` — returns `202`, Payment unchanged.
- Webhook called twice with `completed = 1` — Payment updated exactly once.
- Return URL called after webhook already marked the payment as paid — shows success, no second write.
 
---
 
### 7. Logging
 
Ensure `Authorization` headers and `api_key` values never appear in logs. Use `Http::withMiddleware` to strip sensitive headers from any outbound request logging already in place.
 
---
 
## Deliverables
 
1. All new and modified files with runnable code.
2. Any required migrations.
3. Updated `.env.example`.
4. A short integration note added to the project README (or `docs/integrations/slickpay.md`) covering: environment variables, local testing with ngrok, and the sandbox test-card reminder.
5. A summary listing every file created or modified, all new routes, and any TODOs being handed back (e.g. items requiring a real domain in production).
