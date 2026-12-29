---
audience: [developers]
plan: api
---

# Authentication

The Flylogs API authenticates with **API keys**. An API key is a long-lived secret, created by a Company Administrator, that you send on every request. There is **no login step** for API access — you do not exchange an email and password for a token.

```
Authorization: Bearer flk_3pQ8XnX...Zr
```

```bash
curl https://fmc.flylogs.com/v1/users/view.json \
  -H "Authorization: Bearer flk_3pQ8XnX...Zr"
```

A key authenticates **as the user it is bound to** and inherits that user's permissions. It remains valid until it is revoked, or until its optional expiry date passes — it is not affected by inactivity or logout.

It also stops working if the **bound user's account** has expired, been deactivated or deleted — even if the key itself has no expiry date set. A key can only be bound to a company manager, up to and including **Human Resources Manager** (`user_group_id` 100, 105, 110 or 120: Company Administrator, Operations Manager, Compliance & Safety Manager, Human Resources Manager). Pilots, instructors, students, staff, External Auditors and mechanics can never hold a key, and an existing key stops working if its user is moved to one of those roles.

Keys have no scopes of their own: what a key may read or change is exactly what its bound user may read or change (role, company plan and company settings), endpoint by endpoint, as described in this reference.

{% hint style="info" %}
Don't have a key yet? See **[API Keys](api-keys.md)** for how a Company Administrator creates, lists and revokes them under **Company Settings → API**.
{% endhint %}

## Authenticating a request

| | |
|---|---|
| Header | `Authorization: Bearer <api-key>` |
| Key format | Begins with `flk_` |
| Lifetime | Until revoked, or the optional expiry date |
| Permissions | Inherited from the user the key is bound to |
| Company requirement | API access active on the company (paid plan with the API add-on, or Unlimited) |

Always send the key in the `Authorization` header, downloads (XLS, PDF) included. A key in the URL (`?token=`) is not accepted: a URL ends up in browser history and server logs.

## Session tokens are not an API credential

The Flylogs apps (web and mobile) sign in with an email and password and receive a **session token**. That token is tied to the kind of device and app that signed in. It is not meant for scripts, and it cannot be used in place of an API key:

* A request carrying a session token from an HTTP library or API tool (curl, Python, Node.js, Postman and similar) is refused with **401**, unless the company has API access.
* A session token presented from a different kind of device than the one that signed in (for example, a token from a Linux browser replayed from Windows) is refused with **401**, unless the company has API access.
* For companies with API access, these requests are still served, and are recorded in the security log.
* A session ends after **7 days without use** (each request extends it), on logout, when the password is changed or reset (other sessions of the account are closed), or when a manager resets the user's two-factor authentication. A user keeps at most 50 sessions; the oldest are closed first.

```json
{
  "code": 401,
  "error": "SESSION_INVALID",
  "name": "This session can only be used from the app or browser that signed in. Automated access needs API access enabled for your company and an API key (Company Settings > API).",
  "message": "This session can only be used from the app or browser that signed in. Automated access needs API access enabled for your company and an API key (Company Settings > API).",
  "url": "/users/view.json"
}
```

For any integration, script or automation, enable API access and use an **[API key](api-keys.md)**.

### Sign-in endpoints used by the Flylogs apps

These endpoints run the interactive sign-in of the Flylogs apps. They are listed so that their behaviour is known; an integration does not need them. All of them must be called with the `.json` extension (the users endpoints refuse any other request with `400 Only JSON requests allowed`).

| Endpoint | Purpose |
|---|---|
| <mark style="color:green;">`POST`</mark> `/users/login.json` | Email and password sign-in, with the second step described below |
| <mark style="color:green;">`POST`</mark> `/users/webauthn_login_options.json` | Passkey sign-in, step 1: WebAuthn request options. Optional body `email` limits them to that account's passkeys. An address with no account, or with no passkeys, gets one stable made-up entry in `allowCredentials`, so the answer does not show who has an account |
| <mark style="color:green;">`POST`</mark> `/users/webauthn_login_verify.json` | Passkey sign-in, step 2: the WebAuthn assertion (`id`, `rawId`, `clientDataJSON`, `authenticatorData`, `signature`, base64url). Optional `company` picks the company to open. Returns the login object below (not wrapped in `response`) |
| <mark style="color:blue;">`GET`</mark> `/users/logout.json` | Ends the current session. Answers `{ "result": true, "message": "Logged out successfully", ... }`, or `result: false` when there was no session. Always allowed, from any client |
| <mark style="color:green;">`POST`</mark> `/users/password_recover.json` | Body `email`. Emails a password reset link, valid for 1 hour. Always answers `{ "result": true, "message": "WILCO" }`, whether or not the address has an account; within 3 minutes of a previous link, no new one is sent (the previous one is still valid) |
| `/users/new_password/{userId}/{code}.json` | Target of the reset link. `GET` checks the code; `POST` with `password` and `newpassword` (identical, at least 6 characters, at least one digit) sets the password, closes every session of the account and signs in. The link is single use: of two submits sent at the same moment, only one succeeds; the other gets `400 Invalid or expired code` |
| `/users/confirmation/{userId}/{code}.json` | Target of the activation link (welcome, confirmation and sign-up emails): confirms the email address and signs in. The sign-up link is valid for 7 days, the others for 6 hours. A used or expired link of an address that is already confirmed answers `{ "result": false, "code": "already_confirmed", "message": "..." }` |
| <mark style="color:green;">`POST`</mark> `/users/confirm_email_change.json` | Target of the email-change link: applies a change of email address. See [Users: Confirm Email Change](users.md#confirm-email-change) |
| <mark style="color:green;">`POST`</mark> `/users/signup.json` | The company sign-up form of www.flylogs.com. A successful sign-up answers `{ "result": true, "errors": [] }` with no other data, and the answer never says whether the email address already has an account: an existing Company Administrator gets no new company and an email instead; any other existing account gets the new company on its current login (its password is kept, the one sent is not used). Optional `User.language` (`en`, `de`, `es`, `fr`, `it`, `pl`, `pt`) sets the language of the emails that follow |
| <mark style="color:green;">`POST`</mark> `/users/signup_confirm.json` | Body `email`, `code`: the 6-digit code of the sign-up email. Answers `{ "result": true, "user_id": "...", "token": "..." }`; the token opens `/users/confirmation/{user_id}/{token}.json` within 10 minutes. Any wrong, expired or unknown combination gets the same `{ "result": false, "message": "..." }`. Limited per source address (`429`) |
| <mark style="color:green;">`POST`</mark> `/users/signup_resend.json` | Body `email`. Sends the sign-up email again to a company that has not confirmed yet. Always answers `{ "result": true }`, whether or not anything was sent; `429` when called too often |

#### Login

<mark style="color:green;">`POST`</mark> `/users/login.json`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| email | string | Yes | Account email |
| password | string | Yes | Account password |
| code | string | Second step | The 6-digit code from the email or the authenticator app |
| passkey | object | Second step | WebAuthn assertion, for accounts that confirm with a passkey |
| passkey_fallback | boolean | No | `true` asks for an emailed code instead of the passkey |
| turnstile_token | string | When asked | Human check token, after `TURNSTILE_REQUIRED` |

The answer is wrapped in `response`:

```json
{
  "response": {
    "result": true,
    "two_factor": "OFF",
    "message": "",
    "email_status": "confirmed",
    "user_id": 1234,
    "active": true,
    "token": "2a943ea564d015bedb10b7a8ab90b4e8"
  }
}
```

* **Second step.** When the account uses two-factor authentication, the first call answers `result: false` with `two_factor` set to `EMAIL`, `TOTP` or `PASSKEY` and a message such as `Enter the Email Verification Code` (for `EMAIL` the code has just been emailed; for `PASSKEY` the answer also carries `passkey_options`). Send the same email and password again with `code` (or `passkey`). The second step is not asked from an IP address where the same person (login) completed a full sign-in, password and second step, in the last 2 days.
* **Mandatory second step.** When any profile of the person, in any company, is a manager (`user_group_id` ≤ 150) or a Mechanic (300), a login stored as `OFF` still gets the `EMAIL` second step.
* `two_factor` is `OK` after a verified second step and `OFF` when none was needed.
* An unconfirmed email address goes through the same second step. An `EMAIL` code also confirms the address. When the login completes without an emailed code, the answer carries the message `Activate your account clicking on the email sent to ...` and the activation email is sent again.
* An expired account, a deactivated company or a company that has restricted employee access answers `result: false` with a message. A deactivated pilot or staff member still signs in, read-only, to their own past records.

| Status | When |
|--------|------|
| 403 | `response.error` = `TURNSTILE_REQUIRED`: after repeated failures, a human check is needed before the password is checked |
| 429 | Too many failed sign-ins from this source, or too many second-step tries for this account: 10 wrong codes or passkeys within 15 minutes (each emailed code also stops working after 5 wrong tries), or more than 5 emailed codes requested within 15 minutes. The `Retry-After` header gives the wait in seconds |

## Error responses

Every error is answered with a JSON body of the same shape:

```json
{
  "code": 403,
  "error": "ACL_DENIED",
  "name": "You are not allowed to perform this action",
  "message": "You are not allowed to perform this action",
  "url": "/manager/users/view/1234.json"
}
```

| Field | Description |
|-------|-------------|
| code | The HTTP status, repeated |
| error | Stable machine-readable code. Branch on this, never on `message` |
| name | Same text as `message`, kept for older clients |
| message | Human-readable text. Wording may change |
| url | The requested path |

Some errors add fields of their own next to these; they are listed with the endpoint.

| Status | `error` | Meaning |
|--------|---------|---------|
| 400 | `BAD_REQUEST` | Missing or invalid parameters |
| 401 | `SESSION_INVALID` | API key missing, invalid, expired or revoked, or a session token used from a script or another device ([see above](#session-tokens-are-not-an-api-credential)) |
| 402 | `API_ACCESS_DENIED` | The company has no API access: it is on the Free plan, or the API add-on was never purchased |
| 402 | `PLAN_REQUIRED` | The company's plan does not include this section (trainings, maintenance, billing). The same call works once the company upgrades |
| 403 | `ACL_DENIED` | The bound user's role may not use this endpoint |
| 403 | `ACCOUNT_UNUSABLE` | The company is switched off, or the user's account has been deactivated or deleted |
| 403 | `FORBIDDEN` | The role may use the endpoint, but not on this record or with these values |
| 404 | `NOT_FOUND` | No such record in your company, or no such endpoint |
| 405 | `METHOD_NOT_ALLOWED` | Wrong HTTP method |
| 429 | | Too many requests (sign-in throttling, or traffic limits). Wait and retry |
| 500 | `INTERNAL_ERROR` | Server error. The message is always `An Internal Error Has Occurred.`; the details are in our logs |

```json
{
  "code": 401,
  "error": "SESSION_INVALID",
  "name": "Invalid, expired or revoked API key",
  "message": "Invalid, expired or revoked API key",
  "url": "/flights.json"
}
```

A **402** is not a problem with your key or your code — the request is correct and the same call starts working as soon as the company's API access is active again:

```json
{
  "code": 402,
  "error": "API_ACCESS_DENIED",
  "name": "API access is not enabled for this company",
  "message": "API access is not enabled for this company",
  "url": "/flights.json"
}
```

API access is a paid add-on and requires a paid plan. A Company Administrator can enable it under **Company Settings → API**; if the company was downgraded to Free, the entitlement is suspended until it renews. Treat a 402 as "retry later", not as a reason to rotate the key.

{% hint style="info" %}
Branch on the `error` field, never on `message` — wording may change, the code will not. A company that is **switched off** returns `403` with `"error": "ACCOUNT_UNUSABLE"` instead, and paying does not fix that one.
{% endhint %}

Many write endpoints report a refused change in a `200` answer instead of an error status, with `"result": false` and a `message` (and sometimes `errors` per field). Check `result` as well as the status.
